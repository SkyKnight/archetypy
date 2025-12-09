# Configurator - Konfigurator produktów

## Wprowadzenie

Archetyp **Configurator** to model zarządzania konfiguracją produktów z złożonymi regułami zależności między opcjami. Umożliwia dynamiczną walidację konfiguracji produktu, zapewniając, że wybrane opcje są zgodne z regułami biznesowymi.

Źródło: Kod źródłowy w `archetypes/configurator/`

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

Wiele produktów oferuje możliwość konfiguracji:
- **Samochody** - wybór silnika, koloru, wyposażenia
- **Komputery** - wybór procesora, pamięci, dysku
- **Usługi telekomunikacyjne** - wybór pakietu, dodatków, opcji
- **Oprogramowanie** - wybór modułów, licencji, funkcji

### Poziom 2: Reguły zależności

Opcje nie są niezależne - istnieją reguły:
- **Wykluczenia**: "Jeśli wybierzesz silnik V8, nie możesz wybrać małego bagażnika"
- **Wymagania**: "Jeśli wybierzesz nawigację, musisz wybrać ekran dotykowy"
- **Warunkowe**: "Jeśli wybierzesz pakiet Premium, możesz wybrać opcję X"
- **Jeden z wielu**: "Musisz wybrać jeden z: opcja A, B lub C"

### Poziom 3: Spójność konfiguracji

System musi zapewnić, że konfiguracja jest zawsze spójna:
- Nie można wybrać opcji wykluczających się
- Wszystkie wymagane opcje muszą być wybrane
- Reguły muszą być sprawdzane w czasie rzeczywistym

## Rozwiązanie: Configurator Archetype

### Podstawowa struktura

Archetyp Configurator używa **SAT Solver** (Boolean Satisfiability Problem solver) do walidacji konfiguracji. Reguły są konwertowane na klauzule logiczne, a solver sprawdza, czy konfiguracja jest spełnialna.

### Kluczowe pojęcia

#### Option (Opcja)

Reprezentuje pojedynczą opcję konfiguracji:

```java
record Option(Integer id) {}
```

#### Rule (Reguła)

Reguła definiuje zależności między opcjami:

```java
public interface Rule {
    List<Clause> toClause(); // Konwersja do klauzul SAT
}
```

#### Typy reguł

**ExcludeRule** - opcje wykluczają się wzajemnie:

```java
record ExcludeRule(Option option, Option excluded) implements Rule {
    @Override
    public List<Clause> toClause() {
        // Jeśli option jest wybrane, excluded nie może być wybrane
        // (NOT option OR NOT excluded)
        return List.of(new Clause(List.of(-option.id(), -excluded.id())));
    }
}
```

**IncludeRule** - opcje muszą być wybrane razem:

```java
record IncludeRule(Option option, Option included) implements Rule {
    @Override
    public List<Clause> toClause() {
        // Jeśli option jest wybrane, included musi być wybrane
        // (NOT option OR included)
        return List.of(new Clause(List.of(-option.id(), included.id())));
    }
}
```

**IncludeOneOfRule** - jedna z opcji musi być wybrana:

```java
record IncludeOneOfRule(Option ifTaken, List<Option> oneHasToBeTaken) implements Rule {
    @Override
    public List<Clause> toClause() {
        // Jeśli ifTaken jest wybrane, przynajmniej jedna z oneHasToBeTaken musi być wybrana
        // (NOT ifTaken OR option1 OR option2 OR ...)
        return List.of(new Clause(
            Stream.concat(
                Stream.of(-ifTaken.id()),
                oneHasToBeTaken.stream().map(Option::id)
            ).toList()
        ));
    }
}
```

### Proces konfiguracji

#### 1. Definicja konfiguracji

```java
CarConfigurationDefinitionFacade definitionFacade = 
    new CarConfigurationDefinitionFacade(optionsRepository, dpllSolver);

CarConfigId carConfig = CarConfigId.random();

// Dodaj opcje
definitionFacade.addOptions(carConfig, List.of(
    new Option(1), // Silnik V6
    new Option(2), // Silnik V8
    new Option(3), // Nawigacja
    new Option(4)  // Ekran dotykowy
));

// Reguła: V8 wyklucza mały bagażnik
definitionFacade.cantBeTakenTogether(carConfig, 
    new Option(2), // V8
    new Option(5)  // Mały bagażnik
);

// Reguła: Nawigacja wymaga ekranu dotykowego
definitionFacade.mustBeTakenTogether(carConfig, 
    List.of(new Option(3), new Option(4))
);
```

#### 2. Proces konfiguracji

