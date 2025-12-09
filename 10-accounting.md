# Accounting - Księgowość i wartość

## Wprowadzenie

Archetyp **Accounting** reprezentuje model zarządzania wartością w systemie. To nie tylko księgowość finansowa - to model wartości w ogóle (pieniądze, punkty, limity, kredyty, a nawet ilości fizyczne).

Źródło: Agenda szkolenia - Moduł 6: Accounting, kod źródłowy w `archetypes/accounting/`

## Problem biznesowy

### Poziom 1: Wartość w systemach - pojęcie i znaczenie

Wartość w ujęciu biznesowym to nie tylko pole `amount`. Wartość wymaga:
- **Śledzenia przepływu** - skąd pochodzi, dokąd trafia
- **Historii** - pełna historia zmian
- **Spójności** - zasada podwójnego księgowania
- **Klasyfikacji** - różne typy wartości (aktywa, pasywa, przychody, koszty)

### Poziom 2: Rzeczywista struktura wartości

Wartość składa się z wielu komponentów:
- **Pieniądze** - podstawowa wartość finansowa
- **Punkty** - programy lojalnościowe
- **Limity** - dostępne limity kredytowe
- **Kredyty** - środki do wykorzystania
- **Ilości fizyczne** - sztuki, godziny, kilogramy

Każdy typ wartości wymaga osobnych reguł interpretacji.

### Poziom 3: Przepływ wartości

Wartość przepływa przez system:
- **Transakcje** - przeniesienie wartości
- **Konta** - miejsca przechowywania wartości
- **Wpisy** - fakty zmiany wartości
- **Alokacje** - powiązania między wpisami

## Rozwiązanie: Accounting Archetype

### Podstawowe elementy

#### Account (Konto)

Konto to kontener dla wartości:

```java
class Account {
    private final AccountId accountId;
    private final AccountType type;        // ASSET, LIABILITY, REVENUE, EXPENSE, OFF_BALANCE
    private final AccountName name;
    private final Money balance;           // Aktualne saldo
    private final Version version;         // Optimistic locking
}
```

**Typy kont:**
- **ASSET** - aktywa (środki, należności)
- **LIABILITY** - zobowiązania (długi, zobowiązania)
- **REVENUE** - przychody (sprzedaż, usługi)
- **EXPENSE** - koszty (operacyjne, straty)
- **OFF_BALANCE** - pozabilansowe (gwarancje, zobowiązania warunkowe)

#### Entry (Wpis)

Wpis to niezmienialny fakt zmiany wartości:

```java
sealed interface Entry permits AccountDebited, AccountCredited {
    EntryId id();
    TransactionId transactionId();
    Instant occurredAt();      // Kiedy się wydarzyło
    Instant appliesAt();       // Kiedy ma zastosowanie
    AccountId accountId();
    Money amount();
    MetaData metadata();
    Validity validity();       // Okres ważności
    Optional<EntryId> appliedTo(); // Alokacja do innego wpisu
}
```

**Typy wpisów:**
- **AccountDebited** - obciążenie konta (debet)
- **AccountCredited** - uznanie konta (kredyt)

#### Transaction (Transakcja)

Transakcja łączy wiele wpisów w logiczną operację:

```java
class Transaction {
    private final TransactionId id;
    private final Instant occurredAt;
    private final Instant appliesAt;
    private final TransactionType type;
    private final MetaData metadata;
    private final List<Entry> entries;
    
    void execute() {
        // Walidacja: suma debetów = suma kredytów (zasada podwójnego księgowania)
        validateDoubleEntry();
        // Dodanie wpisów do kont
        entries.forEach(entry -> {
            Account account = accountRepository.find(entry.accountId());
            account.addEntry(entry);
        });
    }
}
```

### Zasada podwójnego księgowania

Każda transakcja musi mieć równowagę:
- **Suma debetów = Suma kredytów**

```java
// Przykład: Sprzedaż za 100 PLN
Transaction sale = Transaction.create(
    TransactionType.SALE,
    List.of(
        Entry.debit(customerAccount, Money.of(100, Currency.PLN)),  // Należność od klienta
        Entry.credit(revenueAccount, Money.of(100, Currency.PLN))  // Przychód ze sprzedaży
    )
);
// Suma: 100 (debet) = 100 (kredyt) ✓
```

## Przykłady użycia

### Przykład 1: Prosta transakcja sprzedaży

```java
AccountingFacade accounting = new AccountingFacade(...);

// Utworzenie kont
AccountId customerAccount = accounting.createAccount(
    AccountType.ASSET,
    AccountName.of("Customer: Jan Kowalski")
).getSuccess();

AccountId revenueAccount = accounting.createAccount(
    AccountType.REVENUE,
    AccountName.of("Sales Revenue")
).getSuccess();

// Transakcja sprzedaży
ExecuteTransactionCommand command = new ExecuteTransactionCommand(
    Instant.now(),
    Instant.now(),
    "SALE",
    Map.of("orderId", "ORD-001"),
    List.of(
        Entry.debit(customerAccount, Money.of(100, Currency.PLN)),
        Entry.credit(revenueAccount, Money.of(100, Currency.PLN))
    )
);

TransactionId transactionId = accounting.execute(command).getSuccess();
```

### Przykład 2: Transakcja z wieloma wpisami

