# Rule Engine - Silnik reguł

## Wprowadzenie

Archetyp **Rule Engine** (silnik reguł) to model zarządzania regułami biznesowymi w sposób deklaratywny i dynamiczny. Pozwala na definiowanie, przechowywanie i wykonywanie reguł biznesowych bez konieczności modyfikacji kodu.

Źródło: Agenda szkolenia - Moduł 9: Reguły, kod źródłowy w `archetypes/accounting/postingrules/`

## Problem biznesowy

### Poziom 1: Podstawowa potrzeba

W systemach biznesowych reguły zmieniają się często:
- **Reguły cenowe** - rabaty, promocje, ceny dynamiczne
- **Reguły walidacji** - warunki akceptacji, wymagania
- **Reguły przetwarzania** - automatyczne akcje, workflow
- **Reguły autoryzacji** - uprawnienia, dostęp

**Problem:** Kod z kaskadą if-ów jest trudny w utrzymaniu i zmienia się często.

### Poziom 2: Dynamiczne reguły

Reguły muszą być:
- **Konfigurowalne** - zmieniane bez modyfikacji kodu
- **Złożone** - mogą zależeć od wielu warunków
- **Priorytetyzowane** - niektóre reguły są ważniejsze
- **Warunkowe** - reguły mogą zależeć od innych reguł

### Poziom 3: Wykonywanie reguł

System musi:
- **Znaleźć odpowiednie reguły** - dopasować reguły do kontekstu
- **Wykonać reguły** - zastosować reguły w odpowiedniej kolejności
- **Obsłużyć konflikty** - gdy reguły się wykluczają
- **Śledzić wykonanie** - logować, które reguły zostały zastosowane

## Rozwiązanie: Rule Engine Archetype

### Podstawowa struktura

Rule Engine składa się z:
- **Rule** - pojedyncza reguła biznesowa
- **RuleRepository** - przechowywanie reguł
- **RuleEngine** - silnik wykonujący reguły
- **RuleContext** - kontekst wykonania reguły
- **RuleResult** - wynik wykonania reguły

### Kluczowe pojęcia

#### Rule (Reguła)

Reprezentuje pojedynczą regułę biznesową:

```java
public interface Rule {
    RuleId id();
    String name();
    boolean isEligible(RuleContext context);
    RuleResult execute(RuleContext context);
    int priority(); // Wyższy priorytet = wykonuje się wcześniej
}
```

#### RuleContext (Kontekst)

Kontekst wykonania reguły zawiera dane wejściowe:

```java
public record RuleContext(
    Map<String, Object> data,      // Dane wejściowe
    Instant timestamp,              // Czas wykonania
    PartyId partyId,                // Powiązany podmiot (opcjonalnie)
    ProductId productId             // Powiązany produkt (opcjonalnie)
) {}
```

#### RuleResult (Wynik)

Wynik wykonania reguły:

```java
public record RuleResult(
    boolean applied,                 // Czy reguła została zastosowana
    Map<String, Object> output,     // Dane wyjściowe
    String reason                   // Powód zastosowania/odrzucenia
) {}
```

## Przykłady użycia

### Przykład 1: Reguły cenowe (Pricing Rules)

```java
// Reguła: Rabat 10% dla klientów VIP
Rule vipDiscountRule = new Rule() {
    @Override
    public boolean isEligible(RuleContext context) {
        PartyId partyId = context.partyId();
        Party party = partyRepository.findBy(partyId);
        return party.hasRole(Role.VIP);
    }
    
    @Override
    public RuleResult execute(RuleContext context) {
        Money originalPrice = (Money) context.data().get("price");
        Money discount = originalPrice.multiply(0.1);
        Money finalPrice = originalPrice.subtract(discount);
        
        return new RuleResult(
            true,
            Map.of("price", finalPrice, "discount", discount),
            "VIP discount applied"
        );
    }
    
    @Override
    public int priority() {
        return 100; // Wysoki priorytet
    }
};

// Wykonanie reguł
RuleEngine engine = new RuleEngine(ruleRepository);
RuleContext context = new RuleContext(
    Map.of("price", Money.of(100, Currency.PLN)),
    Instant.now(),
    customerId,
    productId
);

List<RuleResult> results = engine.execute(context);
```

### Przykład 2: Posting Rules (Accounting)

W archetypie Accounting, Posting Rules to specjalny przypadek Rule Engine:

```java
public interface PostingRule {
    PostingRuleId id();
    String name();
    boolean isEligible(PostingContext context);
    List<Transaction> execute(PostingContext context);
    int priority();
}
```

**Przykład:** Automatyczne księgowanie odsetek:

```java
PostingRule interestRule = PostingRuleBuilder
    .createRule("Interest Calculation")
    .whenTriggerAccountIs(AccountId.of("LOAN-ACCOUNT"))
    .whenTriggerEntryTypeIs(EntryType.DEBIT)
    .transferTo("interest", AccountId.of("INTEREST-INCOME"))
    .calculateUsing(PostingCalculator.percentage(5.0))
    .priority(50)
    .build();
```

### Przykład 3: Reguły walidacji

```java
// Reguła: Walidacja wieku dla produktu
Rule ageValidationRule = new Rule() {
    @Override
    public boolean isEligible(RuleContext context) {
        ProductId productId = context.productId();
        Product product = productRepository.findBy(productId);
        return product.requiresAgeValidation();
    }
    
    @Override
    public RuleResult execute(RuleContext context) {
        Integer age = (Integer) context.data().get("age");
        Integer minAge = (Integer) context.data().get("minAge");
        
        if (age < minAge) {
            return new RuleResult(
                false,
                Map.of(),
                "Age validation failed: " + age + " < " + minAge
            );
        }
        
        return new RuleResult(
            true,
            Map.of("validated", true),
            "Age validation passed"
        );
    }
};
```

### Przykład 4: Reguły autoryzacji

```java
// Reguła: Sprawdzenie uprawnień
Rule authorizationRule = new Rule() {
    @Override
    public boolean isEligible(RuleContext context) {
        return context.data().containsKey("action");
    }
    
    @Override
    public RuleResult execute(RuleContext context) {
        String action = (String) context.data().get("action");
        PartyId partyId = context.partyId();
        
        if (authorizationService.hasPermission(partyId, action)) {
            return new RuleResult(
                true,
                Map.of("authorized", true),
                "Authorization granted"
            );
        }
        
        return new RuleResult(
            false,
            Map.of("authorized", false),
            "Authorization denied"
        );
    }
};
```

## Architektura rozwiązania

### Rule Engine

```java
public class RuleEngine {
    private final RuleRepository ruleRepository;
    
    public List<RuleResult> execute(RuleContext context) {
        // 1. Znajdź wszystkie reguły
        List<Rule> rules = ruleRepository.findAll();
        
        // 2. Filtruj reguły według eligibility
        List<Rule> eligibleRules = rules.stream()
            .filter(rule -> rule.isEligible(context))
            .collect(Collectors.toList());
        
        // 3. Sortuj według priorytetu (wyższy = wcześniej)
        eligibleRules.sort(Comparator.comparing(Rule::priority).reversed());
        
        // 4. Wykonaj reguły
        List<RuleResult> results = new ArrayList<>();
        for (Rule rule : eligibleRules) {
            RuleResult result = rule.execute(context);
            results.add(result);
            
            // Można przerwać po pierwszej zastosowanej regule
            if (result.applied() && rule.stopOnApply()) {
                break;
            }
        }
        
        return results;
    }
}
```

### Rule Repository

```java
public interface RuleRepository {
    void save(Rule rule);
    Optional<Rule> findById(RuleId id);
    List<Rule> findAll();
    List<Rule> findByCategory(String category);
    void delete(RuleId id);
}
```

### Configurable Rule

Reguły mogą być konfigurowane:

```java
public class ConfigurableRule implements Rule {
    private final RuleId id;
    private final String name;
    private final EligibilityCondition eligibilityCondition;
    private final RuleAction action;
    private final int priority;
    
    @Override
    public boolean isEligible(RuleContext context) {
        return eligibilityCondition.test(context);
    }
    
    @Override
    public RuleResult execute(RuleContext context) {
        return action.execute(context);
    }
}
```

## Integracja z innymi archetypami

### Z Pricing

Rule Engine jest używany do kalkulacji cen:

```java
// Reguły cenowe
RuleEngine pricingEngine = new RuleEngine(pricingRulesRepository);

RuleContext pricingContext = new RuleContext(
    Map.of(
        "basePrice", basePrice,
        "quantity", quantity,
        "customerSegment", customerSegment
    ),
    Instant.now(),
    customerId,
    productId
);

List<RuleResult> pricingResults = pricingEngine.execute(pricingContext);
Money finalPrice = calculateFinalPrice(pricingResults);
```

### Z Accounting

Posting Rules to specjalny przypadek Rule Engine:

```java
// Automatyczne księgowanie transakcji
PostingRulesFacade postingRules = ...;

// Gdy transakcja zostanie wykonana
Transaction transaction = accountingFacade.executeTransaction(command);

// Zastosuj reguły księgowania
postingRules.applyRules(transaction);
```

### Z Configurator

Reguły mogą być używane w konfiguracji:

