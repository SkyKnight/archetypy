# Generalized Assignment Problem - Uogólniony problem przydziału

## Wprowadzenie

Archetyp **Generalized Assignment Problem (GAP)** to model optymalizacyjny służący do przydzielania ograniczonych zasobów do zadań w sposób maksymalizujący wartość (profit) przy zachowaniu ograniczeń pojemnościowych. Jest to uogólnienie klasycznego problemu plecakowego (knapsack problem) na wiele wymiarów.

Źródło: Kod źródłowy w `archetypes/general-assignment/`

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

W wielu systemach pojawia się potrzeba optymalnego przydziału zasobów:

**Przykłady:**
- **Zarządzanie projektami** - przydzielenie pracowników do projektów tak, aby zmaksymalizować wartość realizowanych projektów
- **Planowanie produkcji** - przydzielenie zadań do maszyn z ograniczoną wydajnością
- **Optymalizacja zasobów** - wybór najlepszych zadań do wykonania przy ograniczonych zasobach
- **Harmonogramowanie** - przydzielenie zadań do slotów czasowych

### Poziom 2: Wielowymiarowe ograniczenia

Zasoby mają wiele wymiarów pojemności:
- Pracownik ma umiejętności: Java, Python, DevOps
- Maszyna ma: czas pracy, moc obliczeniową, pamięć
- Projekt wymaga: określonych umiejętności, czasu, budżetu

### Poziom 3: Optymalizacja wartości

Nie chodzi tylko o przydział, ale o maksymalizację wartości:
- Niektóre projekty są bardziej wartościowe niż inne
- Niektóre zadania przynoszą większy zysk
- Priorytetyzacja według wartości biznesowej

## Rozwiązanie: Generalized Assignment Problem

### Podstawowa struktura

```java
public class MultidimensionalKnapsack {
    public Result calculate(List<Item> items, TotalCapacity totalCapacity) {
        // Algorytm optymalizacyjny
        // Zwraca: wybrane elementy, przydzielone zasoby, całkowitą wartość
    }
}
```

### Kluczowe pojęcia

#### Item (Przedmiot/Zadanie)

Reprezentuje zadanie, projekt lub element do przydzielenia:

```java
public record Item(String name, double value, TotalWeight totalWeight) {
    boolean isWeightZero() {
        return totalWeight().components().isEmpty();
    }
}
```

- `name` - identyfikator zadania
- `value` - wartość biznesowa (profit)
- `totalWeight` - wymagania zasobowe (wielowymiarowe)

#### TotalWeight (Wymagania)

Reprezentuje wielowymiarowe wymagania zadania:

```java
public record TotalWeight(List<WeightDimension> components) {
    static TotalWeight of(WeightDimension... dimensions) {
        return new TotalWeight(List.of(dimensions));
    }
    
    static TotalWeight zero() {
        return new TotalWeight(List.of());
    }
}
```

#### TotalCapacity (Dostępne zasoby)

Reprezentuje dostępne zasoby (wielowymiarowe):

```java
public record TotalCapacity(List<CapacityDimension> capacities) {
    static TotalCapacity of(CapacityDimension... capacities) {
        return new TotalCapacity(List.of(capacities));
    }
    
    static TotalCapacity zero() {
        return new TotalCapacity(List.of());
    }
}
```

#### Result (Wynik)

Wynik optymalizacji:

```java
public record Result(
    Double profit,                                    // Całkowita wartość
    List<Item> chosenItems,                          // Wybrane zadania
    Map<Item, Set<CapacityDimension>> itemToCapacities // Przydział zasobów
) {}
```

## Przykłady użycia

### Przykład 1: Przydział pracowników do projektów

