# Party - Tożsamość i role

## Wprowadzenie

Archetyp **Party** reprezentuje model zarządzania podmiotami (osobami, organizacjami) i ich rolami w systemie. To fundamentalny archetyp, który rozwiązuje problem pomieszania tożsamości z rolami.

Źródło: Agenda szkolenia - Moduł 5: Party, kod źródłowy w `archetypes/party/`, dokumentacja w `catalog/party.md`

## Problem biznesowy

### Poziom 1: Wprowadzenie - tożsamość vs rola

Większość oprogramowania jest przeznaczona dla różnych typów użytkowników końcowych: indywidualnych użytkowników, pracowników, innych aplikacji i systemów. Często pojawia się wyzwanie budowania systemu zarządzania użytkownikami.

**Problem:** Pomieszanie tożsamości (kim jest podmiot) z rolą (jaką rolę pełni).

### Poziom 2: Narastająca złożoność typów podmiotów

Typowy rozwój problemu:

1. **Początkowo:** Klasa `User` z podstawowymi danymi
2. **Potem:** Dodanie flagi `boolean customer`
3. **Następnie:** Dodanie pól dla firm (`companyName`, `taxNumber`)
4. **W końcu:** Mnożenie typów (`User`, `Customer`, `Lead`, `Partner`)

**Problemy:**
- Duplikacja danych
- Niespójność między modułami
- Trudność w zarządzaniu relacjami
- Brak możliwości zmiany ról w czasie

### Poziom 3: Złożone scenariusze

- Osoba może być użytkownikiem, klientem i partnerem jednocześnie
- Firma może być klientem i dostawcą
- Użytkownik może reprezentować firmę
- Podmiot może zmieniać role w czasie

## Rozwiązanie: Party Archetype

### Kluczowa idea

**Centrum modelu to nie rola, ale podmiot (osoba lub organizacja).**

Zamiast modelu opartego na rolach (`User`, `Customer`, `Partner`), używamy modelu opartego na podmiocie (`Party`) z dynamicznymi rolami.

### Podstawowa struktura

```java
public sealed abstract class Party permits Organization, Person {
    private final PartyId partyId;
    private final Set<Role> roles;                    // Dynamiczne role
    private final Set<RegisteredIdentifier> registeredIdentifiers; // NIP, PESEL, etc.
    private final Version version;
    
    // Operacje
    Result<RoleAdditionFailed, Party> add(Role role);
    Result<RoleRemovalFailed, Party> remove(Role role);
    Result<RegisteredIdentifierAdditionFailed, Party> add(RegisteredIdentifier identifier);
}
```

### Typy Party

#### Person (Osoba)

```java
public final class Person extends Party {
    private PersonalData personalData; // Imię, nazwisko, data urodzenia
    
    Person(PartyId id, PersonalData personalData, Set<Role> roles, ...) {
        super(id, roles, registeredIdentifiers, version);
        this.personalData = personalData;
    }
}
```

#### Organization (Organizacja)

```java
public final class Organization extends Party {
    private OrganizationName organizationName; // Nazwa firmy
    
    Organization(PartyId id, OrganizationName name, Set<Role> roles, ...) {
        super(id, roles, registeredIdentifiers, version);
        this.organizationName = name;
    }
}
```

### PartyId

Krytyczne jest użycie unikalnego identyfikatora dla wszystkich typów Party:

```java
record PartyId(UUID value) {
    static PartyId newOne() {
        return new PartyId(UUID.randomUUID());
    }
}
```

**Dlaczego nie używać semantycznych kluczy?**
- **NIP/PESEL** - nie każdy podmiot ma NIP/PESEL
- **Numer telefonu** - numery są ponownie używane
- **Email** - nie zawsze weryfikowany, może być współdzielony

### Role

Role są dynamiczne i mogą być dodawane/usuwane:

```java
public sealed abstract class Party permits Organization, Person {
    private final Set<Role> roles;
    
    Result<RoleAdditionFailed, Party> add(Role role) {
        if (!roles.contains(role)) {
            roles.add(role);
            events.add(new RoleAdded(partyId.asString(), role.asString()));
        }
        return Result.success(this);
    }
    
    Result<RoleRemovalFailed, Party> remove(Role role) {
        if (roles.contains(role)) {
            roles.remove(role);
            events.add(new RoleRemoved(partyId.asString(), role.asString()));
        }
        return Result.success(this);
    }
}
```

**Przykłady ról:**
- `Role.of("CUSTOMER")`
- `Role.of("SUPPLIER")`
- `Role.of("USER")`
- `Role.of("PARTNER")`

### RegisteredIdentifier

Identyfikatory rejestrowe (NIP, PESEL, numer paszportu):

```java
public interface RegisteredIdentifier {
    String type();      // "NIP", "PESEL", "PASSPORT"
    String asString();  // Wartość identyfikatora
}

// Przykład
RegisteredIdentifier nip = new TaxIdentificationNumber("1234567890");
party.add(nip);
```

## Przykłady użycia

### Przykład 1: Osoba z wieloma rolami