```java
// Reguła: Jeśli wybierzesz opcję A, automatycznie dodaj opcję B
Rule autoIncludeRule = new Rule() {
    @Override
    public boolean isEligible(RuleContext context) {
        Set<Option> pickedOptions = (Set<Option>) context.data().get("pickedOptions");
        return pickedOptions.contains(optionA);
    }
    
    @Override
    public RuleResult execute(RuleContext context) {
        // Automatycznie dodaj opcję B
        return new RuleResult(
            true,
            Map.of("autoInclude", optionB),
            "Option B automatically included"
        );
    }
};
```

### Z Party

Reguły mogą zależeć od właściwości Party:

```java
// Reguła zależna od roli Party
RuleContext context = new RuleContext(
    Map.of("action", "VIEW_REPORTS"),
    Instant.now(),
    partyId,  // Party ID
    null
);

// Reguła sprawdza role Party
if (party.hasRole(Role.MANAGER)) {
    // Zastosuj regułę
}
```

## Zaawansowane scenariusze

### Łańcuch reguł

Reguły mogą być łączone w łańcuchy:

```java
// Reguła A → Reguła B → Reguła C
RuleChain chain = new RuleChain(
    List.of(ruleA, ruleB, ruleC)
);

RuleResult result = chain.execute(context);
```

### Warunkowe reguły

Reguły mogą być warunkowe:

```java
// Jeśli reguła A się zastosuje, wykonaj regułę B
Rule conditionalRule = new ConditionalRule(
    ruleA,
    ruleB
);
```

### Priorytetyzacja

Reguły mają priorytety:

```java
// Reguła z wyższym priorytetem wykonuje się wcześniej
Rule highPriorityRule = new Rule() {
    @Override
    public int priority() {
        return 1000; // Wysoki priorytet
    }
};

Rule lowPriorityRule = new Rule() {
    @Override
    public int priority() {
        return 10; // Niski priorytet
    }
};
```

### Konflikty reguł

Obsługa konfliktów między regułami:

```java
// Jeśli dwie reguły się wykluczają, wybierz tę z wyższym priorytetem
RuleResult resolveConflict(List<RuleResult> results) {
    return results.stream()
        .max(Comparator.comparing(r -> r.rule().priority()))
        .orElseThrow();
}
```

## Zalety archetypu

1. **Deklaratywność** - reguły są wyrażone w sposób deklaratywny
2. **Dynamiczność** - reguły mogą być zmieniane bez modyfikacji kodu
3. **Separacja** - reguły biznesowe oddzielone od logiki aplikacji
4. **Testowalność** - łatwe testowanie pojedynczych reguł
5. **Rozszerzalność** - łatwe dodawanie nowych reguł

## Ograniczenia

1. **Wydajność** - dla bardzo wielu reguł może być wolny
2. **Złożoność** - złożone reguły mogą być trudne do zrozumienia
3. **Debugowanie** - trudniejsze debugowanie niż kod imperatywny
4. **Nadmierne użycie** - nie wszystkie problemy wymagają Rule Engine

## Kiedy używać Rule Engine?

✅ **Użyj gdy:**
- Reguły biznesowe zmieniają się często
- Reguły są złożone i zależne od wielu warunków
- Reguły muszą być konfigurowane przez użytkowników biznesowych
- Masz wiele podobnych reguł, które można uogólnić

❌ **Rozważ alternatywy gdy:**
- Reguły są proste i rzadko się zmieniają
- Reguły są bardzo specyficzne i nie powtarzalne
- Potrzebujesz bardzo wysokiej wydajności
- Reguły są ściśle powiązane z logiką domenową

## Implementacja w kodzie

Przykłady użycia dostępne w: `archetypes/accounting/postingrules/`

Kluczowe klasy:
- `PostingRule` - interfejs reguły księgowania
- `ConfigurablePostingRule` - konfigurowalna reguła
- `PostingRuleBuilder` - builder do tworzenia reguł
- `PostingRulesFacade` - fasada do zarządzania regułami
- `PostingRuleExecutor` - wykonawca reguł

## Podsumowanie

Rule Engine to potężny archetyp zarządzania regułami biznesowymi w sposób deklaratywny i dynamiczny. Pozwala na oddzielenie reguł biznesowych od logiki aplikacji i umożliwia ich dynamiczną konfigurację. Doskonale integruje się z Pricing, Accounting, Configurator i innymi archetypami.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 9: Reguły
- Kod źródłowy: `archetypes/accounting/postingrules/`
- [Software Archetypes](https://www.softwarearchetypes.com/)
- [Wikipedia - Business Rules Engine](https://en.wikipedia.org/wiki/Business_rules_engine)

