<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardConditionWholeNumberTest Class

`ISTEST`

`BoardCondition.wholeNumberField` : conditions on Integer / Long fields bind whole numbers only (SOQL rejects a 
Decimal bind there), translating a non-whole value into the equivalent whole-number condition. Pure: the compiled 
SOQL with its binds, and the in-memory evaluation over rows with values 11, 12 and null.

## Class Diagram

```mermaid
graph TD
  BoardConditionWholeNumberTest["BoardConditionWholeNumberTest"]:::mainApexClass
  click BoardConditionWholeNumberTest "../BoardConditionWholeNumberTest/"
  BoardCondition["BoardCondition"]:::apexClass
  click BoardCondition "../BoardCondition/"

  BoardConditionWholeNumberTest --> BoardCondition



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * `BoardCondition.wholeNumberField`: conditions on Integer / Long fields bind whole numbers only (SOQL rejects a
 * Decimal bind there), translating a non-whole value into the equivalent whole-number condition. Pure: the compiled
 * SOQL with its binds, and the in-memory evaluation over rows with values 11, 12 and null.
 */
@IsTest
private class BoardConditionWholeNumberTest {
    private static final String PATH = 'ContractTerm';

    @IsTest
    static void wholeValuesBindAsIntegerOrLong() {
        Binder binder = new Binder();
        String soql = BoardCondition.wholeNumberField(
                'f',
                PATH,
                'GTE',
                new List<Object>{ Decimal.valueOf('12.0') },
                false
            )
            .toSoql(binder);
        Assert.areEqual('ContractTerm >= :b0', soql);
        Assert.isTrue(binder.binds.get('b0') instanceof Integer, 'Integer bind: ' + binder.binds.get('b0'));

        binder = new Binder();
        BoardCondition.wholeNumberField('f', PATH, 'EQ', new List<Object>{ Decimal.valueOf(12) }, true).toSoql(binder);
        Assert.isTrue(binder.binds.get('b0') instanceof Long, 'Long bind: ' + binder.binds.get('b0'));
    }

    @IsTest
    static void nonWholeComparisonsBecomeTheEquivalentWholeNumberComparison() {
        assertCondition('GTE', 11.5, 'ContractTerm >= :b0', 12, new List<Boolean>{ false, true, false });
        assertCondition('GT', 11.5, 'ContractTerm >= :b0', 12, new List<Boolean>{ false, true, false });
        assertCondition('LTE', 11.5, 'ContractTerm <= :b0', 11, new List<Boolean>{ true, false, false });
        assertCondition('LT', 11.5, 'ContractTerm <= :b0', 11, new List<Boolean>{ true, false, false });
        assertCondition('LT', -0.5, 'ContractTerm <= :b0', -1, new List<Boolean>{ false, false, false });
    }

    @IsTest
    static void nonWholeEqualityMatchesNothingAndInequalityEverything() {
        BoardCondition.Node equal = node('EQ', new List<Object>{ 11.5 });
        Assert.areEqual('(ContractTerm = null) AND (ContractTerm != null)', stripped(equal));
        Assert.areEqual(new List<Boolean>{ false, false, false }, evaluateAll(equal));

        BoardCondition.Node notEqual = node('NEQ', new List<Object>{ 11.5 });
        Assert.areEqual('(ContractTerm = null) OR (ContractTerm != null)', stripped(notEqual));
        Assert.areEqual(new List<Boolean>{ true, true, true }, evaluateAll(notEqual), 'SOQL != keeps empty rows too');
    }

    @IsTest
    static void inListsDropNonWholeValues() {
        Binder binder = new Binder();
        BoardCondition.Node inList = node('IN', new List<Object>{ 11.5, 12, Decimal.valueOf('11.0') });
        Assert.areEqual('ContractTerm IN :b0', inList.toSoql(binder));
        Assert.areEqual(new List<Integer>{ 12, 11 }, (List<Integer>) binder.binds.get('b0'));
        Assert.areEqual(new List<Boolean>{ true, true, false }, evaluateAll(inList));

        Assert.areEqual(new List<Boolean>{ false, false, false }, evaluateAll(node('IN', new List<Object>{ 11.5 })));
        Assert.areEqual(
            new List<Boolean>{ true, true, true },
            evaluateAll(node('NOT_IN', new List<Object>{ 11.5 })),
            'Nothing left to exclude'
        );
        Assert.areEqual(new List<Boolean>{ true, false, true }, evaluateAll(node('NOT_IN', new List<Object>{ 12 })));
    }

    @IsTest
    static void nullsAndOtherOperatorsAreUnchanged() {
        Assert.areEqual('ContractTerm = null', node('EQ', new List<Object>{ null }).toSoql(new Binder()));
    }

    private static void assertCondition(
        String operator,
        Decimal value,
        String expectedSoql,
        Integer expectedBind,
        List<Boolean> expectedMatches
    ) {
        BoardCondition.Node condition = node(operator, new List<Object>{ value });
        Binder binder = new Binder();
        Assert.areEqual(expectedSoql, condition.toSoql(binder), operator + ' ' + value);
        Assert.areEqual(expectedBind, binder.binds.get('b0'), operator + ' ' + value);
        Assert.areEqual(expectedMatches, evaluateAll(condition), operator + ' ' + value);
    }

    private static BoardCondition.Node node(String operator, List<Object> values) {
        return BoardCondition.wholeNumberField('f', PATH, operator, values, false);
    }

    /** SOQL with bind names left out, so `= null` / `!= null` read as written. */
    private static String stripped(BoardCondition.Node condition) {
        return condition.toSoql(new Binder());
    }

    /** Matches for rows with the field 11, 12 and empty. */
    private static List<Boolean> evaluateAll(BoardCondition.Node condition) {
        List<Boolean> matches = new List<Boolean>();
        for (Object value : new List<Object>{ 11, 12, null }) {
            matches.add(condition.evaluate(new Map<String, Object>{ PATH => value }));
        }
        return matches;
    }

    private class Binder implements BoardCondition.Binder {
        Map<String, Object> binds = new Map<String, Object>();

        public String bind(Object value, Boolean isLikePattern) {
            String name = 'b' + binds.size();
            binds.put(name, value);
            return ':' + name;
        }
    }
}
```

