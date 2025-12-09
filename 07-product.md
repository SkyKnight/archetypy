# Product - Produkt i katalog

## Wprowadzenie

Archetyp **Product** reprezentuje model produktów i katalogów - strukturę tego, co firma dostarcza klientowi. To fundamentalny archetyp, który pojawia się w większości systemów biznesowych, nawet jeśli nie pracujesz w sklepie internetowym.

Źródło: Agenda szkolenia - Moduł 2: Produkt i katalog, kod źródłowy w `archetypes/product/`

## Problem biznesowy

### Poziom 1: Rozpoznawanie produktu w systemie

Wiele systemów gubi pojęcie produktu. Systemy często:
- Mają produkty rozproszone po różnych modułach
- Nie mają spójnego modelu produktu
- Mieszają definicję produktu z jego instancją
- Traktują produkt jako "rzecz oczywistą", która nie wymaga modelowania

### Poziom 2: Sześć typowych poziomów chaosu produktowego

1. **Brak modelu produktu** - produkt jest "gdzieś w kodzie"
2. **Duplikacja definicji** - ten sam produkt zdefiniowany w wielu miejscach
3. **Niespójności między zespołami** - różne zespoły mają różne definicje
4. **Pomieszanie definicji i instancji** - brak rozróżnienia między typem a egzemplarzem
5. **Brak identyfikacji** - nie wiadomo, jak identyfikować produkty
6. **Chaos w wariantach** - warianty produktów są modelowane jako osobne produkty

### Poziom 3: Złożoność produktów

Produkty mogą być:
- **Proste** - pojedynczy przedmiot
- **Złożone** - zestawy, pakiety, konfiguracje
- **Usługowe** - niematerialne, czasowe
- **Z wariantami** - różne kolory, rozmiary, opcje

## Rozwiązanie: Product Archetype

### Kluczowe rozróżnienie: ProductType vs ProductInstance

#### ProductType (Typ produktu)

Reprezentuje **definicję** produktu - co to jest:

```java
class ProductType {
    private final ProductIdentifier id;        // ISBN, GTIN, UUID, etc.
    private final ProductName name;            // "iPhone 15 Pro 256GB"
    private final ProductDescription description;
    private final Unit preferredUnit;          // sztuka, kg, litr, etc.
    private final ProductTrackingStrategy trackingStrategy; // Jak śledzić instancje
    private final ProductFeatureTypes featureTypes; // Cechy produktu
}
```

**Przykłady ProductType:**
- "iPhone 15 Pro 256GB"
- "Clean Code book"
- "Organic Milk 1L"
- "Consulting service"

#### ProductInstance (Instancja produktu)

Reprezentuje **konkretny egzemplarz** produktu:

```java
class ProductInstance {
    private final ProductInstanceId id;
    private final ProductType productType;     // Do jakiego typu należy
    private final SerialNumber serialNumber;   // Opcjonalnie - numer seryjny
    private final BatchId batchId;             // Opcjonalnie - partia
    private final Quantity quantity;           // Ilość (np. 8.5 godzin)
    private final ProductFeatureInstances features; // Wartości cech
}
```

**Przykłady ProductInstance:**
- Konkretny telefon iPhone z numerem seryjnym ABC123
- Konkretna książka "Clean Code"
- Konkretna butelka mleka z partii LOT-2024-001
- 8.5 godzin konsultacji dostarczonych

### Strategie śledzenia (ProductTrackingStrategy)

#### UNIQUE - Jedyny w swoim rodzaju

Produkt jest unikalny, niepowtarzalny:
- Przykład: Gitara Hetfielda, obraz da Vinci

```java
ProductType uniqueArt = ProductType.createUnique(
    ProductIdentifier.of("ART-001"),
    ProductName.of("Mona Lisa"),
    ProductDescription.of("Famous painting by Leonardo da Vinci")
);
```

#### INDIVIDUALLY_TRACKED - Śledzony indywidualnie

Każda instancja ma unikalną identyfikację:
- Przykłady: iPhone, umowa kredytowa, paczka do śledzenia