```java
// Sprzedaż z podatkiem VAT
ExecuteTransactionCommand command = new ExecuteTransactionCommand(
    Instant.now(),
    Instant.now(),
    "SALE_WITH_VAT",
    Map.of(),
    List.of(
        Entry.debit(customerAccount, Money.of(123, Currency.PLN)),  // Należność całkowita
        Entry.credit(revenueAccount, Money.of(100, Currency.PLN)), // Przychód netto
        Entry.credit(vatAccount, Money.of(23, Currency.PLN))        // VAT
    )
);
// Suma: 123 (debet) = 100 + 23 (kredyt) ✓
```

### Przykład 3: Alokacja wpisów

```java
// Wpis może być alokowany do innego wpisu
Entry payment = Entry.debit(
    customerAccount,
    Money.of(100, Currency.PLN),
    appliedToEntryId  // Powiązanie z fakturą
);
```

### Przykład 4: Wycofywanie transakcji

```java
// Zamiast usuwania - tworzymy transakcję odwrotną
Transaction reversal = Transaction.createReversal(
    originalTransaction,
    "REVERSAL",
    Map.of("reason", "Customer refund")
);

accounting.execute(reversal);
```

## Posting Rules

Posting Rules to automatyczne generowanie wpisów w odpowiedzi na zdarzenia:

```java
public interface PostingRule {
    PostingRuleId id();
    String name();
    boolean isEligible(PostingContext context);
    List<Transaction> execute(PostingContext context);
    int priority();
}
```

### Przykład: Automatyczne księgowanie odsetek

```java
PostingRule interestRule = PostingRuleBuilder
    .createRule("Interest Calculation")
    .whenTriggerAccountIs(loanAccountId)
    .whenTriggerEntryTypeIs(EntryType.DEBIT)
    .transferTo("interest", interestIncomeAccountId)
    .calculateUsing(PostingCalculator.percentage(5.0))
    .priority(50)
    .build();

// Gdy zostanie wykonana transakcja na koncie kredytu,
// automatycznie generuje wpis odsetek
```

## Konta projekcyjne

Konta projekcyjne pozwalają na odczyty bez modyfikacji danych:

```java
// Konto projekcyjne - pokazuje saldo z filtrem
AccountId projectingAccount = accounting.createProjectingAccount(
    baseAccountId,
    AccountEntryFilter.byType(EntryType.CREDIT),
    "Only Credits View"
);
```

## Accounting dla ilości fizycznych

Accounting nie tylko dla pieniędzy - także dla ilości:

```java
// Konto dla ilości produktów
Account inventoryAccount = Account.create(
    AccountId.newOne(),
    AccountType.ASSET,
    AccountName.of("Inventory: Product X"),
    Quantity.of(100, Unit.PIECE)  // 100 sztuk
);

// Transakcja: sprzedaż 10 sztuk
Transaction sale = Transaction.create(
    TransactionType.SALE,
    List.of(
        Entry.debit(customerAccount, Quantity.of(10, Unit.PIECE)),
        Entry.credit(inventoryAccount, Quantity.of(10, Unit.PIECE))
    )
);
```

## Integracja z innymi archetypami

### Z Ordering

```java
// Po zrealizowaniu zamówienia - księgowanie
void onOrderCompleted(OrderCompleted event) {
    Transaction transaction = Transaction.create(
        TransactionType.SALE,
        List.of(
            Entry.debit(customerAccount, order.totalPrice()),
            Entry.credit(revenueAccount, order.totalPrice())
        )
    );
    accounting.execute(transaction);
}
```

### Z Pricing

```java
// Cena jest wartością księgowaną
Money price = pricingFacade.calculatePrice(productId, context);
// Price jest używane w transakcjach accounting
```

### Z Party

```java
// Konto powiązane z Party
Account account = Account.create(
    AccountId.newOne(),
    AccountType.ASSET,
    AccountName.of("Account for: " + party.name())
);
```

## Zalety archetypu

1. **Spójność** - zasada podwójnego księgowania zapewnia spójność
2. **Historia** - pełna historia wszystkich zmian wartości
3. **Niezmienialność** - wpisy są niezmienialne, błędy koryguje się transakcjami odwrotnymi
4. **Klasyfikacja** - różne typy kont dla różnych celów
5. **Uniwersalność** - nie tylko dla pieniędzy, także dla ilości fizycznych

## Ograniczenia

1. **Złożoność** - może być zbyt skomplikowany dla prostych przypadków
2. **Wydajność** - dla bardzo dużych systemów może wymagać optymalizacji
3. **Nauka** - wymaga zrozumienia zasad księgowych

## Kiedy używać Accounting?

✅ **Użyj gdy:**
- Musisz śledzić przepływ wartości
- Potrzebujesz pełnej historii zmian
- Wartość ma różne typy i klasyfikacje
- Potrzebujesz spójności danych finansowych

❌ **Rozważ alternatywy gdy:**
- Wartość jest bardzo prosta (jeden typ, brak historii)
- Nie potrzebujesz śledzenia przepływu
- System jest bardzo mały

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/accounting/`

Kluczowe klasy:
- `Account` - konto
- `Entry` - wpis
- `Transaction` - transakcja
- `AccountType` - typ konta
- `AccountingFacade` - główny interfejs
- `PostingRule` - reguła automatycznego księgowania

## Podsumowanie

Accounting to archetyp zarządzania wartością w systemie, nie tylko finansową. Opiera się na zasadzie podwójnego księgowania i zapewnia pełną historię oraz spójność danych. Może być używany zarówno dla wartości finansowych, jak i ilości fizycznych.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 6: Accounting
- Kod źródłowy: `archetypes/accounting/`
- [Software Archetypes](https://www.softwarearchetypes.com/)