```java
CarConfigurationFacade configFacade = 
    new CarConfigurationFacade(optionsRepository, processRepository, dpllSolver);

CarConfigProcessId processId = CarConfigProcessId.random();

// Rozpocznij proces konfiguracji
configFacade.start(processId, carConfig);

// Użytkownik wybiera opcje
configFacade.pickOption(processId, new PickedOption(new Option(3))); // Nawigacja

// System automatycznie dodaje wymagane opcje
// Ekran dotykowy (opcja 4) jest automatycznie wybrany

// Próba wyboru wykluczającej opcji
configFacade.pickOption(processId, new PickedOption(new Option(2))); // V8
configFacade.pickOption(processId, new PickedOption(new Option(5))); // Mały bagażnik
// ❌ Błąd: "Configuration is not satisfiable after pick!"
```

### SAT Solver

Archetyp używa algorytmu **DPLL** (Davis-Putnam-Logemann-Loveland) do rozwiązywania problemu SAT:

```java
public class DPLLSolver {
    public boolean solve(List<Clause> clauses, Map<Integer, Boolean> assignment) {
        // Algorytm DPLL do sprawdzania spełnialności
        // Zwraca true jeśli konfiguracja jest spełnialna
    }
}
```

**Klauzula** reprezentuje warunek logiczny:

```java
record Clause(List<Integer> literals) {}
// Literały: dodatnie = opcja wybrana, ujemne = opcja nie wybrana
// Klauzula jest spełniona jeśli przynajmniej jeden literał jest prawdziwy
```

## Przykłady użycia

### Przykład 1: Konfiguracja samochodu

```java
// Definicja konfiguracji samochodu
CarConfigId dacia = CarConfigId.random();

Option sunroof = new Option(1);
Option leatherSeats = new Option(2);
Option bluetooth = new Option(3);
Option parkingSensors = new Option(4);

// Reguły
definitionFacade.cantBeTakenTogether(dacia, sunroof, bluetooth);
definitionFacade.mustBeTakenTogether(dacia, List.of(leatherSeats, parkingSensors));

// Proces konfiguracji
CarConfigProcessId process = CarConfigProcessId.random();
configFacade.start(process, dacia);

// Użytkownik wybiera
configFacade.pickOption(process, new PickedOption(sunroof)); // OK
configFacade.pickOption(process, new PickedOption(leatherSeats)); // OK
// parkingSensors automatycznie dodany

// Próba wyboru wykluczającej opcji
configFacade.pickOption(process, new PickedOption(bluetooth)); 
// ❌ Błąd: sunroof i bluetooth się wykluczają
```

### Przykład 2: Konfiguracja pakietu telekomunikacyjnego

```java
Option basicPackage = new Option(1);
Option premiumPackage = new Option(2);
Option extraData = new Option(3);
Option extraMinutes = new Option(4);

// Reguła: Premium wymaga dodatkowych danych lub minut
definitionFacade.oneOfMustBeTaken(dacia, premiumPackage, 
    List.of(extraData, extraMinutes));

// Reguła: Basic i Premium się wykluczają
definitionFacade.cantBeTakenTogether(dacia, basicPackage, premiumPackage);
```

### Przykład 3: Walidacja spójności

```java
// Sprawdź czy konfiguracja jest spójna
boolean isSatisfiable = dpllSolver.solve(
    rules.stream()
        .map(Rule::toClause)
        .flatMap(List::stream)
        .toList(),
    pickedOptionsMap
);

if (!isSatisfiable) {
    throw new IllegalArgumentException("Configuration is not satisfiable");
}
```

## Architektura rozwiązania

### Warstwa definicji

```java
public class CarConfigurationDefinitionFacade {
    // Definiowanie opcji i reguł
    void addOption(CarConfigId id, Option option);
    void cantBeTakenTogether(CarConfigId id, Option a, Option b);
    void mustBeTakenTogether(CarConfigId id, List<Option> options);
    void oneOfMustBeTaken(CarConfigId id, Option ifTaken, List<Option> options);
}
```

### Warstwa procesu

```java
public class CarConfigurationFacade {
    // Proces konfiguracji przez użytkownika
    void start(CarConfigProcessId processId, CarConfigId configId);
    void pickOption(CarConfigProcessId processId, PickedOption option);
    Set<Option> getNonPickedOptions(CarConfigProcessId processId);
}
```

### Proces konfiguracji

