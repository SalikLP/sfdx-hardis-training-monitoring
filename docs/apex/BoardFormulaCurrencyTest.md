<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardFormulaCurrencyTest Class

`ISTEST`

Currency of Formula measures (currency/07) with injected rates, so it runs in any org: XXA is corporate (rate 1), 
XXB has rate 0.9 (1,000 XXA &#x3D; 900 XXB). A currency-flagged Formula measure reads its constants in the Config 
currency and returns an amount in the Display currency; an unflagged one reads its inputs as shown and never 
converts.

## Class Diagram

```mermaid
graph TD
  BoardFormulaCurrencyTest["BoardFormulaCurrencyTest"]:::mainApexClass
  click BoardFormulaCurrencyTest "../BoardFormulaCurrencyTest/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"
  BoardFormulaCurrency["BoardFormulaCurrency"]:::apexClass
  click BoardFormulaCurrency "../BoardFormulaCurrency/"

  BoardFormulaCurrencyTest --> BoardCurrencyConverter
  BoardFormulaCurrencyTest --> BoardFormula
  BoardFormulaCurrencyTest --> BoardFormulaCurrency


  BoardCurrencyConverter --> BoardFormula
  BoardFormula --> BoardFormulaCurrency
  BoardFormulaCurrency --> BoardCurrencyConverter
  BoardFormulaCurrency --> BoardFormula

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4,5,6 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Currency of Formula measures (currency/07) with injected rates, so it runs in any org: XXA is corporate (rate 1),
 * XXB has rate 0.9 (1,000 XXA = 900 XXB). A currency-flagged Formula measure reads its constants in the Config
 * currency and returns an amount in the Display currency; an unflagged one reads its inputs as shown and never
 * converts.
 */
@IsTest
private class BoardFormulaCurrencyTest {
    private static final Decimal TOLERANCE = 0.0001;

    private static BoardCurrencyConverter converter() {
        return BoardCurrencyConverter.fromRates(
            new List<BoardCurrencyConverter.Rate>{
                new BoardCurrencyConverter.Rate('XXA', 1, true),
                new BoardCurrencyConverter.Rate('XXB', 0.9, false)
            }
        );
    }

    private static BoardFormulaCurrency evaluator(String display, String config) {
        return new BoardFormulaCurrency(
            converter(),
            new Map<String, Object>{ 'displayCurrency' => display, 'configCurrency' => config }
        );
    }

    private static BoardFormula formula(String text, Boolean isCurrency) {
        BoardFormula built = BoardFormula.build(text);
        built.isCurrency = isCurrency;
        return built;
    }

    @IsTest
    static void currencyFormulaReadsItsConstantInTheConfigCurrency() {
        // Display XXB, Config XXA: A = 900 XXB = 1,000 XXA; 1,000 - 15,000 = -14,000 XXA = -12,600 XXB.
        Decimal result = evaluator('XXB', 'XXA')
            .evaluate(formula('A - 15000', true), new List<Decimal>{ 900 }, new List<Boolean>{ true }, 'XXB');
        assertClose(-12600, result, 'Gap to a Config currency target, in the Display currency');
    }

    @IsTest
    static void constantOnlyCurrencyFormulaIsConvertedToTheDisplayCurrency() {
        Decimal result = evaluator('XXB', 'XXA')
            .evaluate(formula('15000', true), new List<Decimal>(), new List<Boolean>(), 'XXB');
        assertClose(13500, result, '15,000 XXA target shown in XXB');
    }

    @IsTest
    static void countInputsAreNeverConverted() {
        // A: 900 XXB amount (1,000 XXA), B: a count of 4. (1,000 / 4 + 100) XXA = 350 XXA = 315 XXB.
        Decimal result = evaluator('XXB', 'XXA')
            .evaluate(
                formula('A / B + 100', true),
                new List<Decimal>{ 900, 4 },
                new List<Boolean>{ true, false },
                'XXB'
            );
        assertClose(315, result, 'Count input kept as is');
    }

    @IsTest
    static void corporateInputsComeBackInTheCorporateCurrency() {
        // Chart rows are corporate: A = 1,000 XXA; Config XXB: 900 - 100 = 800 XXB = 888.8889 XXA.
        Decimal result = evaluator('XXB', 'XXB')
            .evaluate(formula('A - 100', true), new List<Decimal>{ 1000 }, new List<Boolean>{ true }, 'XXA');
        assertClose(888.8889, result, 'Flagged result back in the inputs\' currency');
    }

    @IsTest
    static void unflaggedFormulaReadsItsInputsInTheDisplayCurrency() {
        // Corporate A = 1,000 XXA is 900 XXB as shown; A - 100 = 800 (not converted back, no currency).
        Decimal result = evaluator('XXB', 'XXA')
            .evaluate(formula('A - 100', false), new List<Decimal>{ 1000 }, new List<Boolean>{ true }, 'XXA');
        assertClose(800, result, 'Unflagged formula over Display currency inputs');
        Decimal shown = evaluator('XXB', 'XXA')
            .evaluate(formula('A - 100', false), new List<Decimal>{ 900 }, new List<Boolean>{ true }, 'XXB');
        assertClose(800, shown, 'Same result from inputs already in the Display currency');
    }

    @IsTest
    static void singleCurrencyOrgsEvaluateAsEntered() {
        BoardFormulaCurrency single = new BoardFormulaCurrency(
            BoardCurrencyConverter.singleCurrency(),
            new Map<String, Object>()
        );
        Decimal result = single.evaluate(
            formula('A - 15000', true),
            new List<Decimal>{ 900 },
            new List<Boolean>{ true },
            null
        );
        assertClose(-14100, result, 'No conversion in a single-currency org');
    }

    @IsTest
    static void blankInputsGiveABlankResult() {
        Decimal result = evaluator('XXB', 'XXA')
            .evaluate(formula('A - 100', true), new List<Decimal>{ null }, new List<Boolean>{ true }, 'XXB');
        Assert.isNull(result);
    }

    private static void assertClose(Decimal expected, Decimal actual, String message) {
        Assert.isNotNull(actual, message);
        Assert.isTrue(Math.abs(expected - actual) <= TOLERANCE, message + ': expected ' + expected + ', got ' + actual);
    }
}
```

## Fields
### `TOLERANCE`

#### Signature
```apex
private static final TOLERANCE
```

#### Type
Decimal

## Methods
### `converter()`

#### Signature
```apex
private static BoardCurrencyConverter converter()
```

#### Return Type
**[BoardCurrencyConverter](BoardCurrencyConverter.md)**

---

### `evaluator(display, config)`

#### Signature
```apex
private static BoardFormulaCurrency evaluator(String display, String config)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| display | String |  |
| config | String |  |

#### Return Type
**[BoardFormulaCurrency](BoardFormulaCurrency.md)**

---

### `formula(text, isCurrency)`

#### Signature
```apex
private static BoardFormula formula(String text, Boolean isCurrency)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| text | String |  |
| isCurrency | Boolean |  |

#### Return Type
**[BoardFormula](BoardFormula.md)**

---

### `currencyFormulaReadsItsConstantInTheConfigCurrency()`

`ISTEST`

#### Signature
```apex
private static void currencyFormulaReadsItsConstantInTheConfigCurrency()
```

#### Return Type
**void**

---

### `constantOnlyCurrencyFormulaIsConvertedToTheDisplayCurrency()`

`ISTEST`

#### Signature
```apex
private static void constantOnlyCurrencyFormulaIsConvertedToTheDisplayCurrency()
```

#### Return Type
**void**

---

### `countInputsAreNeverConverted()`

`ISTEST`

#### Signature
```apex
private static void countInputsAreNeverConverted()
```

#### Return Type
**void**

---

### `corporateInputsComeBackInTheCorporateCurrency()`

`ISTEST`

#### Signature
```apex
private static void corporateInputsComeBackInTheCorporateCurrency()
```

#### Return Type
**void**

---

### `unflaggedFormulaReadsItsInputsInTheDisplayCurrency()`

`ISTEST`

#### Signature
```apex
private static void unflaggedFormulaReadsItsInputsInTheDisplayCurrency()
```

#### Return Type
**void**

---

### `singleCurrencyOrgsEvaluateAsEntered()`

`ISTEST`

#### Signature
```apex
private static void singleCurrencyOrgsEvaluateAsEntered()
```

#### Return Type
**void**

---

### `blankInputsGiveABlankResult()`

`ISTEST`

#### Signature
```apex
private static void blankInputsGiveABlankResult()
```

#### Return Type
**void**

---

### `assertClose(expected, actual, message)`

#### Signature
```apex
private static void assertClose(Decimal expected, Decimal actual, String message)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| expected | Decimal |  |
| actual | Decimal |  |
| message | String |  |

#### Return Type
**void**