# Pricing - Wycena i cenniki

## Wprowadzenie

Archetyp **Pricing** reprezentuje model zarządzania cenami i wyceną produktów/usług. Cena to nie tylko pojedyncze pole - to złożony system zależny od kontekstu, czasu, kanału i wielu innych czynników.

Źródło: Agenda szkolenia - Moduł 3: Archetyp Pricing, kod źródłowy w `archetypes/pricing/`

## Problem biznesowy

### Poziom 1: Rola ceny jako wartości biznesowej

Cena nie może być pojedynczym polem, ponieważ:
- Wpływa na procesy sprzedaży
- Wpływa na rozliczenia
- Jest wartością biznesową, którą trzeba śledzić
- Zmienia się w czasie i kontekście

### Poziom 2: Źródła ukrytego pricingu w systemach

Ceny często są "ukryte" w systemach:
- **W kontrolerach** - logika cenowa w warstwie prezentacji
- **W konfiguracjach** - ceny w plikach konfiguracyjnych
- **W front-endzie** - kalkulacje cen w JavaScript
- **W bazie danych** - ceny jako proste pola bez kontekstu

**Problemy:**
- Brak spójności między modułami
- Trudność w śledzeniu zmian cen
- Niemożność audytu i wyjaśnienia cen
- Duplikacja logiki cenowej

### Poziom 3: Cena jako funkcja kontekstu

Jeden cennik nie wystarcza. Cena zależy od:
- **Czasu** - ceny zmieniają się w czasie
- **Kanału** - różne ceny w różnych kanałach
- **Segmentu klienta** - różne ceny dla różnych grup
- **Kraju/regionu** - różne ceny w różnych lokalizacjach
- **Ilości** - rabaty ilościowe
- **Kombinacji produktów** - pakiety, zestawy

## Rozwiązanie: Pricing Archetype

### Podstawowa struktura

Archetyp Pricing opiera się na koncepcji **Calculator** (kalkulatora), który oblicza cenę na podstawie parametrów:

```java
interface Calculator {
    Money calculate(Parameters parameters);
    String describe();
    CalculatorType getType();
    CalculatorId getId();
    String name();
}
```

### Typy kalkulatorów

#### SIMPLE_FIXED - Stała cena

Najprostszy kalkulator - zwraca stałą kwotę:

```java
Calculator fixedPrice = new SimpleFixedCalculator(
    "Standard Price",
    BigDecimal.valueOf(100.00)
);

Money price = fixedPrice.calculate(Parameters.empty());
// Zwraca: 100.00 PLN
```

#### SIMPLE_INTEREST - Procentowa stopa

Kalkulator odsetek prostych:

```java
Calculator interest = new SimpleInterestCalculator(
    "Annual Interest 6%",
    BigDecimal.valueOf(6.0) // 6% rocznie
);

Parameters params = new Parameters(Map.of(
    "base", BigDecimal.valueOf(1000),
    "unit", ChronoUnit.YEARS
));

Money interestAmount = interest.calculate(params);
// Oblicza odsetki od 1000 PLN na 1 rok przy 6%
```

### PricingFacade

Główny interfejs do zarządzania cenami:

```java
public class PricingFacade {
    private final CalculatorRepository repository;
    
    // Dodaj kalkulator
    public void addCalculator(String name, CalculatorType type, Parameters parameters);
    
    // Oblicz cenę
    public Money calculate(String calculatorName, Parameters parameters);
    
    // Lista dostępnych kalkulatorów
    public List<CalculatorView> availableCalculators();
}
```

## Przykłady użycia

### Przykład 1: Prosta stała cena

```java
PricingFacade pricing = new PricingFacade(repository);

// Dodaj kalkulator stałej ceny
pricing.addCalculator(
    "product-price-100",
    CalculatorType.SIMPLE_FIXED,
    new Parameters(Map.of("amount", BigDecimal.valueOf(100)))
);

// Oblicz cenę
Money price = pricing.calculate(
    "product-price-100",
    Parameters.empty()
);
// Wynik: 100.00 PLN
```

### Przykład 2: Cena zależna od kontekstu

