# Waitlist - Lista oczekujących

## Wprowadzenie

Archetyp **Waitlist** (lista oczekujących) to model zarządzania kolejką elementów oczekujących na dostępność zasobu lub usługi. Jest to fundamentalny wzorzec w systemach, gdzie popyt przewyższa podaż lub zasoby są dostępne w ograniczonej ilości.

Źródło: [Software Archetypes](https://www.softwarearchetypes.com/archetypes/waitlist/)

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

W wielu systemach pojawia się sytuacja, gdy:
- Wszystkie zasoby są zajęte
- Klienci chcą zarezerwować zasób, który jest niedostępny
- System musi zapamiętać kolejność zgłoszeń

**Przykłady:**
- System rezerwacji biletów - wszystkie miejsca sprzedane, ale klienci chcą być powiadomieni o zwolnieniu
- System wypożyczalni - wszystkie rowery wypożyczone, klienci czekają
- System kolejkowy w urzędzie - wszystkie terminy zajęte, klienci zapisują się na listę oczekujących

### Poziom 2: Priorytetyzacja

Nie zawsze kolejność zgłoszeń jest najważniejsza:
- Klienci VIP powinni być obsłużeni w pierwszej kolejności
- Pilne zgłoszenia mają wyższy priorytet
- Długoletni klienci mają pierwszeństwo

### Poziom 3: Zarządzanie pojemnością

Lista oczekujących może mieć ograniczenia:
- Maksymalna liczba osób w kolejce
- Automatyczne usuwanie nieaktywnych zgłoszeń
- Różne kolejki dla różnych typów zasobów

## Rozwiązanie: Waitlist Archetype

### Podstawowa struktura

```java
class WaitList {
    private final WaitListId id;
    private final int capacity;
    private final WaitListType type; // FIFO lub PRIORITIZED
    private final Queue<Element> queue;
    
    // Operacje
    boolean add(Element element);
    Element poll(); // Pobiera i usuwa pierwszy element
    boolean remove(Element element);
    boolean removeByValue(UUID value);
}
```

### Typy list oczekujących

#### FIFO (First In, First Out)

Elementy są obsługiwane w kolejności dodania - klasyczna kolejka:

```java
WaitList waitList = WaitList.waitListWithCapacityOf(100);
waitList.add(Element.of(customerId1));
waitList.add(Element.of(customerId2));
waitList.add(Element.of(customerId3));

// Pobieranie w kolejności: customerId1, customerId2, customerId3
Element first = waitList.poll(); // customerId1
Element second = waitList.poll(); // customerId2
```

#### PRIORITIZED (Priorytetowa)

Elementy są obsługiwane według priorytetu (niższy numer = wyższy priorytet):

```java
WaitList waitList = WaitList.prioritizedWaitListWithCapacityOf(100);
waitList.add(Element.of(customerId1, 3)); // Priorytet 3
waitList.add(Element.of(customerId2, 1)); // Priorytet 1 (najwyższy)
waitList.add(Element.of(customerId3, 2)); // Priorytet 2

// Pobieranie w kolejności priorytetów: customerId2, customerId3, customerId1
Element first = waitList.poll(); // customerId2 (priorytet 1)
Element second = waitList.poll(); // customerId3 (priorytet 2)
Element third = waitList.poll(); // customerId1 (priorytet 3)
```

### Element kolejki

```java
record Element(UUID value, int priority) {
    static Element of(UUID value) {
        return new Element(value, 0); // Domyślny priorytet dla FIFO
    }
    
    static Element of(UUID value, int priority) {
        return new Element(value, priority);
    }
}
```

## Przykłady użycia

### Przykład 1: System rezerwacji biletów

```java
WaitLists waitLists = new WaitLists(repository);

// Utworzenie listy oczekujących dla koncertu
WaitList concertWaitList = waitLists.registerFIFOWaitListFor(500);

// Klienci zapisują się na listę
waitLists.addToWaitList(concertWaitList.id(), customerId1);
waitLists.addToWaitList(concertWaitList.id(), customerId2);
waitLists.addToWaitList(concertWaitList.id(), customerId3);

// Gdy zwolni się miejsce, pobieramy pierwszego z kolejki
WaitList list = waitLists.loadWaitListBy(concertWaitList.id());
Element nextCustomer = list.poll(); // customerId1

// Klient może się wypisać z listy
waitLists.removeFromWaitList(concertWaitList.id(), customerId2);
```

### Przykład 2: System kolejkowy z priorytetami

```java
// Lista priorytetowa dla klientów VIP
WaitList vipWaitList = waitLists.registerPrioritizedWaitListFor(50);

// Klient VIP z najwyższym priorytetem
waitLists.addToWaitList(vipWaitList.id(), vipCustomerId, 1);

// Zwykły klient VIP
waitLists.addToWaitList(vipWaitList.id(), regularVipId, 5);

// Obsługa w kolejności priorytetów
Element next = vipWaitList.poll(); // Najpierw vipCustomerId (priorytet 1)
```

### Przykład 3: Integracja z Availability

```java
// Próba zablokowania zasobu
Result<AssetLockRejected, AssetLocked> lockResult = 
    availabilityService.lock(assetId, ownerId, duration);

if (lockResult.failure()) {
    // Zasób niedostępny - dodaj do listy oczekujących
    waitLists.addToWaitList(waitListId, ownerId.value());
    
    // Powiadom klienta, że został dodany do listy
    notificationService.notifyAddedToWaitList(ownerId);
}

// Gdy zasób zostanie zwolniony
void onAssetUnlocked(AssetUnlocked event) {
    WaitList waitList = waitLists.loadWaitListBy(waitListId);
    Element next = waitList.poll();
    
    if (next != null) {
        // Próba zablokowania dla następnego w kolejce
        availabilityService.lock(
            event.assetId(), 
            OwnerId.of(next.value()), 
            Duration.ofHours(2)
        );
    }
}
```

## Architektura rozwiązania

### Warstwa domenowa

```java
class WaitList {
    private final WaitListId id;
    private final int capacity;
    private final WaitListType type;
    private final Queue<Element> queue;
    
    // Implementacja używa:
    // - LinkedBlockingQueue dla FIFO
    // - PriorityQueue dla PRIORITIZED
}
```

### Warstwa aplikacyjna

```java
@Service
class WaitLists {
    private final WaitListRepository repository;
    
    WaitList registerFIFOWaitListFor(int capacity) {
        WaitList waitList = WaitList.waitListWithCapacityOf(capacity);
        repository.save(waitList);
        return waitList;
    }
    
    void addToWaitList(WaitListId waitListId, UUID value) {
        WaitList waitList = repository.findIfExistsBy(waitListId);
        waitList.add(Element.of(value));
        repository.save(waitList);
    }
}
```

### Repozytorium

```java
interface WaitListRepository {
    Optional<WaitList> findBy(WaitListId waitListId);
    void save(WaitList waitList);
    default WaitList findIfExistsBy(WaitListId waitListId) {
        return findBy(waitListId)
            .orElseThrow(() -> new IllegalStateException(
                "Wait list of given ID does not exist"));
    }
}
```

## Walidacja i ograniczenia

### Pojemność

Lista oczekujących ma ograniczoną pojemność:

```java
WaitList waitList = WaitList.waitListWithCapacityOf(2);
waitList.add(Element.of(uuid1));
waitList.add(Element.of(uuid2));

// Próba dodania trzeciego elementu rzuci wyjątek
waitList.add(Element.of(uuid3)); // IllegalStateException
```

### Usuwanie elementów

Można usuwać elementy z dowolnego miejsca w kolejce:

```java
waitList.add(Element.of(uuid1));
waitList.add(Element.of(uuid2));
waitList.add(Element.of(uuid3));

// Usunięcie środkowego elementu
waitList.removeByValue(uuid2);

// Teraz kolejka: uuid1, uuid3
```

## Integracja z innymi archetypami

### Z Availability

Waitlist jest naturalnym uzupełnieniem Availability:
- Gdy zasób jest niedostępny, klient trafia na listę oczekujących
- Gdy zasób zostaje zwolniony, pierwszy z listy otrzymuje dostęp

### Z Party

Elementy w kolejce mogą być powiązane z `PartyId`:
- Identyfikacja klienta oczekującego
- Powiadomienia o dostępności zasobu

### Z Ordering

Zamówienia mogą być umieszczane w kolejce:
- Kolejkowanie zamówień, gdy brakuje zasobów
- Priorytetyzacja zamówień

## Zaawansowane scenariusze

### Automatyczne wygasanie

Można dodać logikę automatycznego usuwania nieaktywnych elementów:

```java
void cleanupExpiredElements(WaitList waitList, Duration maxWaitTime) {
    // Usuń elementy starsze niż maxWaitTime
    // Implementacja zależy od wymagań biznesowych
}
```

### Powiadomienia

Integracja z systemem powiadomień:

```java
void notifyNextInQueue(WaitList waitList, AssetId assetId) {
    Element next = waitList.poll();
    if (next != null) {
        notificationService.notify(
            OwnerId.of(next.value()),
            "Zasób " + assetId + " jest teraz dostępny!"
        );
    }
}
```

### Statystyki

Śledzenie metryk kolejki:

```java
class WaitListStats {
    int currentSize();
    int capacity();
    Duration averageWaitTime();
    int elementsRemoved();
}
```

## Zalety archetypu

1. **Prostota** - łatwy w zrozumieniu i implementacji
2. **Elastyczność** - obsługuje zarówno FIFO jak i priorytety
3. **Sprawiedliwość** - zapewnia kolejność obsługi
4. **Skalowalność** - może obsługiwać duże kolejki
5. **Rozszerzalność** - łatwo dodać nowe funkcje (wygaśnięcie, powiadomienia)

## Ograniczenia

1. **Pamięć** - wszystkie elementy są przechowywane w pamięci
2. **Brak trwałości** - w implementacji in-memory dane znikają po restarcie
3. **Brak rozproszenia** - trudne do skalowania poziomo bez dodatkowej infrastruktury

## Kiedy używać Waitlist?

✅ **Użyj gdy:**
- Masz ograniczone zasoby
- Chcesz zachować kolejność zgłoszeń
- Potrzebujesz priorytetyzacji
- System nie wymaga bardzo zaawansowanych funkcji kolejkowania

❌ **Rozważ alternatywy gdy:**
- Potrzebujesz bardzo zaawansowanego zarządzania kolejkami (np. RabbitMQ, Kafka)
- Kolejki muszą być rozproszone między serwerami
- Potrzebujesz gwarancji dostarczenia wiadomości
- Kolejki są bardzo duże (miliony elementów)

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/waitlist/`

Kluczowe klasy:
- `WaitList` - główna klasa domenowa
- `WaitLists` - serwis aplikacyjny
- `WaitListRepository` - repozytorium
- `Element` - element kolejki
- `WaitListType` - typ kolejki (FIFO, PRIORITIZED)

## Podsumowanie

Waitlist to prosty, ale skuteczny archetyp zarządzania kolejkami oczekujących. Idealny dla systemów, które muszą zapamiętać kolejność zgłoszeń i obsłużyć je, gdy zasoby staną się dostępne. Doskonale uzupełnia archetyp Availability i może być zintegrowany z Ordering oraz Party.

---

**Źródła:**
- Kod źródłowy: `archetypes/waitlist/`
- [Software Archetypes](https://www.softwarearchetypes.com/archetypes/waitlist/)
- Agenda szkolenia: `agenda.md` - Moduł 7: Inventory (Lekcja 6)