```java
ProductType phone = ProductType.createIndividuallyTracked(
    ProductIdentifier.gtin("1234567890123"),
    ProductName.of("iPhone 15 Pro 256GB"),
    Unit.PIECE
);

ProductInstance phoneInstance = ProductInstance.create(
    ProductInstanceId.newOne(),
    phone,
    SerialNumber.imei("123456789012345"),
    null, // Brak partii
    Quantity.of(1, Unit.PIECE)
);
```

#### BATCH_TRACKED - Śledzony partiami

Produkty są śledzone przez partię produkcyjną:
- Przykłady: butelki mleka, farmaceutyki, produkty spożywcze

```java
ProductType milk = ProductType.createBatchTracked(
    ProductIdentifier.gtin("9876543210987"),
    ProductName.of("Organic Milk 1L"),
    Unit.PIECE
);

ProductInstance milkBottle = ProductInstance.create(
    ProductInstanceId.newOne(),
    milk,
    null, // Brak numeru seryjnego
    BatchId.of("LOT-2024-001"),
    Quantity.of(1, Unit.PIECE)
);
```

#### INDIVIDUALLY_AND_BATCH_TRACKED - Oba sposoby

Produkty mają zarówno numer seryjny, jak i partię:
- Przykłady: telewizory, smartfony (numer seryjny + partia dla reklamacji)

#### IDENTICAL - Identyczne

Produkty są wymienne, mogą lub nie mogą tworzyć instancji:
- Przykłady: śruby (masowo), worki ryżu (instancja na worek), mąka (masowo)

### Cechy produktu (ProductFeatureTypes)

Produkty mogą mieć cechy zdefiniowane w typie:

```java
ProductFeatureTypes features = ProductFeatureTypes.of(
    ProductFeatureType.mandatory("color", FeatureValueType.STRING),
    ProductFeatureType.optional("size", FeatureValueType.STRING),
    ProductFeatureType.mandatory("yearOfProduction", FeatureValueType.INTEGER)
);

ProductType car = ProductType.create(
    ProductIdentifier.uuid(),
    ProductName.of("Car Model X"),
    features
);
```

Instancje mają konkretne wartości cech:

```java
ProductFeatureInstances instanceFeatures = ProductFeatureInstances.of(
    ProductFeatureInstance.of("color", "red"),
    ProductFeatureInstance.of("size", "L"),
    ProductFeatureInstance.of("yearOfProduction", 2023)
);

ProductInstance carInstance = ProductInstance.create(
    ProductInstanceId.newOne(),
    car,
    SerialNumber.vin("1HGBH41JXMN109186"),
    null,
    Quantity.of(1, Unit.PIECE),
    instanceFeatures
);
```

## Przykłady użycia

### Przykład 1: Produkt materialny z numerem seryjnym

```java
// Definicja typu produktu
ProductType phoneType = ProductType.createIndividuallyTracked(
    ProductIdentifier.gtin("1234567890123"),
    ProductName.of("iPhone 15 Pro 256GB"),
    ProductDescription.of("Latest iPhone model"),
    Unit.PIECE,
    ProductFeatureTypes.empty()
);

// Konkretna instancja
ProductInstance phone = ProductInstance.create(
    ProductInstanceId.newOne(),
    phoneType,
    SerialNumber.imei("123456789012345"),
    null,
    Quantity.of(1, Unit.PIECE),
    ProductFeatureInstances.empty()
);
```

### Przykład 2: Produkt śledzony partiami

```java
// Definicja typu produktu
ProductType milkType = ProductType.createBatchTracked(
    ProductIdentifier.gtin("9876543210987"),
    ProductName.of("Organic Milk 1L"),
    ProductDescription.of("Fresh organic milk"),
    Unit.PIECE,
    ProductFeatureTypes.empty()
);

// Instancje z tej samej partii
ProductInstance bottle1 = ProductInstance.create(
    ProductInstanceId.newOne(),
    milkType,
    null,
    BatchId.of("LOT-2024-001"),
    Quantity.of(1, Unit.PIECE),
    ProductFeatureInstances.empty()
);

ProductInstance bottle2 = ProductInstance.create(
    ProductInstanceId.newOne(),
    milkType,
    null,
    BatchId.of("LOT-2024-001"), // Ta sama partia
    Quantity.of(1, Unit.PIECE),
    ProductFeatureInstances.empty()
);
```

