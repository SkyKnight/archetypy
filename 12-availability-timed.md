# Availability Timed - Zaawansowane zarządzanie dostępnością czasową

## Wprowadzenie

Archetyp **Availability Timed** reprezentuje zaawansowany model zarządzania dostępnością zasobów z precyzyjnym zarządzaniem czasem. To rozszerzenie Simple Availability dla systemów wymagających zaawansowanego zarządzania czasem i segmentami czasowymi.

Źródło: Dokumentacja w `catalog/availability-timed.md`, kod źródłowy w `archetypes/availability/timed-availability/`

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

Systemy wymagające zaawansowanego zarządzania czasem:
- **Systemy rezerwacji** - hotele, restauracje, salony
- **Wypożyczalnie** - samochody, sprzęt, rowery
- **Harmonogramowanie** - zasoby pracowników, maszyny
- **Event management** - sale, miejsca, wydarzenia

### Poziom 2: Złożoność czasowa

Problemy z zarządzaniem czasem:
- **Nakładające się rezerwacje** - wiele rezerwacji w tym samym czasie
- **Segmenty czasowe** - podział czasu na mniejsze jednostki
- **Konflikty czasowe** - wykrywanie i rozwiązywanie konfliktów
- **Wielowymiarowość** - czas + miejsce + zasób

### Poziom 3: Skalowalność

Dla dużych systemów potrzebne jest:
- **Minimalne ładowanie danych** - tylko potrzebne segmenty
- **Precyzyjne blokowanie** - blokowanie tylko konfliktujących operacji
- **Wydajność** - szybkie zapytania nawet przy dużych obciążeniach

## Rozwiązanie: Availability Timed Archetype

### Podstawowa struktura

Archetyp opiera się na koncepcji **ResourceAvailability** - małych segmentów czasowych dla każdego zasobu:

```java
class ResourceAvailability {
    private final ResourceAvailabilityId id;
    private final ResourceId resourceId;
    private final TimeSlot segment;        // Segment czasowy
    private Blockade blockade;             // Blokada (dostępny, zablokowany, wyłączony)
    private int version;                   // Optimistic locking
    
    boolean block(Owner requester) {
        if (isAvailableFor(requester)) {
            blockade = Blockade.ownedBy(requester);
            return true;
        }
        return false;
    }
    
    boolean release(Owner requester) {
        if (isAvailableFor(requester)) {
            blockade = Blockade.none();
            return true;
        }
        return false;
    }
}
```

### Segmentacja czasowa

Czas jest dzielony na segmenty (np. 15 minut, 30 minut, 1 godzina):

```java
// Segment 15-minutowy
SegmentInMinutes segmentSize = SegmentInMinutes.of(15);

// Normalizacja czasu do granic segmentów
TimeSlot request = new TimeSlot(
    LocalDateTime.of(2024, 1, 15, 10, 7),  // 10:07
    LocalDateTime.of(2024, 1, 15, 11, 23)  // 11:23
);

TimeSlot normalized = Segments.normalizeToSegmentBoundaries(request, segmentSize);
// Wynik: 10:00 - 11:30 (rozszerzone do granic segmentów)

// Podział na segmenty
List<TimeSlot> segments = Segments.split(normalized, segmentSize);
// Wynik: [10:00-10:15, 10:15-10:30, 10:30-10:45, ..., 11:15-11:30]
```

### Blockade (Blokada)

Blockade reprezentuje stan dostępności segmentu:

```java
record Blockade(Owner takenBy, boolean disabled) {
    static Blockade none() {
        return new Blockade(Owner.none(), false);  // Dostępny
    }
    
    static Blockade ownedBy(Owner owner) {
        return new Blockade(owner, false);  // Zablokowany przez właściciela
    }
    
    static Blockade disabledBy(Owner owner) {
        return new Blockade(owner, true);  // Wyłączony (np. konserwacja)
    }
    
    boolean canBeTakenBy(Owner requester) {
        return takenBy.byNone() || takenBy.equals(requester);
    }
}
```

