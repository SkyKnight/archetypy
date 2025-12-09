# Simple Availability - Podstawowy archetyp dostępności

## Wprowadzenie

Archetyp **Simple Availability** reprezentuje podstawowy model zarządzania dostępnością zasobów w systemach, gdzie nie potrzebujemy zaawansowanego zarządzania czasem (jak w Timed Availability), ale wystarczy nam proste śledzenie stanu: dostępny, zablokowany, wycofany z użytku.

Źródło: [Software Archetypes - Availability](https://www.softwarearchetypes.com/archetypes/availability/)

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

Większość systemów musi zarządzać dostępnością zasobów. Przykłady:
- System wypożyczalni sprzętu - czy dany przedmiot jest dostępny do wypożyczenia?
- System rezerwacji sal - czy sala jest wolna?
- System zarządzania flotą pojazdów - czy samochód może być użyty?

### Poziom 2: Różne powody niedostępności

Zasób może być niedostępny z różnych powodów:
- **Zablokowany przez użytkownika** - ktoś zarezerwował zasób
- **W konserwacji** - zasób wymaga naprawy lub przeglądu
- **Wycofany z użytku** - zasób został trwale wyłączony z eksploatacji

### Poziom 3: Reguły przejść między stanami

Nie wszystkie przejścia między stanami są dozwolone:
- Nie można zablokować zasobu, który jest w konserwacji
- Nie można wycofać zasobu, który jest aktualnie zablokowany
- Nie można rozpocząć konserwacji zasobu, który jest zablokowany

## Rozwiązanie: Simple Availability Archetype

### Podstawowa struktura

Archetyp Simple Availability opiera się na koncepcji **Lock** (blokady), która reprezentuje powód niedostępności zasobu:

```java
public class AssetAvailability {
    private final AssetId assetId;
    private Lock currentLock = new MaintenanceLock(); // Domyślnie w konserwacji
    
    // Trzy typy blokad:
    // - MaintenanceLock: zasób w konserwacji
    // - WithdrawalLock: zasób wycofany z użytku  
    // - OwnerLock: zasób zablokowany przez konkretnego właściciela
}
```

### Stany zasobu

1. **Dostępny** (`currentLock == null`) - zasób może być zablokowany przez każdego
2. **Zablokowany przez właściciela** (`OwnerLock`) - zasób zarezerwowany dla konkretnej osoby/systemu
3. **W konserwacji** (`MaintenanceLock`) - zasób wymaga naprawy/przeglądu
4. **Wycofany** (`WithdrawalLock`) - zasób trwale wyłączony z użytku

### Operacje

#### Aktywacja zasobu

```java
public Result<AssetActivationRejected, AssetActivated> activate() {
    if (currentLock instanceof MaintenanceLock) {
        currentLock = null; // Zasób staje się dostępny
        return Result.success(AssetActivated.from(assetId));
    }
    return Result.failure(AssetActivationRejected.from(assetId, 
        "ASSET_ALREADY_ACTIVATED"));
}
```

#### Blokowanie zasobu

```java
public Result<AssetLockRejected, AssetLocked> lockFor(OwnerId ownerId, Duration time) {
    if (currentLock == null) {
        LocalDateTime validUntil = LocalDateTime.now().plus(time);
        currentLock = new OwnerLock(ownerId, validUntil);
        return Result.success(AssetLocked.from(assetId, ownerId, validUntil));
    }
    return Result.failure(AssetLockRejected.from(assetId, ownerId, 
        "ASSET_CURRENTLY_LOCKED"));
}
```

#### Wycofanie zasobu

```java
public Result<AssetWithdrawalRejected, AssetWithdrawn> withdraw() {
    if (currentLock == null || currentLock instanceof MaintenanceLock) {
        currentLock = new WithdrawalLock();
        return Result.success(AssetWithdrawn.from(assetId));
    }
    return Result.failure(AssetWithdrawalRejected.from(assetId, 
        "ASSET_LOCKED_REASON"));
}
```

## Przykłady użycia

### Przykład 1: System wypożyczalni rowerów

```java
// Rejestracja nowego roweru
availabilityService.registerAssetWith(AssetId.of("BIKE-001"));

// Aktywacja roweru (gotowy do wypożyczenia)
availabilityService.activate(AssetId.of("BIKE-001"));

// Klient wypożycza rower na 2 godziny
availabilityService.lock(
    AssetId.of("BIKE-001"), 
    OwnerId.of("CUSTOMER-123"), 
    Duration.ofHours(2)
);

// Po zwrocie - odblokowanie
availabilityService.unlock(
    AssetId.of("BIKE-001"), 
    OwnerId.of("CUSTOMER-123"), 
    LocalDateTime.now()
);

// Rower wymaga naprawy - wycofanie
availabilityService.withdraw(AssetId.of("BIKE-001"));
```

### Przykład 2: System zarządzania salami konferencyjnymi

```java
// Sala dostępna
AssetAvailability sala = AssetAvailability.of(AssetId.of("SALA-A"));

// Rezerwacja sali na spotkanie
sala.lockFor(OwnerId.of("MEETING-456"), Duration.ofHours(2));

// Sala w konserwacji (czyszczenie, remont)
sala.withdraw();
sala.activate(); // Po zakończeniu konserwacji
```

## Różnice między Simple a Timed Availability

| Aspekt | Simple Availability | Timed Availability |
|--------|---------------------|-------------------|
| **Zarządzanie czasem** | Podstawowe (czas wygaśnięcia blokady) | Zaawansowane (segmenty czasowe) |
| **Konflikty czasowe** | Sprawdzane na poziomie zasobu | Sprawdzane na poziomie segmentów |
| **Złożoność** | Niska | Wysoka |
| **Przypadki użycia** | Proste systemy rezerwacji | Systemy z wieloma równoległymi rezerwacjami |
| **Wydajność** | Wystarczająca dla małych systemów | Zoptymalizowana dla dużych obciążeń |

## Architektura rozwiązania

### Warstwa domenowa

```java
// Główna klasa domenowa
public class AssetAvailability {
    private final AssetId assetId;
    private Lock currentLock;
    
    // Operacje biznesowe
    public Result<AssetActivationRejected, AssetActivated> activate() { ... }
    public Result<AssetLockRejected, AssetLocked> lockFor(...) { ... }
    public Result<AssetWithdrawalRejected, AssetWithdrawn> withdraw() { ... }
}
```

### Warstwa aplikacyjna

```java
@Service
public class AvailabilityService {
    private final AssetAvailabilityRepository repository;
    private final DomainEventsPublisher domainEventsPublisher;
    
    public Result<AssetLockRejected, AssetLocked> lock(
        AssetId assetId, 
        OwnerId ownerId, 
        Duration time
    ) {
        return repository
            .findBy(assetId)
            .map(asset -> handle(asset, asset.lockFor(ownerId, time)))
            .orElse(Result.failure(...));
    }
}
```

### Wydarzenia domenowe

System emituje wydarzenia dla każdej operacji:
- `AssetActivated` - zasób został aktywowany
- `AssetLocked` - zasób został zablokowany
- `AssetUnlocked` - zasób został odblokowany
- `AssetWithdrawn` - zasób został wycofany
- `AssetLockExpired` - blokada wygasła

## Zalety archetypu

1. **Prostota** - łatwy do zrozumienia i implementacji
2. **Elastyczność** - obsługuje różne powody niedostępności
3. **Bezpieczeństwo** - walidacja przejść między stanami
4. **Rozszerzalność** - łatwo dodać nowe typy blokad
5. **Idempotencja** - operacje można powtarzać bezpiecznie

## Ograniczenia

1. **Brak zarządzania czasem** - nie obsługuje złożonych scenariuszy czasowych
2. **Konflikty** - może być problematyczne przy wielu równoległych żądaniach
3. **Skalowalność** - dla bardzo dużych systemów lepsze jest Timed Availability

## Kiedy używać Simple Availability?

✅ **Użyj gdy:**
- Masz prosty system rezerwacji
- Nie potrzebujesz zaawansowanego zarządzania czasem
- Zasoby są blokowane na krótkie okresy
- Nie masz wielu równoległych rezerwacji

❌ **Nie używaj gdy:**
- Potrzebujesz precyzyjnego zarządzania czasem
- Masz wiele nakładających się rezerwacji
- System musi obsługiwać bardzo duże obciążenia
- Potrzebujesz zaawansowanych zapytań kalendarzowych

## Integracja z innymi archetypami

### Z Party
- `OwnerId` może być powiązane z `PartyId`
- Blokady mogą być przypisane do konkretnych podmiotów

### Z Inventory
- Simple Availability może być używany do śledzenia dostępności w Inventory
- Inventory zarządza ilością, Availability zarządza stanem

### Z Ordering
- Zamówienia mogą blokować zasoby używając Simple Availability
- Po realizacji zamówienia zasób jest odblokowywany

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/availability/simple-availability/`

Kluczowe klasy:
- `AssetAvailability` - główna klasa domenowa
- `AvailabilityService` - serwis aplikacyjny
- `AssetAvailabilityRepository` - repozytorium
- `Lock` (sealed interface) - reprezentacja blokad

## Podsumowanie

Simple Availability to podstawowy archetyp zarządzania dostępnością, idealny dla systemów, które nie wymagają zaawansowanego zarządzania czasem. Pozwala na bezpieczne zarządzanie stanem zasobów z walidacją przejść między stanami i emisją wydarzeń domenowych.

---

**Źródła:**
- [Software Archetypes - Availability](https://www.softwarearchetypes.com/archetypes/availability/)
- Kod źródłowy: `archetypes/availability/simple-availability/`
- Agenda szkolenia: `agenda.md` - Moduł 7: Inventory

