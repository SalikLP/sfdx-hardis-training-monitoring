<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardFormula Class

A Formula measure&#x27;s formula, built once with `FormulaEval` and evaluated per category (and per panel). 
 
The formula is Salesforce formula syntax over slots A–F ( `BoardFormulaContext` ): A is the Widget&#x27;s first Measure, 
B the second, and so on; slot names are case-insensitive. `build` validates the formula (syntax, unknown slot or 
function, non-number result) and fails with an Admin-readable `CONFIG_ERROR` . `evaluate` never fails: a blank input 
gives a blank result ( `treatNumericNullAsZero` stays false) and a division by zero gives blank, never zero.

## Class Diagram

```mermaid
graph LR
  BoardFormula["BoardFormula"]:::mainApexClass
  click BoardFormula "../BoardFormula/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardFormulaContext["BoardFormulaContext"]:::apexClass
  click BoardFormulaContext "../BoardFormulaContext/"
  BoardFormulaCurrency["BoardFormulaCurrency"]:::apexClass
  click BoardFormulaCurrency "../BoardFormulaCurrency/"
  BoardChartPanelTotals["BoardChartPanelTotals"]:::apexClass
  click BoardChartPanelTotals "../BoardChartPanelTotals/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCrossObjectMeasures["BoardCrossObjectMeasures"]:::apexClass
  click BoardCrossObjectMeasures "../BoardCrossObjectMeasures/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardFormulaCurrencyTest["BoardFormulaCurrencyTest"]:::apexTestClass
  click BoardFormulaCurrencyTest "../BoardFormulaCurrencyTest/"
  BoardFormulaMeasureQueryTest["BoardFormulaMeasureQueryTest"]:::apexTestClass
  click BoardFormulaMeasureQueryTest "../BoardFormulaMeasureQueryTest/"
  BoardFormulaMeasures["BoardFormulaMeasures"]:::apexClass
  click BoardFormulaMeasures "../BoardFormulaMeasures/"
  BoardFormulaMeasuresTest["BoardFormulaMeasuresTest"]:::apexTestClass
  click BoardFormulaMeasuresTest "../BoardFormulaMeasuresTest/"
  BoardFormulaTest["BoardFormulaTest"]:::apexTestClass
  click BoardFormulaTest "../BoardFormulaTest/"
  BoardMeasureCurrencyTest["BoardMeasureCurrencyTest"]:::apexTestClass
  click BoardMeasureCurrencyTest "../BoardMeasureCurrencyTest/"
  BoardMetricQuery["BoardMetricQuery"]:::apexClass
  click BoardMetricQuery "../BoardMetricQuery/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"

  BoardFormula --> BoardErrors
  BoardFormula --> BoardFormulaContext
  BoardFormula --> BoardFormulaCurrency

  BoardChartPanelTotals --> BoardFormula
  BoardChartQuery --> BoardFormula
  BoardCrossObjectMeasures --> BoardFormula
  BoardCurrencyConverter --> BoardFormula
  BoardFormulaContext --> BoardFormula
  BoardFormulaCurrency --> BoardFormula
  BoardFormulaCurrencyTest --> BoardFormula
  BoardFormulaMeasureQueryTest --> BoardFormula
  BoardFormulaMeasures --> BoardFormula
  BoardFormulaMeasuresTest --> BoardFormula
  BoardFormulaTest --> BoardFormula
  BoardMeasureCurrencyTest --> BoardFormula
  BoardMetricQuery --> BoardFormula
  BoardQueryService --> BoardFormula

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4,5,6,7,8,9,10,11,12,13,14,15,16 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * A Formula measure's formula, built once with `FormulaEval` and evaluated per category (and per panel).
 *
 * The formula is Salesforce formula syntax over slots A–F (`BoardFormulaContext`): A is the Widget's first Measure,
 * B the second, and so on; slot names are case-insensitive. `build` validates the formula (syntax, unknown slot or
 * function, non-number result) and fails with an Admin-readable `CONFIG_ERROR`. `evaluate` never fails: a blank input
 * gives a blank result (`treatNumericNullAsZero` stays false) and a division by zero gives blank, never zero.
 */
public with sharing class BoardFormula {
    /** Slot names in Measure order. */
    public static final List<String> SLOTS = new List<String>{ 'A', 'B', 'C', 'D', 'E', 'F' };

    /** The Formula measure's currency flag (`isCurrency`): its result is an amount (`BoardFormulaCurrency`). */
    public Boolean isCurrency = false;

    private FormulaEval.FormulaInstance instance;
    private Set<Integer> inputs = new Set<Integer>();

    private BoardFormula(FormulaEval.FormulaInstance instance) {
        this.instance = instance;
        for (String field : instance.getReferencedFields()) {
            Integer position = SLOTS.indexOf(field == null ? '' : field.trim().toUpperCase());
            if (position >= 0) {
                inputs.add(position);
            }
        }
    }

    /** Validates and builds formula `text`; a bad formula fails with the `FormulaEval` message as a `CONFIG_ERROR`. */
    public static BoardFormula build(String text) {
        if (String.isBlank(text)) {
            throw configError('Enter a formula, e.g. A / B or 15000.');
        }
        FormulaEval.FormulaInstance instance;
        try {
            instance = Formula.builder()
                .withType(BoardFormulaContext.class)
                .withReturnType(FormulaEval.FormulaReturnType.DECIMAL)
                .withFormula(text)
                .treatNumericNullAsZero(false)
                .build();
        } catch (Exception invalid) {
            // FormulaValidationException: "Syntax error. Extra ')'", "Field Z does not exist. Check spelling."...
            throw configError(invalid.getMessage());
        }
        return new BoardFormula(instance);
    }

    /** Indexes (0 = A) of the slots the formula references. */
    public Set<Integer> inputIndexes() {
        return inputs.clone();
    }

    /** The result for one category: `values[i]` fills slot i (missing slots are blank); blank on any error. */
    public Decimal evaluate(List<Decimal> values) {
        BoardFormulaContext context = new BoardFormulaContext();
        context.A = slot(values, 0);
        context.B = slot(values, 1);
        context.C = slot(values, 2);
        context.D = slot(values, 3);
        context.E = slot(values, 4);
        context.F = slot(values, 5);
        Object result;
        try {
            result = instance.evaluate(context);
        } catch (Exception evaluationError) {
            // FormulaEvaluationException: "Division by zero" / "Division undefined" → blank, never an error.
            return null;
        }
        if (result == null) {
            return null;
        }
        return result instanceof Decimal ? (Decimal) result : Decimal.valueOf(String.valueOf(result));
    }

    private static Decimal slot(List<Decimal> values, Integer index) {
        return values == null || index >= values.size() ? null : values[index];
    }

    private static BoardErrors.BoardException configError(String message) {
        return BoardErrors.error(BoardErrors.CONFIG_ERROR, message, null, 'measures');
    }
}
```

