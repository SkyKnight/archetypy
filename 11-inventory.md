# Inventory - Inwentarz i zasoby

## Wprowadzenie

Archetyp **Inventory** reprezentuje model zarządzania rzeczywistymi zasobami, którymi system dysponuje. Produkt mówi co sprzedajemy, Inventory mówi czym faktycznie dysponujemy.

Źródło: Agenda szkolenia - Moduł 7: Inventory

## Problem biznesowy

### Poziom 1: Rozpoznawanie rzeczywistych zasobów systemu

System musi wiedzieć, czym faktycznie dysponuje:
- **Zasoby materialne** - produkty fizyczne w magazynie
- **Zasoby niematerialne** - moc obliczeniowa, konsultacje, przepustowość
- **Zasoby czasowe** - sloty czasowe, terminy
- **Zasoby współdzielone** - zasoby używane przez wielu

### Poziom 2: Dlaczego stan nie określa dostępności

Dostępność to **decyzja w kontekście**, a nie prosty stan:
- Zasób może być fizycznie dostępny, ale niedostępny dla danego klienta
- Zasób może być dostępny w jednym kanałe, ale nie w drugim
- Zasób może być dostępny w jednym czasie, ale nie w drugim
- Zasób może być dostępny w jednej lokalizacji, ale nie w drugiej

**Problem:** Brak wspólnego języka o dostępności prowadzi do:
- Chaosu w systemie
- Duplikacji logiki
- Integracyjnego spaghetti

### Poziom 3: Inventory - idea archetypu

**Produkt vs Inventory:**
- **Product** - co sprzedajemy (definicja)
- **Inventory** - czym faktycznie dysponujemy (rzeczywistość)

Te dwa światy - definicji i egzekucji - muszą współgrać ze sobą. Błędne rozdzielenie między nimi może sparaliżować system.

## Rozwiązanie: Inventory Archetype

### Podstawowa struktura

Inventory zarządza:
- **Zasobami** - czym system dysponuje
- **Dostępnością** - kiedy i dla kogo zasób jest dostępny
- **Rezerwacjami** - obietnicami dostępności
- **Listami oczekujących** - kolejkami przy niedoborze zasobów

### Dostępność

Dostępność zależy od wielu czynników:

#### Czas

Zasób może być dostępny w określonych godzinach:

```java
TimeSlot availabilityWindow = new TimeSlot(
    LocalTime.of(9, 0),
    LocalTime.of(17, 0)
);

boolean isAvailable = inventory.isAvailable(
    resourceId,
    availabilityWindow
);
```

#### Miejsce

Zasób może być dostępny w określonych lokalizacjach:

```java
boolean isAvailable = inventory.isAvailable(
    resourceId,
    locationId,
    timeSlot
);
```

#### Kanał

Zasób może być dostępny w określonych kanałach:

```java
boolean isAvailable = inventory.isAvailable(
    resourceId,
    channelId,  // ONLINE, OFFLINE, MOBILE
    timeSlot
);
```

#### Polityki

Polityki biznesowe wpływają na dostępność:

```java
AvailabilityPolicy policy = AvailabilityPolicy.builder()
    .requireMinimumQuantity(10)
    .restrictToCustomerSegment("VIP")
    .excludeWeekends()
    .build();

boolean isAvailable = inventory.isAvailable(
    resourceId,
    policy,
    context
);
```

### Rezerwacje

Rezerwacja to obietnica dostępności:

```java
class Reservation {
    private final ReservationId id;
    private final ResourceId resourceId;
    private final PartyId reservedBy;
    private final TimeSlot timeSlot;
    private final Instant expiresAt;  // Wygaśnięcie rezerwacji
    private final Priority priority;
    
    boolean isActive() {
        return Instant.now().isBefore(expiresAt) &&
               timeSlot.contains(Instant.now());
    }
}
```

#### Priorytety rezerwacji

Rezerwacje mogą mieć priorytety:

```java
enum Priority {
    LOW,      // Standardowa rezerwacja
    NORMAL,   // Normalna rezerwacja
    HIGH,     // Wysoki priorytet
    CRITICAL  // Krytyczny priorytet
}
```

#### Wygasanie rezerwacji

Rezerwacje mogą wygasać:

```java
Reservation reservation = Reservation.create(
    resourceId,
    partyId,
    timeSlot,
    Duration.ofMinutes(15)  // Rezerwacja wygasa po 15 minutach
);
```

### Listy oczekujących

Gdy zasób jest niedostępny, klienci trafiają na listę oczekujących:

```java
// Integracja z Waitlist archetype
WaitList waitList = waitLists.registerFIFOWaitListFor(100);

// Gdy zasób jest niedostępny
if (!inventory.isAvailable(resourceId, timeSlot)) {
    waitLists.addToWaitList(waitList.id(), partyId);
}

// Gdy zasób zostaje zwolniony
void onResourceReleased(ResourceReleased event) {
    WaitList list = waitLists.loadWaitListBy(waitListId);
    Element next = list.poll();
    
    if (next != null) {
        // Próba rezerwacji dla następnego w kolejce
        inventory.reserve(
            resourceId,
            OwnerId.of(next.value()),
            timeSlot
        );
    }
}
```

## Przykłady użycia

### Przykład 1: Magazyn produktów

```java
InventoryFacade inventory = new InventoryFacade(...);

// Sprawdzenie dostępności produktu
boolean available = inventory.isAvailable(
    ProductId.of("PROD-001"),
    LocationId.of("WAREHOUSE-A"),
    Quantity.of(10, Unit.PIECE)
);

// Rezerwacja produktu
Reservation reservation = inventory.reserve(
    ProductId.of("PROD-001"),
    LocationId.of("WAREHOUSE-A"),
    Quantity.of(10, Unit.PIECE),
    partyId,
    Duration.ofDays(7)
);
```

### Przykład 2: Zasoby niematerialne - moc obliczeniowa

```java
// Zasób: Serwer z określoną mocą obliczeniową
ResourceId serverId = ResourceId.of("SERVER-001");

// Sprawdzenie dostępnej mocy
boolean hasCapacity = inventory.hasAvailableCapacity(
    serverId,
    Capacity.of(8, Unit.CPU_CORES),
    timeSlot
);

// Rezerwacja mocy
inventory.reserveCapacity(
    serverId,
    Capacity.of(8, Unit.CPU_CORES),
    timeSlot,
    partyId
);
```

### Przykład 3: Konsultacje (zasób czasowy)

```java
// Zasób: Konsultant z dostępnymi godzinami
ResourceId consultantId = ResourceId.of("CONSULTANT-001");

// Sprawdzenie dostępności
boolean available = inventory.isAvailable(
    consultantId,
    new TimeSlot(
        LocalDateTime.of(2024, 1, 15, 10, 0),
        LocalDateTime.of(2024, 1, 15, 12, 0)
    )
);

// Rezerwacja konsultacji
Reservation consultation = inventory.reserve(
    consultantId,
    timeSlot,
    partyId,
    Duration.ofHours(2)
);
```

### Przykład 4: Zasoby współdzielone

```java
// Zasób współdzielony: Sala konferencyjna
ResourceId roomId = ResourceId.of("ROOM-A");

// Sprawdzenie dostępności (może być zarezerwowana przez kogoś innego)
boolean available = inventory.isAvailable(
    roomId,
    timeSlot
);

// Rezerwacja (blokuje dla innych)
Reservation roomReservation = inventory.reserve(
    roomId,
    timeSlot,
    partyId
);
```

## Integracja z innymi archetypami

### Z Product

```java
// Product definiuje co sprzedajemy
ProductType productType = productRepository.findBy(productId);

// Inventory mówi czym dysponujemy
boolean available = inventory.isAvailable(
    productType.id(),
    quantity,
    location
);
```

### Z Availability

Inventory używa Availability do zarządzania dostępnością:

```java
// Sprawdzenie dostępności przez Availability
boolean available = availabilityFacade.isAvailable(
    ResourceId.of(productId.toString()),
    timeSlot
);

// Rezerwacja przez Availability
availabilityFacade.lock(
    ResourceId.of(productId.toString()),
    OwnerId.of(partyId.toString()),
    duration
);
```

### Z Ordering

Zamówienia rezerwują zasoby:

```java
// Przed potwierdzeniem zamówienia - sprawdzenie dostępności
void confirmOrder(Order order) {
    for (OrderItem item : order.items()) {
        if (!inventory.isAvailable(item.productId(), item.quantity())) {
            throw new InsufficientInventoryException(item.productId());
        }
        
        // Rezerwacja zasobu
        inventory.reserve(
            item.productId(),
            item.quantity(),
            order.ordererId(),
            Duration.ofDays(7)
        );
    }
    
    order.confirm();
}
```

### Z Waitlist

Gdy zasób jest niedostępny, klienci trafiają na listę oczekujących:

```java
void requestResource(ResourceId resourceId, PartyId partyId, TimeSlot timeSlot) {
    if (inventory.isAvailable(resourceId, timeSlot)) {
        inventory.reserve(resourceId, timeSlot, partyId);
    } else {
        waitLists.addToWaitList(waitListId, partyId);
    }
}
```