```java
// Projekty do realizacji
Item project1 = new Item(
    "Projekt A", 
    1000.0,  // Wartość projektu
    TotalWeight.of(new DemandedCapability("JAVA"))
);

Item project2 = new Item(
    "Projekt B", 
    2000.0,  // Większa wartość
    TotalWeight.of(new DemandedCapability("PYTHON"))
);

Item project3 = new Item(
    "Projekt C", 
    1500.0,
    TotalWeight.of(new DemandedCapability("JAVA"))
);

// Dostępni pracownicy
CapacityDimension javaDev = new TimedCapability("anna", "JAVA");
CapacityDimension pythonDev = new TimedCapability("zbyniu", "PYTHON");

// Optymalizacja
MultidimensionalKnapsack knapsack = new MultidimensionalKnapsack();
Result result = knapsack.calculate(
    List.of(project1, project2, project3),
    TotalCapacity.of(javaDev, pythonDev)
);

// Wynik: wybrane projekty z maksymalną wartością
// project2 (2000) + project1 lub project3 (1000-1500) = 3000-3500
```

### Przykład 2: Planowanie z czasem

```java
// Projekt wymaga Java developera w określonym czasie
record DemandedTimedCapability(
    String capability, 
    TimeSlot timeSlot
) implements WeightDimension<AvailableTimedCapability> {
    @Override
    public boolean isSatisfiedBy(AvailableTimedCapability capacity) {
        return capacity.capability().equals(capability) &&
               timeSlot.within(capacity.timeSlot());
    }
}

// Dostępny developer z slotem czasowym
record AvailableTimedCapability(
    String id, 
    String capability, 
    TimeSlot timeSlot
) implements CapacityDimension {}

// Projekty
Item project = new Project(
    "PROJECT-1",
    5000,
    List.of(new DemandedTimedCapability("JAVA", 
        new TimeSlot(Instant.parse("2024-01-01T09:00:00Z"),
                     Instant.parse("2024-01-01T17:00:00Z"))))
).toItem();

// Dostępne zasoby
AvailableTimedCapability dev1 = new AvailableTimedCapability(
    "dev1", "JAVA",
    new TimeSlot(Instant.parse("2024-01-01T08:00:00Z"),
                 Instant.parse("2024-01-01T18:00:00Z"))
);

Result result = knapsack.calculate(
    List.of(project),
    TotalCapacity.of(dev1)
);
```

### Przykład 3: Elementy bez wymagań

Elementy z zerowymi wymaganiami są automatycznie włączane:

```java
Item freeItem1 = new Item("Item1", 200, TotalWeight.zero());
Item freeItem2 = new Item("Item2", 100, TotalWeight.zero());
Item expensiveItem = new Item("Item3", 500, 
    TotalWeight.of(new DemandedCapability("RARE_SKILL")));

Result result = knapsack.calculate(
    List.of(freeItem1, freeItem2, expensiveItem),
    TotalCapacity.zero() // Brak zasobów
);

// Wynik: freeItem1 + freeItem2 = 300 (automatycznie włączone)
// expensiveItem nie może być włączony (brak zasobów)
```

## Algorytm optymalizacyjny

### Dynamic Programming Approach

Implementacja używa programowania dynamicznego do rozwiązania problemu:

```java
public Result calculate(List<Item> items, TotalCapacity totalCapacity) {
    // 1. Automatycznie włącz elementy z zerowymi wymaganiami
    List<Item> automaticallyIncluded = items.stream()
        .filter(Item::isWeightZero)
        .toList();
    
    // 2. Dla pozostałych elementów użyj algorytmu optymalizacyjnego
    // 3. Zwróć najlepsze rozwiązanie
}
```

### Kluczowe założenia

1. **Greedy approach** - wybór najcenniejszych elementów
2. **Wielowymiarowość** - obsługa wielu typów zasobów jednocześnie
3. **Dopasowanie** - zasób musi spełniać wymagania zadania
4. **Maksymalizacja wartości** - wybór kombinacji o najwyższej wartości

## Integracja z innymi archetypami

### Z Availability

GAP może wykorzystywać Availability do sprawdzania dostępności zasobów:

```java
// Sprawdź dostępność zasobu przed przydziałem
if (availabilityFacade.isAvailable(resourceId, timeSlot)) {
    // Dodaj do dostępnych zasobów w GAP
    capacities.add(new AvailableTimedCapability(resourceId, capability, timeSlot));
}
```

