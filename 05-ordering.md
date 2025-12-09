# Ordering - Zamówienia

## Wprowadzenie

Archetyp **Ordering** reprezentuje model zamówień jako zleceń realizacji czynności, nie tylko zakupów produktów. Zamówienie opisuje intencję wykonania określonej czynności wraz z wszystkimi niezbędnymi informacjami do jej realizacji.

Źródło: Agenda szkolenia - Moduł 8: Ordering

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

Większość systemów musi obsługiwać zamówienia, ale nie zawsze są to zamówienia w sklepie:

**Przykłady:**
- **Logistyka** - zamówienie dostawy z określonymi warunkami
- **Bankowość** - zamówienie produktu kredytowego z parametrami
- **Telekomunikacja** - zamówienie pakietu usług z konfiguracją
- **Produkcja** - zamówienie wykonania produktu na zamówienie
- **Usługi** - zamówienie wykonania usługi (konsultacja, naprawa)

### Poziom 2: Złożoność zamówień

Zamówienia nie są proste:
- **Wiele pozycji** - zamówienie może zawierać wiele produktów/usług
- **Różne role** - zamawiający, realizujący, odbiorca, płatnik to różne osoby
- **Konfiguracja** - każda pozycja może mieć własną konfigurację
- **Warunki** - warunki dostawy, płatności, realizacji
- **Czas** - terminy realizacji, ważności, anulowania

### Poziom 3: Cykl życia zamówienia

Zamówienie przechodzi przez wiele stanów:
- **Utworzone** - zamówienie zostało złożone
- **Potwierdzone** - zamówienie zostało zaakceptowane
- **W realizacji** - zamówienie jest przetwarzane
- **Zrealizowane** - zamówienie zostało ukończone
- **Anulowane** - zamówienie zostało odwołane

## Rozwiązanie: Ordering Archetype

### Podstawowa struktura

Zamówienie składa się z:
- **Order** - główna encja zamówienia
- **OrderItem** - pojedyncza pozycja w zamówieniu
- **Roles** - role uczestników (zamawiający, realizujący, odbiorca, płatnik)
- **Configuration** - konfiguracja pozycji (powiązanie z Configurator)
- **Pricing** - wycena zamówienia (powiązanie z Pricing)
- **Status** - stan zamówienia w cyklu życia

### Kluczowe pojęcia

#### Order (Zamówienie)

Reprezentuje główne zamówienie:

```java
public class Order {
    private final OrderId id;
    private final PartyId ordererId;      // Kto zamawia
    private final PartyId recipientId;    // Kto odbiera
    private final PartyId payerId;        // Kto płaci
    private final PartyId executorId;    // Kto realizuje
    private final List<OrderItem> items;
    private final OrderStatus status;
    private final Instant createdAt;
    private final Instant validUntil;
    
    // Operacje
    void addItem(OrderItem item);
    void confirm();
    void startExecution();
    void complete();
    void cancel();
}
```

#### OrderItem (Pozycja zamówienia)

Reprezentuje pojedynczą pozycję:

```java
public class OrderItem {
    private final OrderItemId id;
    private final ProductId productId;
    private final ProductConfiguration configuration; // Powiązanie z Configurator
    private final Quantity quantity;
    private final Money unitPrice;        // Powiązanie z Pricing
    private final Money totalPrice;
    private final String description;
    private final OrderItemStatus status;
}
```

#### Roles (Role)

Różne role uczestników zamówienia:

- **Orderer** (Zamawiający) - osoba/firma składająca zamówienie
- **Recipient** (Odbiorca) - osoba/firma odbierająca zamówienie
- **Payer** (Płatnik) - osoba/firma płacąca za zamówienie
- **Executor** (Realizujący) - osoba/firma realizująca zamówienie

**Uwaga:** Te role mogą być różne osoby (np. firma zamawia, pracownik odbiera, inna firma płaci).

## Przykłady użycia

### Przykład 1: Zamówienie w systemie logistycznym

```java
// Utworzenie zamówienia dostawy
Order order = Order.create(
    OrderId.generate(),
    ordererId,    // Klient
    recipientId,  // Adres dostawy
    payerId,      // Klient (ten sam)
    executorId    // Firma kurierska
);

// Dodanie pozycji
OrderItem item1 = OrderItem.create(
    OrderItemId.generate(),
    ProductId.of("PACKAGE-STANDARD"),
    ProductConfiguration.empty(),
    Quantity.of(1),
    Money.of(50, Currency.PLN),
    "Paczka standardowa"
);

OrderItem item2 = OrderItem.create(
    OrderItemId.generate(),
    ProductId.of("PACKAGE-EXPRESS"),
    ProductConfiguration.empty(),
    Quantity.of(2),
    Money.of(100, Currency.PLN),
    "Paczka ekspresowa"
);

order.addItem(item1);
order.addItem(item2);

// Potwierdzenie zamówienia
order.confirm();

// Rozpoczęcie realizacji
order.startExecution();

// Ukończenie zamówienia
order.complete();
```