## Fields
### `PATH`

#### Signature
```apex
private static final PATH
```

#### Type
String

## Methods
### `wholeValuesBindAsIntegerOrLong()`

`ISTEST`

#### Signature
```apex
private static void wholeValuesBindAsIntegerOrLong()
```

#### Return Type
**void**

---

### `nonWholeComparisonsBecomeTheEquivalentWholeNumberComparison()`

`ISTEST`

#### Signature
```apex
private static void nonWholeComparisonsBecomeTheEquivalentWholeNumberComparison()
```

#### Return Type
**void**

---

### `nonWholeEqualityMatchesNothingAndInequalityEverything()`

`ISTEST`

#### Signature
```apex
private static void nonWholeEqualityMatchesNothingAndInequalityEverything()
```

#### Return Type
**void**

---

### `inListsDropNonWholeValues()`

`ISTEST`

#### Signature
```apex
private static void inListsDropNonWholeValues()
```

#### Return Type
**void**

---

### `nullsAndOtherOperatorsAreUnchanged()`

`ISTEST`

#### Signature
```apex
private static void nullsAndOtherOperatorsAreUnchanged()
```

#### Return Type
**void**

---

### `assertCondition(operator, value, expectedSoql, expectedBind, expectedMatches)`

#### Signature
```apex
private static void assertCondition(String operator, Decimal value, String expectedSoql, Integer expectedBind, List<Boolean> expectedMatches)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| operator | String |  |
| value | Decimal |  |
| expectedSoql | String |  |
| expectedBind | Integer |  |
| expectedMatches | List<Boolean> |  |

#### Return Type
**void**

---

### `node(operator, values)`

#### Signature
```apex
private static BoardCondition.Node node(String operator, List<Object> values)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| operator | String |  |
| values | List<Object> |  |

#### Return Type
**BoardCondition.Node**

---

### `stripped(condition)`

SOQL with bind names left out, so `= null` / `!= null` read as written.

#### Signature
```apex
private static String stripped(BoardCondition.Node condition)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| condition | BoardCondition.Node |  |

#### Return Type
**String**

---

### `evaluateAll(condition)`

Matches for rows with the field 11, 12 and empty.

#### Signature
```apex
private static List<Boolean> evaluateAll(BoardCondition.Node condition)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| condition | BoardCondition.Node |  |

#### Return Type
**List<Boolean>**

## Classes
### Binder Class

**Implements**

BoardCondition.Binder

#### Fields
##### `binds`

###### Signature
```apex
private binds
```

###### Type
Map<String,Object>

#### Methods
##### `bind(value, isLikePattern)`

###### Signature
```apex
public String bind(Object value, Boolean isLikePattern)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| value | Object |  |
| isLikePattern | Boolean |  |

###### Return Type
**String**