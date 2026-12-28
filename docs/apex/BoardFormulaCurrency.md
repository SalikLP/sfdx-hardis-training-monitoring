<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardFormulaCurrency Class

Currency of a Formula measure&#x27;s evaluation (currency.md, measures.md). 
 
- An unflagged Formula measure reads its amount inputs as the viewer sees them, in the Display currency, and its 
result is never converted (no ISO code): a ratio or a percentage stays the same in every Display currency. 
- A Formula measure flagged `isCurrency` returns an amount. Its constants (a target such as `15000` ) are written in 
the Config currency, so it is evaluated in the Config currency: amount inputs are converted to it, the formula 
runs, and the result is converted back to the currency the inputs came in (the Display currency on the Metric 
widget, corporate on the Chart widget, where every amount is converted to the Display currency after shaping). 
- Counts and other non-amount inputs never convert. Single-currency orgs: evaluated as entered.

## Class Diagram

```mermaid
graph TD
  BoardFormulaCurrency["BoardFormulaCurrency"]:::mainApexClass
  click BoardFormulaCurrency "../BoardFormulaCurrency/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"
  BoardFormulaCurrencyTest["BoardFormulaCurrencyTest"]:::apexTestClass
  click BoardFormulaCurrencyTest "../BoardFormulaCurrencyTest/"
  BoardFormulaMeasures["BoardFormulaMeasures"]:::apexClass
  click BoardFormulaMeasures "../BoardFormulaMeasures/"

  BoardFormulaCurrency --> BoardCurrencyConverter
  BoardFormulaCurrency --> BoardFormula

  BoardFormula --> BoardFormulaCurrency
  BoardFormulaCurrencyTest --> BoardFormulaCurrency
  BoardFormulaMeasures --> BoardFormulaCurrency

  BoardCurrencyConverter --> BoardFormula
  BoardCurrencyConverter --> BoardFormulaMeasures
  BoardFormulaCurrencyTest --> BoardCurrencyConverter
  BoardFormulaCurrencyTest --> BoardFormula
  BoardFormulaMeasures --> BoardCurrencyConverter
  BoardFormulaMeasures --> BoardFormula

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1 stroke:#4C9F70,stroke-width:4px;
linkStyle 2,3,4 stroke:#FF8C00,stroke-width:2px;
linkStyle 5,6,7,8,9,10 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Currency of a Formula measure's evaluation (currency.md, measures.md).
 *
 * - An unflagged Formula measure reads its amount inputs as the viewer sees them, in the Display currency, and its
 *   result is never converted (no ISO code): a ratio or a percentage stays the same in every Display currency.
 * - A Formula measure flagged `isCurrency` returns an amount. Its constants (a target such as `15000`) are written in
 *   the Config currency, so it is evaluated in the Config currency: amount inputs are converted to it, the formula
 *   runs, and the result is converted back to the currency the inputs came in (the Display currency on the Metric
 *   widget, corporate on the Chart widget, where every amount is converted to the Display currency after shaping).
 * - Counts and other non-amount inputs never convert. Single-currency orgs: evaluated as entered.
 */
public with sharing class BoardFormulaCurrency {
    private final BoardCurrencyConverter converter;
    /** The request's Display currency; null in single-currency orgs (nothing converts). */
    private final String displayIsoCode;
    private final String configIsoCode;

    public BoardFormulaCurrency(BoardCurrencyConverter converter, Map<String, Object> request) {
        this.converter = converter;
        this.displayIsoCode = converter.isMultiCurrency() ? converter.displayIsoCode(request) : null;
        this.configIsoCode = converter.configIsoCode(request);
    }

    /**
     * `formula` over `values`, where `amounts[i]` marks the inputs that are amounts in `valuesIsoCode`. A flagged
     * formula's result is an amount in `valuesIsoCode`; an unflagged one's is a plain number.
     */
    public Decimal evaluate(BoardFormula formula, List<Decimal> values, List<Boolean> amounts, String valuesIsoCode) {
        if (displayIsoCode == null || valuesIsoCode == null || values == null) {
            return formula.evaluate(values);
        }
        String evaluationIsoCode = formula.isCurrency == true ? configIsoCode : displayIsoCode;
        List<Decimal> inputs = new List<Decimal>();
        for (Integer i = 0; i < values.size(); i++) {
            Boolean amount = amounts != null && i < amounts.size() && amounts[i] == true;
            inputs.add(amount ? converter.convert(values[i], valuesIsoCode, evaluationIsoCode) : values[i]);
        }
        Decimal result = formula.evaluate(inputs);
        return formula.isCurrency == true ? converter.convert(result, configIsoCode, valuesIsoCode) : result;
    }
}
```

## Fields
### `converter`

#### Signature
```apex
private final converter
```

#### Type
[BoardCurrencyConverter](BoardCurrencyConverter.md)

---

### `displayIsoCode`

The request&#x27;s Display currency; null in single-currency orgs (nothing converts).

#### Signature
```apex
private final displayIsoCode
```

#### Type
String

---

### `configIsoCode`

#### Signature
```apex
private final configIsoCode
```

#### Type
String

## Constructors
### `BoardFormulaCurrency(converter, request)`

#### Signature
```apex
public BoardFormulaCurrency(BoardCurrencyConverter converter, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| converter | [BoardCurrencyConverter](BoardCurrencyConverter.md) |  |
| request | Map<String,Object> |  |

## Methods
### `evaluate(formula, values, amounts, valuesIsoCode)`

`formula` over `values` , where `amounts[i]` marks the inputs that are amounts in `valuesIsoCode` . A flagged 
formula&#x27;s result is an amount in `valuesIsoCode` ; an unflagged one&#x27;s is a plain number.

#### Signature
```apex
public Decimal evaluate(BoardFormula formula, List<Decimal> values, List<Boolean> amounts, String valuesIsoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| formula | [BoardFormula](BoardFormula.md) |  |
| values | List<Decimal> |  |
| amounts | List<Boolean> |  |
| valuesIsoCode | String |  |

#### Return Type
**Decimal**