### Przykład 2: Zamówienie w systemie bankowym

```java
// Zamówienie produktu kredytowego
Order creditOrder = Order.create(
    OrderId.generate(),
    customerId,   // Klient
    customerId,   // Odbiorca (ten sam)
    customerId,   // Płatnik (ten sam)
    bankId        // Bank realizuje
);

// Pozycja: kredyt z konfiguracją
ProductConfiguration creditConfig = ProductConfiguration.of(
    Map.of(
        "amount", "100000",
        "duration", "60",
        "interestRate", "5.5"
    )
);

OrderItem creditItem = OrderItem.create(
    OrderItemId.generate(),
    ProductId.of("CREDIT-PERSONAL"),
    creditConfig,
    Quantity.of(1),
    Money.of(0, Currency.PLN), // Cena kalkulowana później
    "Kredyt osobisty 100k PLN na 60 miesięcy"
);

creditOrder.addItem(creditItem);
creditOrder.confirm();
```

### Przykład 3: Zamówienie w systemie telekomunikacyjnym

```java
// Zamówienie pakietu usług
Order serviceOrder = Order.create(
    OrderId.generate(),
    customerId,
    customerId,
    customerId,
    telcoId
);

// Pozycja: pakiet z konfiguracją
ProductConfiguration packageConfig = ProductConfiguration.of(
    Map.of(
        "internetSpeed", "100Mbps",
        "phoneMinutes", "unlimited",
        "tvChannels", "premium"
    )
);

OrderItem packageItem = OrderItem.create(
    OrderItemId.generate(),
    ProductId.of("PACKAGE-PREMIUM"),
    packageConfig,
    Quantity.of(1),
    Money.of(99, Currency.PLN),
    "Pakiet Premium: Internet 100Mbps + Telefon + TV"
);

serviceOrder.addItem(packageItem);
serviceOrder.confirm();
```

## Integracja z innymi archetypami

### Z Product

Zamówienie jest powiązane z produktami:

```java
OrderItem item = OrderItem.create(
    OrderItemId.generate(),
    productId,              // Powiązanie z Product
    configuration,          // Konfiguracja produktu
    quantity,
    price,
    description
);
```

### Z Configurator

Pozycje zamówienia mogą mieć konfigurację:

```java
// Konfiguracja produktu (np. samochód)
ProductConfiguration carConfig = ProductConfiguration.of(
    Map.of(
        "engine", "V8",
        "color", "red",
        "interior", "leather"
    )
);

OrderItem carItem = OrderItem.create(
    OrderItemId.generate(),
    ProductId.of("CAR-MODEL-X"),
    carConfig,  // Powiązanie z Configurator
    Quantity.of(1),
    Money.of(50000, Currency.PLN),
    "Samochód Model X - konfiguracja: V8, czerwony, skóra"
);
```

### Z Pricing

Zamówienie jest wyceniane:

```java
// Wycena zamówienia
PricingFacade pricingFacade = ...;

Money totalPrice = pricingFacade.calculateOrderPrice(order);

// Aktualizacja cen pozycji
order.items().forEach(item -> {
    Money itemPrice = pricingFacade.calculateItemPrice(
        item.productId(),
        item.configuration(),
        item.quantity()
    );
    item.updatePrice(itemPrice);
});
```

### Z Availability

Zamówienie może rezerwować zasoby:

```java
// Przed potwierdzeniem zamówienia - rezerwacja zasobów
void confirmOrder(Order order) {
    for (OrderItem item : order.items()) {
        // Sprawdź dostępność produktu
        if (availabilityFacade.isAvailable(item.productId())) {
            // Zablokuj zasób
            availabilityFacade.lock(
                item.productId(),
                OwnerId.of(order.id().toString()),
                Duration.ofDays(7) // Rezerwacja na 7 dni
            );
        } else {
            throw new ProductNotAvailableException(item.productId());
        }
    }
    
    order.confirm();
}
```

### Z Party

Role w zamówieniu są powiązane z Party:

```java
Order order = Order.create(
    OrderId.generate(),
    partyId1,  // Zamawiający (Party)
    partyId2,  // Odbiorca (Party)
    partyId3,  // Płatnik (Party)
    partyId4   // Realizujący (Party)
);
```

### Z Inventory

Zamówienie może być powiązane z Inventory:

```java
// Sprawdzenie dostępności w Inventory
void checkInventory(Order order) {
    for (OrderItem item : order.items()) {
        Inventory inventory = inventoryFacade.findByProduct(item.productId());
        
        if (!inventory.isAvailable(item.quantity())) {
            throw new InsufficientInventoryException(item.productId());
        }
    }
}
```