**Stany:**
- **Available** - `Blockade.none()` - dostępny dla każdego
- **Blocked** - `Blockade.ownedBy(owner)` - zarezerwowany przez właściciela
- **Disabled** - `Blockade.disabledBy(owner)` - wyłączony (konserwacja, wycofanie)

### Zapobieganie nakładaniu się slotów czasowych

#### 1. Database-Level GIST Index (PostgreSQL)

Użycie PostgreSQL `tsrange` i GIST indexes:

```sql
CREATE TABLE availabilities (
    id UUID NOT NULL,
    resource_id UUID NOT NULL,
    version BIGSERIAL NOT NULL,
    time_slot TSRANGE NOT NULL,
    taken_by UUID,
    disabled BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (id),
    EXCLUDE USING GIST (
        resource_id WITH =,
        time_slot WITH &&
    )
);

CREATE INDEX idx_resource_availabilities 
ON availabilities USING GIST (resource_id, time_slot);
```

**Zalety:**
- Automatyczne zapobieganie nakładaniu się
- Wydajne zapytania z operatorem `&&` (overlap)
- Brak potrzeby normalizacji na poziomie aplikacji

#### 2. Normalizacja i segmentacja (inne bazy danych)

Dla baz danych bez GIST:

```java
class SlotToNormalizedSlot {
    TimeSlot apply(TimeSlot timeSlot, SegmentInMinutes segmentInMinutes) {
        Instant segmentStart = normalizeStart(timeSlot.from(), segmentInMinutes);
        Instant segmentEnd = normalizeEnd(timeSlot.to(), segmentInMinutes);
        return new TimeSlot(segmentStart, segmentEnd);
    }
}

// Przykład
TimeSlot request = new TimeSlot("2023-09-09T00:10:00Z", "2023-09-09T01:00:00Z");
TimeSlot normalized = Segments.normalizeToSegmentBoundaries(
    request, 
    SegmentInMinutes.of(90)
);
// Wynik: 00:00 - 01:30 (rozszerzone do granic segmentów)
```

### Podział na segmenty

Większe sloty czasowe są dzielone na mniejsze segmenty:

```java
class SlotToSegments {
    List<TimeSlot> apply(TimeSlot timeSlot, SegmentInMinutes duration) {
        // Podział na segmenty
        long numberOfSegments = calculateNumberOfSegments(timeSlot, duration);
        return Stream
            .iterate(timeSlot.from(), currentStart -> 
                currentStart.plus(duration.value(), ChronoUnit.MINUTES))
            .limit(numberOfSegments)
            .map(currentStart -> new TimeSlot(
                currentStart, 
                calculateEnd(duration, currentStart, timeSlot.to())
            ))
            .toList();
    }
}

// Przykład: 1 godzina z segmentami 15-minutowymi
TimeSlot oneHour = new TimeSlot("2023-09-09T00:00:00Z", "2023-09-09T01:00:00Z");
List<TimeSlot> segments = Segments.split(oneHour, SegmentInMinutes.of(15));
// Wynik: 4 segmenty: 00:00-00:15, 00:15-00:30, 00:30-00:45, 00:45-01:00
```

## Przykłady użycia

### Przykład 1: Rezerwacja sali konferencyjnej

```java
AvailabilityFacade availability = new AvailabilityFacade(...);

// Rezerwacja sali na 2 godziny
TimeSlot timeSlot = new TimeSlot(
    LocalDateTime.of(2024, 1, 15, 10, 0),
    LocalDateTime.of(2024, 1, 15, 12, 0)
);

// Blokada zasobu
boolean blocked = availability.block(
    ResourceId.of("ROOM-A"),
    timeSlot,
    Owner.of(partyId)
);

if (blocked) {
    // Rezerwacja udana
    Reservation reservation = Reservation.create(
        ResourceId.of("ROOM-A"),
        partyId,
        timeSlot
    );
} else {
    // Sala już zarezerwowana
    throw new ResourceNotAvailableException("ROOM-A");
}
```