## Zaawansowane scenariusze

### Zasoby z wieloma lokalizacjami

```java
// Zasób może być w wielu lokalizacjach
Resource resource = Resource.create(
    ResourceId.of("PROD-001"),
    Set.of(
        LocationId.of("WAREHOUSE-A"),
        LocationId.of("WAREHOUSE-B"),
        LocationId.of("STORE-001")
    )
);

// Sprawdzenie dostępności w konkretnej lokalizacji
boolean available = inventory.isAvailableAt(
    resourceId,
    LocationId.of("WAREHOUSE-A"),
    quantity
);
```

### Kompletowanie zasobów

Niektóre zasoby wymagają kompletowania:

```java
// Zestaw produktów - wszystkie muszą być dostępne
Set<ProductId> bundle = Set.of(
    ProductId.of("PROD-001"),
    ProductId.of("PROD-002"),
    ProductId.of("PROD-003")
);

boolean allAvailable = inventory.areAllAvailable(
    bundle,
    location
);
```

### Różne jednostki

Zasób może mieć różne jednostki:

```java
// Zasób: Woda
Resource water = Resource.create(
    ResourceId.of("WATER-001"),
    Unit.LITER  // Podstawowa jednostka
);

// Dostępność w różnych jednostkach
boolean availableInLiters = inventory.isAvailable(
    waterId,
    Quantity.of(100, Unit.LITER)
);

boolean availableInGallons = inventory.isAvailable(
    waterId,
    Quantity.of(26.4, Unit.GALLON)  // Konwersja jednostek
);
```

## Inventory dla zasobów niematerialnych

### Moc obliczeniowa

```java
Resource server = Resource.create(
    ResourceId.of("SERVER-001"),
    Capacity.of(32, Unit.CPU_CORES)
);

boolean hasCapacity = inventory.hasAvailableCapacity(
    serverId,
    Capacity.of(8, Unit.CPU_CORES),
    timeSlot
);
```

### Przepustowość sieci

```java
Resource network = Resource.create(
    ResourceId.of("NETWORK-001"),
    Capacity.of(1000, Unit.MBPS)
);

boolean hasBandwidth = inventory.hasAvailableCapacity(
    networkId,
    Capacity.of(100, Unit.MBPS),
    timeSlot
);
```

### Sloty czasowe

```java
Resource timeSlot = Resource.create(
    ResourceId.of("TIMESLOT-001"),
    Unit.HOUR
);

boolean available = inventory.isAvailable(
    timeSlotId,
    Quantity.of(2, Unit.HOUR),
    timeSlot
);
```

## Zalety archetypu

1. **Rozdzielenie definicji i rzeczywistości** - Product vs Inventory
2. **Kontekstowa dostępność** - dostępność zależy od kontekstu
3. **Elastyczność** - obsługa różnych typów zasobów
4. **Integracja** - łatwa integracja z Availability, Ordering, Waitlist
5. **Skalowalność** - obsługa dużych systemów

## Ograniczenia

1. **Złożoność** - może być zbyt skomplikowany dla prostych przypadków
2. **Wydajność** - dla bardzo dużych systemów może wymagać optymalizacji
3. **Nauka** - wymaga zrozumienia rozróżnienia Product/Inventory

## Kiedy używać Inventory?

✅ **Użyj gdy:**
- System zarządza zasobami (materialnymi lub niematerialnymi)
- Dostępność zależy od kontekstu
- Potrzebujesz rezerwacji zasobów
- Masz różne lokalizacje, kanały, polityki

❌ **Rozważ uproszczenie gdy:**
- Zasoby są bardzo proste i statyczne
- Dostępność nie zależy od kontekstu
- System jest bardzo mały

## Implementacja w kodzie

Przykłady użycia dostępne w: `archetypes-showcase/examples/`

Kluczowe koncepcje:
- `Inventory` - główny model inwentarza
- `Resource` - zasób
- `Reservation` - rezerwacja
- `Availability` - dostępność (integracja z Availability archetype)
- `WaitList` - lista oczekujących (integracja z Waitlist archetype)

## Podsumowanie

Inventory to archetyp zarządzania rzeczywistymi zasobami, którymi system dysponuje. Kluczowe jest rozdzielenie między Product (co sprzedajemy) a Inventory (czym dysponujemy). Dostępność jest decyzją w kontekście, a nie prostym stanem. Archetyp integruje się z Availability, Ordering i Waitlist.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 7: Inventory
- [Software Archetypes](https://www.softwarearchetypes.com/)