## Cykl życia zamówienia

### Stany zamówienia

```java
public enum OrderStatus {
    DRAFT,          // Szkic - zamówienie w trakcie tworzenia
    CONFIRMED,      // Potwierdzone - zamówienie zaakceptowane
    IN_PROGRESS,    // W realizacji - zamówienie jest przetwarzane
    COMPLETED,      // Zrealizowane - zamówienie ukończone
    CANCELLED,      // Anulowane - zamówienie odwołane
    REJECTED        // Odrzucone - zamówienie nie zostało zaakceptowane
}
```

### Przejścia między stanami

```java
public class Order {
    void confirm() {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Only draft orders can be confirmed");
        }
        // Walidacja dostępności, cen, itp.
        this.status = OrderStatus.CONFIRMED;
        publish(new OrderConfirmed(id));
    }
    
    void startExecution() {
        if (status != OrderStatus.CONFIRMED) {
            throw new IllegalStateException("Only confirmed orders can be executed");
        }
        this.status = OrderStatus.IN_PROGRESS;
        publish(new OrderExecutionStarted(id));
    }
    
    void complete() {
        if (status != OrderStatus.IN_PROGRESS) {
            throw new IllegalStateException("Only in-progress orders can be completed");
        }
        this.status = OrderStatus.COMPLETED;
        publish(new OrderCompleted(id));
    }
    
    void cancel() {
        if (status == OrderStatus.COMPLETED) {
            throw new IllegalStateException("Completed orders cannot be cancelled");
        }
        this.status = OrderStatus.CANCELLED;
        publish(new OrderCancelled(id));
    }
}
```

## Zaawansowane scenariusze

### Modyfikacja zamówienia

```java
// Dodanie pozycji do istniejącego zamówienia
void addItemToOrder(OrderId orderId, OrderItem item) {
    Order order = orderRepository.findBy(orderId);
    
    if (order.status() != OrderStatus.DRAFT) {
        throw new IllegalStateException("Cannot modify non-draft order");
    }
    
    order.addItem(item);
    orderRepository.save(order);
}
```

### Anulowanie pozycji

```java
// Anulowanie pojedynczej pozycji
void cancelItem(OrderId orderId, OrderItemId itemId) {
    Order order = orderRepository.findBy(orderId);
    OrderItem item = order.findItem(itemId);
    
    if (item.status() == OrderItemStatus.COMPLETED) {
        throw new IllegalStateException("Cannot cancel completed item");
    }
    
    item.cancel();
    orderRepository.save(order);
}
```

### Historia zmian

```java
// Śledzenie historii zmian zamówienia
public class OrderHistory {
    private final List<OrderChange> changes;
    
    void recordChange(OrderChange change) {
        changes.add(change);
    }
}
```

## Zalety archetypu

1. **Elastyczność** - obsługuje różne typy zamówień
2. **Separacja ról** - wyraźne rozdzielenie odpowiedzialności
3. **Integracja** - łatwa integracja z innymi archetypami
4. **Śledzenie** - pełna historia zamówienia
5. **Walidacja** - kontrola stanów i przejść

## Ograniczenia

1. **Złożoność** - może być zbyt skomplikowany dla prostych przypadków
2. **Wydajność** - dla bardzo dużych zamówień może być wolny
3. **Spójność** - wymaga starannego zarządzania stanami

## Kiedy używać Ordering?

✅ **Użyj gdy:**
- System obsługuje różne typy zamówień
- Zamówienia mają złożoną strukturę
- Potrzebujesz śledzenia cyklu życia
- Zamówienia integrują się z wieloma innymi modułami

❌ **Rozważ uproszczenie gdy:**
- Zamówienia są bardzo proste (jedna pozycja, jedna rola)
- Nie potrzebujesz śledzenia stanów
- Zamówienia są jednorazowe bez historii

## Implementacja w kodzie

Przykłady użycia dostępne w: `archetypes-showcase/examples/`

Kluczowe koncepcje:
- `Order` - główna encja zamówienia
- `OrderItem` - pozycja zamówienia
- `OrderStatus` - stan zamówienia
- Role: Orderer, Recipient, Payer, Executor
- Integracja z: Product, Configurator, Pricing, Availability, Party, Inventory

## Podsumowanie

Ordering to kompleksowy archetyp zarządzania zamówieniami, który traktuje zamówienie jako zlecenie realizacji czynności, nie tylko zakup produktu. Doskonale integruje się z innymi archetypami i zapewnia pełne śledzenie cyklu życia zamówienia.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 8: Ordering
- Przykłady: `archetypes-showcase/examples/`
- [Software Archetypes](https://www.softwarearchetypes.com/)

