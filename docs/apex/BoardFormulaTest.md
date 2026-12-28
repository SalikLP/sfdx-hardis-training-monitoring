<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardFormulaTest Class

`ISTEST`

Engine-unit seam of the Formula measure evaluator ( `BoardFormula` ): Measures in slots A–F, null propagation, 
division by zero and Admin-readable build errors. No data, no SOQL.

## Class Diagram

```mermaid
graph TD
  BoardFormulaTest["BoardFormulaTest"]:::mainApexClass
  click BoardFormulaTest "../BoardFormulaTest/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"

  BoardFormulaTest --> BoardErrors
  BoardFormulaTest --> BoardFormula


  BoardFormula --> BoardErrors

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1 stroke:#4C9F70,stroke-width:4px;
linkStyle 2 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Engine-unit seam of the Formula measure evaluator (`BoardFormula`): Measures in slots A–F, null propagation,
 * division by zero and Admin-readable build errors. No data, no SOQL.
 */
@IsTest
private class BoardFormulaTest {
    @IsTest
    static void evaluatesSlotsInMeasureOrder() {
        BoardFormula winRate = BoardFormula.build('A / B');

        Assert.areEqual(0.25, winRate.evaluate(new List<Decimal>{ 1, 4 }));
        Assert.areEqual(
            40,
            BoardFormula.build('IF(B < C, (C - A) * 4, C)').evaluate(new List<Decimal>{ 10, 5, 20 }),
            'Gap formula over three Measures'
        );
        Assert.areEqual(
            -6,
            BoardFormula.build('F - E').evaluate(new List<Decimal>{ null, null, null, null, 7, 1 }),
            'Slot F is the sixth Measure'
        );
    }

    @IsTest
    static void slotReferencesAreCaseInsensitive() {
        BoardFormula formula = BoardFormula.build('a / B');

        Assert.areEqual(2, formula.evaluate(new List<Decimal>{ 8, 4 }));
        Assert.areEqual(new Set<Integer>{ 0, 1 }, formula.inputIndexes());
    }

    @IsTest
    static void constantFormulaHasNoInputs() {
        BoardFormula target = BoardFormula.build('15000');

        Assert.areEqual(15000, target.evaluate(new List<Decimal>()));
        Assert.isTrue(target.inputIndexes().isEmpty());
    }

    @IsTest
    static void blankInputGivesBlankResultNotZero() {
        Assert.isNull(BoardFormula.build('A + B').evaluate(new List<Decimal>{ 10, null }));
        Assert.isNull(BoardFormula.build('A / B').evaluate(new List<Decimal>{ 10, null }));
        Assert.isNull(BoardFormula.build('A / B').evaluate(new List<Decimal>{ 10 }), 'A missing slot is blank');
    }

    @IsTest
    static void divisionByZeroGivesBlankResultNotAnError() {
        Assert.isNull(BoardFormula.build('A / B').evaluate(new List<Decimal>{ 10, 0 }));
        Assert.isNull(BoardFormula.build('A / B').evaluate(new List<Decimal>{ 0, 0 }));
    }

    @IsTest
    static void buildErrorsAreAdminReadable() {
        assertBuildError('A / ', 'Syntax');
        assertBuildError('A / Z', 'Z');
        assertBuildError('FOO(A)', 'FOO');
        assertBuildError('"text"', 'Decimal');
        assertBuildError('   ', 'Enter a formula');
        assertBuildError(null, 'Enter a formula');
    }

    private static void assertBuildError(String formula, String expectedFragment) {
        try {
            BoardFormula.build(formula);
        } catch (BoardErrors.BoardException error) {
            Assert.areEqual(BoardErrors.CONFIG_ERROR, error.category);
            Assert.isTrue(
                error.getMessage().containsIgnoreCase(expectedFragment),
                'Formula "' + formula + '": ' + error.getMessage()
            );
            return;
        }
        Assert.fail('Expected a build error for "' + formula + '"');
    }
}
```

## Methods
### `evaluatesSlotsInMeasureOrder()`

`ISTEST`

#### Signature
```apex
private static void evaluatesSlotsInMeasureOrder()
```

#### Return Type
**void**

---

### `slotReferencesAreCaseInsensitive()`

`ISTEST`

#### Signature
```apex
private static void slotReferencesAreCaseInsensitive()
```

#### Return Type
**void**

---

### `constantFormulaHasNoInputs()`

`ISTEST`

#### Signature
```apex
private static void constantFormulaHasNoInputs()
```

#### Return Type
**void**

---

### `blankInputGivesBlankResultNotZero()`

`ISTEST`

#### Signature
```apex
private static void blankInputGivesBlankResultNotZero()
```

#### Return Type
**void**

---

### `divisionByZeroGivesBlankResultNotAnError()`

`ISTEST`

#### Signature
```apex
private static void divisionByZeroGivesBlankResultNotAnError()
```

#### Return Type
**void**

---

### `buildErrorsAreAdminReadable()`

`ISTEST`

#### Signature
```apex
private static void buildErrorsAreAdminReadable()
```

#### Return Type
**void**

---

### `assertBuildError(formula, expectedFragment)`

#### Signature
```apex
private static void assertBuildError(String formula, String expectedFragment)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| formula | String |  |
| expectedFragment | String |  |

#### Return Type
**void**