### Przykład 3: Produkt usługowy

```java
// Definicja usługi
ProductType consultingType = ProductType.createIndividuallyTracked(
    ProductIdentifier.uuid(),
    ProductName.of("Consulting Service"),
    ProductDescription.of("Professional consulting"),
    Unit.HOUR,
    ProductFeatureTypes.empty()
);

// Konkretna instancja usługi (8.5 godzin)
ProductInstance consulting = ProductInstance.create(
    ProductInstanceId.newOne(),
    consultingType,
    SerialNumber.textual("CONS-2024-001"),
    null,
    Quantity.of(8.5, Unit.HOUR), // Ilość w godzinach
    ProductFeatureInstances.empty()
);
```

## Katalog produktów (ProductCatalog)

Katalog łączy definicje produktów z ofertą:

```java
class CatalogEntry {
    private final CatalogEntryId id;
    private final ProductType productType;
    private final Set<String> categories;
    private final Validity validity; // Okres ważności oferty
    private final Map<String, String> metadata;
}
```

## Integracja z innymi archetypami

### Z Pricing

Produkty są wyceniane:

```java
Money price = pricingFacade.calculatePrice(
    productType.id(),
    productInstance.features(),
    context
);
```

### Z Configurator

Produkty mogą mieć konfigurację:

```java
ProductConfiguration config = configuratorFacade.getConfiguration(
    productType.id()
);
```

### Z Availability

Produkty mogą być dostępne:

```java
boolean available = availabilityFacade.isAvailable(
    ResourceId.of(productInstance.id().toString()),
    timeSlot
);
```

### Z Ordering

Zamówienia zawierają produkty:

```java
OrderItem item = OrderItem.create(
    OrderItemId.generate(),
    productType.id(),
    productInstance.id(),
    quantity,
    price
);
```

## Zalety archetypu

1. **Rozdzielenie definicji i instancji** - jasne rozróżnienie między typem a egzemplarzem
2. **Elastyczność śledzenia** - różne strategie dla różnych typów produktów
3. **Spójność** - jeden model dla wszystkich produktów
4. **Rozszerzalność** - łatwe dodawanie cech i wariantów
5. **Integracja** - łatwa integracja z innymi archetypami

## Ograniczenia

1. **Złożoność** - może być zbyt skomplikowany dla prostych przypadków
2. **Wydajność** - dla bardzo dużych katalogów może być wolny
3. **Nauka** - wymaga zrozumienia rozróżnienia typ/instancja

## Kiedy używać Product?

✅ **Użyj gdy:**
- System zarządza produktami/usługami
- Potrzebujesz śledzenia instancji produktów
- Produkty mają warianty i cechy
- Integrujesz się z Pricing, Ordering, Inventory

❌ **Rozważ uproszczenie gdy:**
- Produkty są bardzo proste i statyczne
- Nie potrzebujesz śledzenia instancji
- System jest bardzo mały

## Implementacja w kodzie

Pełna implementacja dostępna w: `archetypes/product/`

Kluczowe klasy:
- `ProductType` - typ produktu
- `ProductInstance` - instancja produktu
- `ProductTrackingStrategy` - strategia śledzenia
- `ProductFeatureTypes` - cechy produktu
- `ProductFeatureInstances` - wartości cech
- `ProductCatalog` - katalog produktów
- `CatalogEntry` - wpis w katalogu

## Podsumowanie

Product to fundamentalny archetyp reprezentujący to, co firma dostarcza klientowi. Kluczowe jest rozróżnienie między ProductType (definicją) a ProductInstance (konkretnym egzemplarzem). Archetyp obsługuje różne strategie śledzenia i integruje się z innymi archetypami.

---

**Źródła:**
- Agenda szkolenia: `agenda.md` - Moduł 2: Produkt i katalog
- Kod źródłowy: `archetypes/product/`
- [Software Archetypes](https://www.softwarearchetypes.com/)