```java
PartiesFacade parties = new PartiesFacade(repository);

// Utworzenie osoby
Person person = parties.registerPersonFor(
    PersonalData.of("Jan", "Kowalski", LocalDate.of(1980, 1, 1)),
    Set.of(Role.of("USER")),
    Set.of()
);

// Dodanie roli klienta
person = person.add(Role.of("CUSTOMER"));

// Dodanie roli partnera
person = person.add(Role.of("PARTNER"));

// Teraz osoba ma 3 role: USER, CUSTOMER, PARTNER
```

### Przykład 2: Firma jako klient i dostawca

```java
// Utworzenie organizacji
Organization company = parties.registerCompanyFor(
    OrganizationName.of("ABC Sp. z o.o."),
    Set.of(Role.of("CUSTOMER")),
    Set.of(new TaxIdentificationNumber("1234567890"))
);

// Dodanie roli dostawcy
company = company.add(Role.of("SUPPLIER"));

// Firma jest jednocześnie klientem i dostawcą
```

### Przykład 3: Zmiana ról w czasie

```java
// Podmiot zaczyna jako lead
Party lead = parties.registerPersonFor(
    personalData,
    Set.of(Role.of("LEAD")),
    Set.of()
);

// Po podpisaniu umowy - staje się klientem
lead = lead.remove(Role.of("LEAD"));
lead = lead.add(Role.of("CUSTOMER"));

// Po utworzeniu konta użytkownika
lead = lead.add(Role.of("USER"));
```

## Party Relationships

Party mogą mieć relacje między sobą:

```java
public record PartyRelationship(
    PartyRelationshipId id,
    PartyRole from,        // Rola strony "od"
    PartyRole to,          // Rola strony "do"
    RelationshipName name  // Nazwa relacji: "MANAGER_OF", "SUPPLIER_TO", etc.
) {}

// Przykład
PartyRelationship relationship = PartyRelationship.create(
    PartyRole.of(managerId, Role.of("MANAGER")),
    PartyRole.of(employeeId, Role.of("EMPLOYEE")),
    RelationshipName.of("MANAGER_OF")
);
```

### Typy relacji

- **Asymetryczne** - kierunkowe (np. MANAGER_OF, SUPPLIER_TO)
- **Symetryczne** - wzajemne (np. FRIEND_WITH, PARTNER_WITH)

## Adresy (Addresses)

Adresy są modelowane jako osobny agregat:

```java
public sealed interface Address permits GeoAddress {
    AddressId id();
    PartyId partyId();
    Set<AddressUseType> useTypes(); // CONTACT, BILLING, SHIPPING
    AddressDetails addressDetails();
}

// Przykład
GeoAddress address = GeoAddress.create(
    AddressId.newOne(),
    partyId,
    GeoAddressDetails.of(
        "ul. Przykładowa 1",
        "00-001",
        "Warszawa",
        "Polska"
    ),
    Set.of(AddressUseType.CONTACT, AddressUseType.BILLING)
);
```

## Integracja z innymi archetypami

### Z Ordering

```java
Order order = Order.create(
    OrderId.generate(),
    partyId,  // Zamawiający (Party)
    partyId,  // Odbiorca (Party)
    partyId,  // Płatnik (Party)
    executorId
);
```

### Z Accounting

```java
Account account = Account.create(
    AccountId.newOne(),
    AccountType.ASSET,
    AccountName.of("Customer Account: " + party.name())
);
```

### Z Availability

```java
// Blokada zasobu przez Party
availabilityFacade.lock(
    resourceId,
    OwnerId.of(party.id().toString()),
    duration
);
```

## Zalety archetypu

1. **Jedna tożsamość, wiele ról** - unika duplikacji danych
2. **Elastyczność** - łatwa zmiana ról w czasie
3. **Spójność** - jeden model dla wszystkich podmiotów
4. **Skalowalność** - łatwe dodawanie nowych ról
5. **Relacje** - możliwość modelowania złożonych relacji

## Ograniczenia

1. **Złożoność** - może być zbyt skomplikowany dla prostych przypadków
2. **Nauka** - wymaga zrozumienia rozróżnienia tożsamość/rola
3. **Wydajność** - dla bardzo dużych systemów może wymagać optymalizacji

## Kiedy używać Party?

✅ **Użyj gdy:**
- Podmioty mogą mieć wiele ról
- Role zmieniają się w czasie
- Potrzebujesz modelować relacje między podmiotami
- Masz różne typy podmiotów (osoby, firmy)

❌ **Rozważ uproszczenie gdy:**
- Podmioty mają tylko jedną, stałą rolę
- Nie potrzebujesz relacji między podmiotami
- System jest bardzo prosty

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/party/`

Kluczowe klasy:
- `Party` - abstrakcyjna klasa bazowa
- `Person` - osoba
- `Organization` - organizacja
- `PartyId` - identyfikator party
- `Role` - rola
- `RegisteredIdentifier` - identyfikator rejestrowy
- `PartyRelationship` - relacja między party
- `Address` - adres
- `PartiesFacade` - główny interfejs

## Podsumowanie

Party to fundamentalny archetyp zarządzania podmiotami i ich rolami. Kluczowe jest rozróżnienie między tożsamością (kim jest podmiot) a rolą (jaką rolę pełni). Archetyp pozwala na dynamiczne zarządzanie rolami i relacjami między podmiotami.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 5: Party
- Dokumentacja: `catalog/party.md`
- Kod źródłowy: `archetypes/party/`
- [Software Archetypes](https://www.softwarearchetypes.com/archetypes/party/)