```java
public class CarConfigurationProcess {
    private Set<Option> blockedOptions;      // Opcje zablokowane przez reguły
    private Set<PickedOption> pickedOptions; // Opcje wybrane przez użytkownika
    private Set<Option> possibleOptions;    // Wszystkie dostępne opcje
    private Set<Rule> rulesInDuty;          // Aktywne reguły
    
    void pick(PickedOption pickedOption) {
        if (blockedOptions.contains(pickedOption.option())) {
            throw new IllegalArgumentException("Cannot pick blocked option");
        }
        pickedOptions.add(pickedOption);
        // Aktualizuj zablokowane opcje na podstawie reguł
    }
}
```

## Integracja z innymi archetypami

### Z Product

Configurator jest ściśle powiązany z Product:
- Opcje konfiguracji mogą być `ProductFeatureInstance`
- Konfiguracja definiuje wariant produktu
- Gotowa konfiguracja może być zapisana jako `ProductType`

### Z Pricing

Konfiguracja wpływa na cenę:
- Różne opcje mają różne ceny
- Cena jest kalkulowana na podstawie wybranych opcji
- Reguły cenowe mogą być powiązane z regułami konfiguracji

### Z Ordering

Konfiguracja jest częścią zamówienia:
- Zamówienie zawiera wybraną konfigurację
- Walidacja konfiguracji przed złożeniem zamówienia
- Konfiguracja jest zapisywana w `OrderItem`

## Zaawansowane scenariusze

### Warunkowe reguły

Reguły mogą być warunkowe:

```java
// Jeśli wybierzesz opcję A, to B i C się wykluczają
definitionFacade.excludedConditionally(configId, optionA, 
    List.of(optionB, optionC));
```

### Dynamiczne blokowanie

Opcje mogą być dynamicznie blokowane na podstawie już wybranych:

```java
// Po wyborze opcji, system automatycznie blokuje niezgodne
void updateBlockedOptions(CarConfigurationProcess process) {
    // Przelicz zablokowane opcje na podstawie reguł
    // i aktualnie wybranych opcji
}
```

### Sugestie opcji

System może sugerować opcje:

```java
Set<Option> suggestedOptions(CarConfigurationProcess process) {
    // Opcje, które są zgodne z aktualną konfiguracją
    // i nie są jeszcze wybrane
}
```

## Zalety archetypu

1. **Automatyczna walidacja** - system zapewnia spójność konfiguracji
2. **Elastyczność reguł** - łatwe dodawanie nowych reguł
3. **Matematyczna poprawność** - użycie SAT solvera gwarantuje poprawność
4. **Czas rzeczywisty** - walidacja w trakcie konfiguracji
5. **Rozszerzalność** - łatwe dodawanie nowych typów reguł

## Ograniczenia

1. **Złożoność obliczeniowa** - SAT jest problemem NP-zupełnym
2. **Ograniczenia solvera** - dla bardzo złożonych reguł może być wolny
3. **Brak wyjaśnień** - solver nie zawsze wyjaśnia, dlaczego konfiguracja jest nieprawidłowa
4. **Statyczność reguł** - reguły muszą być zdefiniowane z góry

## Kiedy używać Configurator?

✅ **Użyj gdy:**
- Produkty mają złożone opcje konfiguracji
- Istnieją reguły zależności między opcjami
- Potrzebujesz automatycznej walidacji
- Konfiguracja jest wykonywana przez użytkownika w czasie rzeczywistym

❌ **Rozważ alternatywy gdy:**
- Konfiguracja jest bardzo prosta (kilka niezależnych opcji)
- Reguły są bardzo złożone i nieliniowe
- Potrzebujesz bardzo szybkiej walidacji (mikrosekundy)
- Reguły zmieniają się bardzo często

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/configurator/`

Kluczowe klasy:
- `CarConfigurationDefinitionFacade` - definicja konfiguracji
- `CarConfigurationFacade` - proces konfiguracji
- `CarConfigurationProcess` - stan procesu
- `Rule` - interfejs reguł
- `DPLLSolver` - solver SAT
- `Clause` - klauzula logiczna
- `Option` - opcja konfiguracji

## Podsumowanie

Configurator to zaawansowany archetyp zarządzania konfiguracją produktów z użyciem SAT solvera do walidacji spójności. Idealny dla systemów, gdzie produkty mają złożone opcje z regułami zależności. Doskonale integruje się z Product, Pricing i Ordering.

---

**Źródła:**
- Kod źródłowy: `archetypes/configurator/`
- [Wikipedia - Boolean Satisfiability Problem](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem)
- [Wikipedia - DPLL Algorithm](https://en.wikipedia.org/wiki/DPLL_algorithm)
- Agenda szkolenia: `agenda.md` - Moduł 2: Produkt i katalog (Lekcja 5)