### Przykład 2: Wypożyczalnia samochodów

```java
// Rezerwacja samochodu na 3 dni
TimeSlot rentalPeriod = new TimeSlot(
    LocalDateTime.of(2024, 1, 15, 10, 0),
    LocalDateTime.of(2024, 1, 18, 10, 0)
);

// Blokada samochodu
boolean blocked = availability.block(
    ResourceId.of("CAR-001"),
    rentalPeriod,
    Owner.of(customerId)
);

// Konserwacja samochodu
availability.disable(
    ResourceId.of("CAR-001"),
    new TimeSlot(
        LocalDateTime.of(2024, 1, 20, 9, 0),
        LocalDateTime.of(2024, 1, 20, 17, 0)
    ),
    Owner.of("MAINTENANCE")
);
```

### Przykład 3: Konflikty czasowe

```java
// Użytkownik A: Rezerwacja 10:05 - 11:30
TimeSlot requestA = new TimeSlot(
    LocalDateTime.of(2024, 1, 15, 10, 5),
    LocalDateTime.of(2024, 1, 15, 11, 30)
);

// Użytkownik B: Rezerwacja 11:25 - 12:11
TimeSlot requestB = new TimeSlot(
    LocalDateTime.of(2024, 1, 15, 11, 25),
    LocalDateTime.of(2024, 1, 15, 12, 11)
);

// Oba żądania nakładają się (11:25-11:30)
// Z segmentami 30-minutowymi:
// Request A: 10:00-11:30 (znormalizowane)
// Request B: 11:00-12:30 (znormalizowane)
// Konflikt na segmencie: 11:00-11:30

// Tylko jedno żądanie może się powieść
boolean blockedA = availability.block(ResourceId.of("ROOM-A"), requestA, Owner.of("USER-A"));
boolean blockedB = availability.block(ResourceId.of("ROOM-A"), requestB, Owner.of("USER-B"));
// blockedB zwróci false, jeśli blockedA się powiodło
```

## Wyświetlanie kalendarza użytkownika

Podczas gdy wewnętrznie używamy mikro-segmentów, użytkownicy potrzebują czytelnego widoku kalendarza:

```java
// Zapytanie SQL do konsolidacji segmentów
String sql = """
    WITH AvailabilityWithLag AS (
        SELECT resource_id, taken_by, from_date, to_date,
            LAG(to_date) OVER (
                PARTITION BY resource_id, taken_by 
                ORDER BY from_date
            ) AS prev_to_date
        FROM availabilities
        WHERE from_date >= ? AND to_date <= ? AND resource_id = ANY (?)
    ),
    GroupedAvailability AS (
        SELECT *,
            CASE WHEN from_date = prev_to_date THEN 0 ELSE 1 END AS new_group_flag,
            SUM(CASE WHEN from_date = prev_to_date THEN 0 ELSE 1 END)
            OVER (PARTITION BY resource_id, taken_by ORDER BY from_date) AS grp
        FROM AvailabilityWithLag
    )
    SELECT resource_id, taken_by,
        MIN(from_date) AS start_date,
        MAX(to_date) AS end_date
    FROM GroupedAvailability
    GROUP BY resource_id, taken_by, grp
    ORDER BY start_date
""";

// Wynik: skonsolidowane okresy zamiast wielu małych segmentów
```

## Architektura rozwiązania

### ResourceAvailability

Każdy segment czasowy dla zasobu:

```java
class ResourceAvailability {
    private final ResourceAvailabilityId id;
    private final ResourceId resourceId;
    private final TimeSlot segment;
    private Blockade blockade;
    private int version;
    
    // Operacje
    boolean block(Owner requester);
    boolean release(Owner requester);
    boolean disable(Owner requester);
}
```

### AvailabilityFacade

Główny interfejs:

```java
class AvailabilityFacade {
    boolean block(ResourceId resourceId, TimeSlot timeSlot, Owner owner);
    boolean release(ResourceId resourceId, TimeSlot timeSlot, Owner owner);
    boolean disable(ResourceId resourceId, TimeSlot timeSlot, Owner owner);
    Calendar getCalendar(ResourceId resourceId, TimeSlot period);
}
```