### Z Party

Zasoby mogą być powiązane z Party:

```java
// Pracownik (Party) jako zasób
CapacityDimension employee = new EmployeeCapability(
    partyId, 
    "JAVA", 
    timeSlot
);
```

### Z Ordering

Zamówienia mogą być przetwarzane przez GAP:

```java
// Zamówienia jako zadania do przydziału
List<Item> orders = orders.stream()
    .map(order -> new Item(
        order.id().toString(),
        order.totalValue(),
        order.requiredCapabilities()
    ))
    .toList();
```

## Zaawansowane scenariusze

### Priorytetyzacja

Można użyć komparatora do zmiany strategii wyboru:

```java
// Sortuj według wartości na jednostkę wymagań
Comparator<Item> byEfficiency = Comparator
    .comparing(item -> item.value() / item.totalWeight().complexity())
    .reversed();

Result result = knapsack.calculate(items, capacity, byEfficiency);
```

### Wielowymiarowe dopasowanie

Zasoby mogą mieć wiele wymiarów:

```java
// Pracownik z wieloma umiejętnościami
CapacityDimension fullStackDev = new MultiCapability(
    "dev1",
    Set.of("JAVA", "JAVASCRIPT", "DEVOPS")
);

// Projekt wymagający wielu umiejętności
TotalWeight projectRequirements = TotalWeight.of(
    new DemandedCapability("JAVA"),
    new DemandedCapability("JAVASCRIPT")
);
```

## Zalety archetypu

1. **Optymalizacja** - automatyczne znajdowanie najlepszego rozwiązania
2. **Wielowymiarowość** - obsługa złożonych ograniczeń
3. **Elastyczność** - łatwe dodawanie nowych wymiarów
4. **Wartość biznesowa** - maksymalizacja zysku/wartości
5. **Automatyzacja** - eliminuje ręczne przydziały

## Ograniczenia

1. **Złożoność obliczeniowa** - dla dużych problemów może być wolne
2. **Heurystyka** - nie zawsze gwarantuje optymalne rozwiązanie
3. **Statyczność** - nie uwzględnia zmian w czasie rzeczywistym
4. **Uproszczenia** - może nie uwzględniać wszystkich aspektów biznesowych

## Kiedy używać GAP?

✅ **Użyj gdy:**
- Masz ograniczone zasoby do przydziału
- Chcesz zmaksymalizować wartość biznesową
- Masz wiele wymiarów ograniczeń
- Potrzebujesz automatycznego optymalnego przydziału

❌ **Rozważ alternatywy gdy:**
- Problem jest bardzo duży (tysiące elementów)
- Potrzebujesz rozwiązania w czasie rzeczywistym
- Ograniczenia są bardzo złożone i nieliniowe
- Potrzebujesz gwarancji optymalności

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/general-assignment/`

Kluczowe klasy:
- `MultidimensionalKnapsack` - główny algorytm
- `Item` - zadanie do przydziału
- `TotalWeight` - wymagania zadania
- `TotalCapacity` - dostępne zasoby
- `CapacityDimension` - wymiar zasobu
- `WeightDimension` - wymiar wymagań
- `Result` - wynik optymalizacji

## Podsumowanie

Generalized Assignment Problem to potężny archetyp optymalizacyjny, który pozwala na automatyczne przydzielanie ograniczonych zasobów do zadań w sposób maksymalizujący wartość biznesową. Idealny dla systemów planowania, harmonogramowania i optymalizacji zasobów.

---

**Źródła:**
- Kod źródłowy: `archetypes/general-assignment/`
- Testy: `archetypes/general-assignment/src/test/java/`
- [Wikipedia - Generalized Assignment Problem](https://en.wikipedia.org/wiki/Generalized_assignment_problem)
- Agenda szkolenia: `agenda.md` - Moduł 4: Archetypy grafowe (Lekcja 6)