```java
// Kalkulator z parametrami kontekstu
Parameters context = new Parameters(Map.of(
    "basePrice", BigDecimal.valueOf(100),
    "customerSegment", "VIP",
    "channel", "ONLINE",
    "quantity", 5
));

Money price = pricing.calculate("dynamic-pricing", context);
```

### Przykład 3: Integracja z Product

```java
// Wycena produktu
Money calculateProductPrice(ProductId productId, ProductConfiguration config, Quantity quantity) {
    Parameters params = new Parameters(Map.of(
        "productId", productId.toString(),
        "configuration", config.toMap(),
        "quantity", quantity.value()
    ));
    
    return pricingFacade.calculate("product-pricing", params);
}
```

### Przykład 4: Integracja z Ordering

```java
// Wycena zamówienia
Money calculateOrderPrice(Order order) {
    Money total = Money.zero(order.currency());
    
    for (OrderItem item : order.items()) {
        Money itemPrice = pricingFacade.calculate(
            "order-item-pricing",
            new Parameters(Map.of(
                "productId", item.productId().toString(),
                "quantity", item.quantity().value(),
                "customerId", order.ordererId().toString()
            ))
        );
        total = total.add(itemPrice);
    }
    
    return total;
}
```

## Cena jako kompozycja składowych

Cena może składać się z wielu elementów:

```java
class PriceComponents {
    Money basePrice;           // Cena bazowa
    Money discounts;           // Rabaty
    Money surcharges;          // Narzuty
    Money taxes;               // Podatki
    Money fees;                // Opłaty
    
    Money totalPrice() {
        return basePrice
            .subtract(discounts)
            .add(surcharges)
            .add(taxes)
            .add(fees);
    }
}
```

### Przykład kompozycji

```java
// Cena bazowa
Money basePrice = Money.of(100, Currency.PLN);

// Rabat 10%
Money discount = basePrice.multiply(0.10);

// Podatek VAT 23%
Money tax = basePrice.multiply(0.23);

// Opłata serwisowa
Money serviceFee = Money.of(5, Currency.PLN);

// Cena końcowa
Money finalPrice = basePrice
    .subtract(discount)    // 100 - 10 = 90
    .add(tax)              // 90 + 23 = 113
    .add(serviceFee);      // 113 + 5 = 118 PLN
```

## Wersjonowanie i historia

Każdy cennik, każda reguła, każdy rabat ma swój okres ważności:

```java
class PricingRule {
    private final RuleId id;
    private final Instant validFrom;
    private final Instant validTo;
    private final Calculator calculator;
    
    boolean isValidAt(Instant time) {
        return !time.isBefore(validFrom) && !time.isAfter(validTo);
    }
}
```

### Time-travel pricing

Możliwość odtworzenia ceny w dowolnym momencie w przeszłości:

```java
Money priceAt(ProductId productId, Instant time) {
    PricingRule rule = findActiveRuleAt(productId, time);
    return rule.calculate(parameters);
}
```

## Architektura modułu pricingowego

### Rozdzielenie odpowiedzialności

1. **Definicja ceny** - jak cena jest zdefiniowana
2. **Kalkulacja ceny** - jak cena jest obliczana
3. **Prezentacja ceny** - jak cena jest wyświetlana

```java
// Definicja
PricingFacade pricingFacade = ...;
pricingFacade.addCalculator("product-price", CalculatorType.SIMPLE_FIXED, params);

// Kalkulacja
Money price = pricingFacade.calculate("product-price", context);

// Prezentacja
String formattedPrice = priceFormatter.format(price, locale);
```

## Reguły cenowe zamiast instrukcji warunkowych

Zamiast kaskady if-ów:

```java
// ❌ Złe podejście
Money calculatePrice(Product product, Customer customer) {
    if (customer.isVIP()) {
        if (product.isOnSale()) {
            return product.basePrice().multiply(0.8);
        }
        return product.basePrice().multiply(0.9);
    }
    if (product.isOnSale()) {
        return product.basePrice().multiply(0.9);
    }
    return product.basePrice();
}
```

Używamy reguł cenowych:

```java
// ✅ Dobre podejście
Money calculatePrice(Product product, Customer customer) {
    Parameters params = new Parameters(Map.of(
        "product", product,
        "customer", customer
    ));
    
    return pricingFacade.calculate("product-pricing", params);
    // Reguły są zdefiniowane deklaratywnie i mogą być zmieniane bez modyfikacji kodu
}
```

## Poziomy dojrzałości pricingu

### Poziom 1: Funkcja kalkulująca

Prosta funkcja zwracająca cenę:

```java
Money getPrice(ProductId id) {
    return productRepository.findById(id).basePrice();
}
```

### Poziom 2: Kalkulator z parametrami

Kalkulator z podstawowymi parametrami:

```java
Money calculatePrice(ProductId id, Quantity quantity) {
    Calculator calculator = calculatorRepository.findByProduct(id);
    return calculator.calculate(new Parameters(Map.of("quantity", quantity.value())));
}
```

### Poziom 3: Reguły cenowe

System reguł cenowych z priorytetami:

```java
Money calculatePrice(ProductId id, PricingContext context) {
    List<PricingRule> rules = ruleRepository.findApplicable(id, context);
    return ruleEngine.execute(rules, context);
}
```

### Poziom 4: Platforma pricingowa

Pełnoprawna platforma z:
- Wersjonowaniem
- Historią
- Audytem
- Integracją z Rule Engine
- Symulacjami

## Integracja Pricing z innymi archetypami

### Z Product

```java
Money productPrice = pricingFacade.calculatePrice(
    productType.id(),
    productInstance.features(),
    context
);
```

### Z Ordering

```java
// Wycena zamówienia
Money orderTotal = pricingFacade.calculateOrderPrice(order);

// Wycena pozycji
Money itemPrice = pricingFacade.calculateItemPrice(orderItem);
```

### Z Accounting

```java
// Cena jest wartością księgowaną
Transaction transaction = Transaction.create(
    TransactionType.SALE,
    Entry.debit(customerAccount, price),
    Entry.credit(revenueAccount, price)
);
```

### Z Party

```java
// Cena zależna od segmentu klienta
Money price = pricingFacade.calculate(
    "customer-segment-pricing",
    new Parameters(Map.of(
        "productId", productId.toString(),
        "customerSegment", party.segment()
    ))
);
```

## Zalety archetypu

1. **Spójność** - jeden model cenowy dla całego systemu
2. **Elastyczność** - łatwe dodawanie nowych reguł cenowych
3. **Audytowalność** - pełna historia zmian cen
4. **Rozdzielenie** - definicja, kalkulacja i prezentacja są rozdzielone
5. **Deklaratywność** - reguły zamiast kodu imperatywnego

## Ograniczenia

1. **Złożoność** - może być zbyt skomplikowany dla prostych przypadków
2. **Wydajność** - dla bardzo złożonych reguł może być wolny
3. **Nauka** - wymaga zrozumienia modelu cenowego

## Kiedy używać Pricing?

✅ **Użyj gdy:**
- Ceny są złożone i zależą od wielu czynników
- Ceny zmieniają się często
- Potrzebujesz historii i audytu cen
- Masz różne cenniki dla różnych kontekstów

❌ **Rozważ uproszczenie gdy:**
- Ceny są bardzo proste i stałe
- Nie potrzebujesz historii zmian
- Ceny nie zależą od kontekstu

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/pricing/`

Kluczowe klasy:
- `PricingFacade` - główny interfejs
- `Calculator` - interfejs kalkulatora
- `CalculatorType` - typy kalkulatorów
- `SimpleFixedCalculator` - kalkulator stałej ceny
- `SimpleInterestCalculator` - kalkulator odsetek
- `Parameters` - parametry kalkulacji

## Podsumowanie

Pricing to archetyp zarządzania cenami i wyceną, który traktuje cenę jako złożoną wartość zależną od kontekstu, czasu i wielu innych czynników. Pozwala na deklaratywne definiowanie reguł cenowych i zapewnia pełną historię i audytowalność.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 3: Archetyp Pricing
- Kod źródłowy: `archetypes/pricing/`
- [Software Archetypes](https://www.softwarearchetypes.com/)