## Różnice między Simple a Timed Availability

| Aspekt | Simple Availability | Timed Availability |
|--------|---------------------|-------------------|
| **Zarządzanie czasem** | Podstawowe (czas wygaśnięcia) | Zaawansowane (segmenty czasowe) |
| **Konflikty** | Na poziomie zasobu | Na poziomie segmentów |
| **Wydajność** | Wystarczająca dla małych systemów | Zoptymalizowana dla dużych |
| **Złożoność** | Niska | Wysoka |
| **Przypadki użycia** | Proste rezerwacje | Systemy z wieloma równoległymi rezerwacjami |

## Integracja z innymi archetypami

### Z Ordering

```java
// Przed potwierdzeniem zamówienia - rezerwacja zasobów
void confirmOrder(Order order) {
    for (OrderItem item : order.items()) {
        TimeSlot reservationPeriod = calculateReservationPeriod(item);
        
        if (availabilityFacade.block(
            ResourceId.of(item.productId().toString()),
            reservationPeriod,
            Owner.of(order.ordererId().toString())
        )) {
            // Rezerwacja udana
        } else {
            throw new ResourceNotAvailableException(item.productId());
        }
    }
}
```

### Z Waitlist

```java
// Gdy zasób jest niedostępny
if (!availabilityFacade.block(resourceId, timeSlot, owner)) {
    waitLists.addToWaitList(waitListId, partyId);
}

// Gdy zasób zostaje zwolniony
void onResourceReleased(ResourceReleased event) {
    WaitList list = waitLists.loadWaitListBy(waitListId);
    Element next = list.poll();
    
    if (next != null) {
        availabilityFacade.block(
            event.resourceId(),
            event.timeSlot(),
            Owner.of(next.value())
        );
    }
}
```

## Zalety archetypu

1. **Precyzyjne zarządzanie czasem** - segmenty czasowe
2. **Wydajność** - minimalne ładowanie danych
3. **Skalowalność** - obsługa dużych systemów
4. **Konfliktowe blokowanie** - tylko konfliktujące operacje się blokują
5. **Elastyczność** - różne rozmiary segmentów

## Ograniczenia

1. **Złożoność** - bardziej skomplikowany niż Simple Availability
2. **Wymagania bazy danych** - PostgreSQL z GIST lub implementacja normalizacji
3. **Nauka** - wymaga zrozumienia segmentacji czasowej

## Kiedy używać Timed Availability?

✅ **Użyj gdy:**
- Potrzebujesz precyzyjnego zarządzania czasem
- Masz wiele równoległych rezerwacji
- System musi obsługiwać duże obciążenia
- Potrzebujesz zaawansowanych zapytań kalendarzowych

❌ **Rozważ Simple Availability gdy:**
- Rezerwacje są proste
- Nie potrzebujesz precyzyjnego zarządzania czasem
- System jest mały
- Nie masz wielu równoległych rezerwacji

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/availability/timed-availability/`

Kluczowe klasy:
- `ResourceAvailability` - segment czasowy zasobu
- `AvailabilityFacade` - główny interfejs
- `Blockade` - blokada segmentu
- `Segments` - normalizacja i podział czasowy
- `Calendar` - widok kalendarza

## Podsumowanie

Availability Timed to zaawansowany archetyp zarządzania dostępnością z precyzyjnym zarządzaniem czasem. Używa segmentacji czasowej do optymalizacji wydajności i zapewnia precyzyjne wykrywanie konfliktów. Idealny dla systemów wymagających zaawansowanego zarządzania czasem i obsługi dużych obciążeń.

---

**Źródła:**
- Dokumentacja: `catalog/availability-timed.md`
- Kod źródłowy: `archetypes/availability/timed-availability/`
- Agenda szkolenia: `agenda.md` - Moduł 7: Inventory
- [Software Archetypes](https://www.softwarearchetypes.com/archetypes/availability/)