## Fields
### `SLOTS`

Slot names in Measure order.

#### Signature
```apex
public static final SLOTS
```

#### Type
List<String>

---

### `isCurrency`

The Formula measure&#x27;s currency flag ( `isCurrency` ): its result is an amount ( `BoardFormulaCurrency` ).

#### Signature
```apex
public isCurrency
```

#### Type
Boolean

---

### `instance`

#### Signature
```apex
private instance
```

#### Type
FormulaEval.FormulaInstance

---

### `inputs`

#### Signature
```apex
private inputs
```

#### Type
Set<Integer>

## Constructors
### `BoardFormula(instance)`

#### Signature
```apex
private BoardFormula(FormulaEval.FormulaInstance instance)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| instance | FormulaEval.FormulaInstance |  |

## Methods
### `build(text)`

Validates and builds formula `text` ; a bad formula fails with the `FormulaEval` message as a `CONFIG_ERROR` .

#### Signature
```apex
public static BoardFormula build(String text)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| text | String |  |

#### Return Type
**[BoardFormula](BoardFormula.md)**

---

### `inputIndexes()`

Indexes (0 &#x3D; A) of the slots the formula references.

#### Signature
```apex
public Set<Integer> inputIndexes()
```

#### Return Type
**Set<Integer>**

---

### `evaluate(values)`

The result for one category: `values[i]` fills slot i (missing slots are blank); blank on any error.

#### Signature
```apex
public Decimal evaluate(List<Decimal> values)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| values | List<Decimal> |  |

#### Return Type
**Decimal**

---

### `slot(values, index)`

#### Signature
```apex
private static Decimal slot(List<Decimal> values, Integer index)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| values | List<Decimal> |  |
| index | Integer |  |

#### Return Type
**Decimal**

---

### `configError(message)`

#### Signature
```apex
private static BoardErrors.BoardException configError(String message)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| message | String |  |

#### Return Type
**BoardErrors.BoardException**