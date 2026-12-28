<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardConditionTest Class

`ISTEST`

Engine-unit seam for the condition model: every case compiles a `BoardCondition` tree to `SOQL` and evaluates it in 
memory against the same rows, and both must return exactly the expected records (SOQL semantics: case-insensitive 
text, null handling, AND/OR, IN/NOT IN, ranges, absolute and relative dates).

## Class Diagram

```mermaid
graph TD
  BoardConditionTest["BoardConditionTest"]:::mainApexClass
  click BoardConditionTest "../BoardConditionTest/"
  BoardCondition["BoardCondition"]:::apexClass
  click BoardCondition "../BoardCondition/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"

  BoardConditionTest --> BoardCondition
  BoardConditionTest --> BoardErrors


  BoardCondition --> BoardErrors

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
 * Engine-unit seam for the condition model: every case compiles a `BoardCondition` tree to `SOQL` and evaluates it in
 * memory against the same rows, and both must return exactly the expected records (SOQL semantics: case-insensitive
 * text, null handling, AND/OR, IN/NOT IN, ranges, absolute and relative dates).
 */
@IsTest
private class BoardConditionTest {
    private static final String FIELDS = 'Id, Name, Amount, LeadSource, NextStep, CloseDate, CreatedDate';

    @TestSetup
    static void insertOpportunities() {
        Date today = Date.today();
        insert new List<Opportunity>{
            new Opportunity(
                Name = 'Acme Deal',
                StageName = 'Prospecting',
                Amount = 100,
                LeadSource = 'Web',
                NextStep = 'Call back',
                CloseDate = today
            ),
            new Opportunity(
                Name = 'Beta Deal',
                StageName = 'Prospecting',
                Amount = 250,
                CloseDate = today.addDays(-10)
            ),
            new Opportunity(
                Name = 'gamma deal',
                StageName = 'Prospecting',
                LeadSource = 'Phone Inquiry',
                NextStep = 'call later',
                CloseDate = today.addDays(-100)
            ),
            new Opportunity(
                Name = 'Delta Big',
                StageName = 'Prospecting',
                Amount = 1000,
                LeadSource = 'Web',
                CloseDate = today.addDays(40)
            )
        };
    }

    /** One table row: a condition and the Opportunity names it must keep. */
    private class ConditionCase {
        String name;
        BoardCondition.Node condition;
        Set<String> expected;

        ConditionCase(String name, BoardCondition.Node condition, List<String> expected) {
            this.name = name;
            this.condition = condition;
            this.expected = new Set<String>(expected);
        }
    }

    /** Collects binds the way a query scope does, so the compiled clause runs through `queryWithBinds`. */
    private class MapBinder implements BoardCondition.Binder {
        Map<String, Object> binds = new Map<String, Object>();
        Set<String> likePatterns = new Set<String>();

        public String bind(Object value, Boolean isLikePattern) {
            String name = 'b' + binds.size();
            binds.put(name, value);
            if (isLikePattern) {
                likePatterns.add(name);
            }
            return ':' + name;
        }
    }

    private static BoardCondition.Node leaf(String path, String operator, Object value) {
        return BoardCondition.field('f', path, operator, new List<Object>{ value });
    }

    private static BoardCondition.Node leafList(String path, String operator, List<Object> values) {
        return BoardCondition.field('f', path, operator, values);
    }

    private static List<ConditionCase> cases() {
        Date today = Date.today();
        Datetime startOfToday = Datetime.newInstance(today, Time.newInstance(0, 0, 0, 0));
        return new List<ConditionCase>{
            // Case-insensitive text
            new ConditionCase('text EQ ignores case', leaf('Name', 'EQ', 'acme deal'), new List<String>{ 'Acme Deal' }),
            new ConditionCase(
                'text IN ignores case',
                leafList('Name', 'IN', new List<String>{ 'BETA DEAL', 'Gamma Deal' }),
                new List<String>{ 'Beta Deal', 'gamma deal' }
            ),
            new ConditionCase(
                'LIKE prefix ignores case',
                leaf('Name', 'LIKE', 'ACME%'),
                new List<String>{ 'Acme Deal' }
            ),
            new ConditionCase(
                'LIKE suffix ignores case',
                leaf('Name', 'LIKE', '%DEAL'),
                new List<String>{ 'Acme Deal', 'Beta Deal', 'gamma deal' }
            ),
            new ConditionCase(
                'LIKE single-character wildcard',
                leaf('Name', 'LIKE', '_eta%'),
                new List<String>{ 'Beta Deal' }
            ),
            new ConditionCase(
                'LIKE never matches null',
                leaf('NextStep', 'LIKE', 'call%'),
                new List<String>{ 'Acme Deal', 'gamma deal' }
            ),
            // Nulls
            new ConditionCase(
                'EQ null keeps empty values',
                leaf('NextStep', 'EQ', null),
                new List<String>{ 'Beta Deal', 'Delta Big' }
            ),
            new ConditionCase(
                'NEQ null keeps filled values',
                leaf('Amount', 'NEQ', null),
                new List<String>{ 'Acme Deal', 'Beta Deal', 'Delta Big' }
            ),
            new ConditionCase(
                'NEQ value keeps nulls and ignores case',
                leaf('NextStep', 'NEQ', 'CALL BACK'),
                new List<String>{ 'Beta Deal', 'gamma deal', 'Delta Big' }
            ),
            new ConditionCase(
                'GT never matches null',
                leaf('Amount', 'GT', 100),
                new List<String>{ 'Beta Deal', 'Delta Big' }
            ),
            new ConditionCase(
                'LTE never matches null',
                leaf('Amount', 'LTE', 250),
                new List<String>{ 'Acme Deal', 'Beta Deal' }
            ),
            // IN / NOT IN
            new ConditionCase(
                'picklist IN ignores case',
                leafList('LeadSource', 'IN', new List<String>{ 'web' }),
                new List<String>{ 'Acme Deal', 'Delta Big' }
            ),
            new ConditionCase(
                'NOT IN keeps nulls',
                leafList('LeadSource', 'NOT_IN', new List<String>{ 'WEB' }),
                new List<String>{ 'Beta Deal', 'gamma deal' }
            ),
            new ConditionCase(
                'number IN',
                leafList('Amount', 'IN', new List<Decimal>{ 100, 1000 }),
                new List<String>{ 'Acme Deal', 'Delta Big' }
            ),
            // AND / OR
            new ConditionCase(
                'range as AND',
                BoardCondition.allOf(
                    new List<BoardCondition.Node>{ leaf('Amount', 'GTE', 100), leaf('Amount', 'LTE', 250) }
                ),
                new List<String>{ 'Acme Deal', 'Beta Deal' }
            ),
            new ConditionCase(
                'OR across fields',
                BoardCondition.anyOf(
                    new List<BoardCondition.Node>{ leaf('Name', 'EQ', 'ACME DEAL'), leaf('Amount', 'GT', 500) }
                ),
                new List<String>{ 'Acme Deal', 'Delta Big' }
            ),
            new ConditionCase(
                'AND of OR',
                BoardCondition.allOf(
                    new List<BoardCondition.Node>{
                        leaf('LeadSource', 'EQ', 'web'),
                        BoardCondition.anyOf(
                            new List<BoardCondition.Node>{ leaf('Amount', 'LT', 200), leaf('NextStep', 'EQ', null) }
                        )
                    }
                ),
                new List<String>{ 'Acme Deal', 'Delta Big' }
            ),
            // Absolute dates
            new ConditionCase(
                'date range',
                BoardCondition.allOf(
                    new List<BoardCondition.Node>{
                        leaf('CloseDate', 'GTE', today.addDays(-10)),
                        leaf('CloseDate', 'LTE', today)
                    }
                ),
                new List<String>{ 'Acme Deal', 'Beta Deal' }
            ),
            new ConditionCase(
                'date EQ',
                leaf('CloseDate', 'EQ', today.addDays(-100)),
                new List<String>{ 'gamma deal' }
            ),
            new ConditionCase(
                'datetime GTE start of today',
                leaf('CreatedDate', 'GTE', startOfToday),
                new List<String>{ 'Acme Deal', 'Beta Deal', 'gamma deal', 'Delta Big' }
            ),
            // Relative dates
            new ConditionCase(
                'relative TODAY on a date',
                leaf('CloseDate', 'RELATIVE_DATE', 'TODAY'),
                new List<String>{ 'Acme Deal' }
            ),
            new ConditionCase(
                'relative LAST_N_DAYS',
                leaf('CloseDate', 'RELATIVE_DATE', 'LAST_N_DAYS:30'),
                new List<String>{ 'Acme Deal', 'Beta Deal' }
            ),
            new ConditionCase(
                'relative NEXT_N_DAYS',
                leaf('CloseDate', 'RELATIVE_DATE', 'NEXT_N_DAYS:60'),
                new List<String>{ 'Delta Big' }
            ),
            new ConditionCase(
                'relative N_DAYS_AGO',
                leaf('CloseDate', 'RELATIVE_DATE', 'N_DAYS_AGO:10'),
                new List<String>{ 'Beta Deal' }
            ),
            new ConditionCase(
                'relative TODAY on a datetime',
                leaf('CreatedDate', 'RELATIVE_DATE', 'TODAY'),
                new List<String>{ 'Acme Deal', 'Beta Deal', 'gamma deal', 'Delta Big' }
            ),
            new ConditionCase(
                'relative YESTERDAY on a datetime',
                leaf('CreatedDate', 'RELATIVE_DATE', 'YESTERDAY'),
                new List<String>()
            )
        };
    }

    @IsTest
    static void compiledSoqlAndInMemoryEvaluationAgree() {
        List<Opportunity> rows = Database.query('SELECT ' + FIELDS + ' FROM Opportunity');
        Test.startTest();
        for (ConditionCase conditionCase : cases()) {
            MapBinder binder = new MapBinder();
            String whereClause = conditionCase.condition.toSoql(binder);
            Set<String> fromSoql = new Set<String>();
            for (
                Opportunity row : (List<Opportunity>) Database.queryWithBinds(
                    'SELECT ' + FIELDS + ' FROM Opportunity WHERE ' + whereClause,
                    binder.binds,
                    AccessLevel.SYSTEM_MODE
                )
            ) {
                fromSoql.add(row.Name);
            }
            Set<String> inMemory = new Set<String>();
            for (Opportunity row : rows) {
                if (conditionCase.condition.evaluate(row.getPopulatedFieldsAsMap())) {
                    inMemory.add(row.Name);
                }
            }
            Assert.areEqual(conditionCase.expected, fromSoql, conditionCase.name + ' (SOQL: ' + whereClause + ')');
            Assert.areEqual(conditionCase.expected, inMemory, conditionCase.name + ' (in memory)');
        }
        Test.stopTest();
    }

    @IsTest
    static void escapedLikePatternsAreBoundAsLikePatterns() {
        BoardCondition.Predicate condition = (BoardCondition.Predicate) leaf('Name', 'LIKE', '50\\%%');
        condition.escapedPattern = true;
        MapBinder binder = new MapBinder();

        String whereClause = condition.toSoql(binder);

        Assert.areEqual('Name LIKE :b0', whereClause);
        Assert.isTrue(binder.likePatterns.contains('b0'));
        Assert.isTrue(condition.evaluate(new Map<String, Object>{ 'Name' => '50% off' }));
        Assert.isFalse(condition.evaluate(new Map<String, Object>{ 'Name' => '500 off' }));
    }

    @IsTest
    static void multiselectIncludesEveryValueOfAToken() {
        BoardCondition.Node includes = leafList('Tags__c', 'INCLUDES', new List<String>{ 'red;BLUE', 'green' });
        BoardCondition.Node excludes = leafList('Tags__c', 'EXCLUDES', new List<String>{ 'green' });
        MapBinder binder = new MapBinder();

        Assert.areEqual('Tags__c INCLUDES (:b0, :b1)', includes.toSoql(binder));
        Assert.isTrue(includes.evaluate(new Map<String, Object>{ 'Tags__c' => 'Blue;Red;Yellow' }));
        Assert.isFalse(includes.evaluate(new Map<String, Object>{ 'Tags__c' => 'red' }));
        Assert.isFalse(includes.evaluate(new Map<String, Object>{ 'Tags__c' => null }));
        Assert.isTrue(excludes.evaluate(new Map<String, Object>{ 'Tags__c' => 'red' }));
        Assert.isTrue(excludes.evaluate(new Map<String, Object>{ 'Tags__c' => null }));
    }

    @IsTest
    static void relativeDateRangesFollowCalendarAndFiscalPeriods() {
        Date today = Date.newInstance(2026, 11, 12);

        assertRange('LAST_N_DAYS:3', today, Date.newInstance(2026, 11, 9), today);
        assertRange('NEXT_90_DAYS', today, Date.newInstance(2026, 11, 13), Date.newInstance(2027, 2, 10));
        assertRange('THIS_MONTH', today, Date.newInstance(2026, 11, 1), Date.newInstance(2026, 11, 30));
        assertRange('LAST_QUARTER', today, Date.newInstance(2026, 7, 1), Date.newInstance(2026, 9, 30));
        assertRange('NEXT_YEAR', today, Date.newInstance(2027, 1, 1), Date.newInstance(2027, 12, 31));
        assertRange('LAST_N_MONTHS:2', today, Date.newInstance(2026, 9, 1), Date.newInstance(2026, 10, 31));
        assertRange('NEXT_N_QUARTERS:2', today, Date.newInstance(2027, 1, 1), Date.newInstance(2027, 6, 30));
        assertRange('N_YEARS_AGO:2', today, Date.newInstance(2024, 1, 1), Date.newInstance(2024, 12, 31));
        Date weekStart = today.toStartOfWeek();
        assertRange('LAST_WEEK', today, weekStart.addDays(-7), weekStart.addDays(-1));
    }

    @IsTest
    static void rejectsUnknownRelativeDateLiterals() {
        try {
            leaf('CloseDate', 'RELATIVE_DATE', 'TODAY OR Name != null').toSoql(new MapBinder());
            Assert.fail('Expected an invalid relative date literal to be rejected.');
        } catch (BoardErrors.BoardException expected) {
            Assert.areEqual(BoardErrors.CONFIG_ERROR, expected.category);
            Assert.isTrue(expected.getMessage().contains('relative date'), expected.getMessage());
        }
    }

    private static void assertRange(String literal, Date today, Date expectedStart, Date expectedEnd) {
        List<Date> range = BoardCondition.relativeRange(literal, today);
        Assert.areEqual(expectedStart, range[0], literal + ' start');
        Assert.areEqual(expectedEnd, range[1], literal + ' end');
    }
}
```

## Fields
### `FIELDS`

#### Signature
```apex
private static final FIELDS
```

#### Type
String

## Methods
### `insertOpportunities()`

`TESTSETUP`

#### Signature
```apex
private static void insertOpportunities()
```

#### Return Type
**void**

---

### `leaf(path, operator, value)`

#### Signature
```apex
private static BoardCondition.Node leaf(String path, String operator, Object value)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| path | String |  |
| operator | String |  |
| value | Object |  |

#### Return Type
**BoardCondition.Node**

---

### `leafList(path, operator, values)`

#### Signature
```apex
private static BoardCondition.Node leafList(String path, String operator, List<Object> values)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| path | String |  |
| operator | String |  |
| values | List<Object> |  |

#### Return Type
**BoardCondition.Node**

---

### `cases()`

#### Signature
```apex
private static List<ConditionCase> cases()
```

#### Return Type
**List<ConditionCase>**

---

### `compiledSoqlAndInMemoryEvaluationAgree()`

`ISTEST`

#### Signature
```apex
private static void compiledSoqlAndInMemoryEvaluationAgree()
```

#### Return Type
**void**

---

### `escapedLikePatternsAreBoundAsLikePatterns()`

`ISTEST`

#### Signature
```apex
private static void escapedLikePatternsAreBoundAsLikePatterns()
```

#### Return Type
**void**

---

### `multiselectIncludesEveryValueOfAToken()`

`ISTEST`

#### Signature
```apex
private static void multiselectIncludesEveryValueOfAToken()
```

#### Return Type
**void**

---

### `relativeDateRangesFollowCalendarAndFiscalPeriods()`

`ISTEST`

#### Signature
```apex
private static void relativeDateRangesFollowCalendarAndFiscalPeriods()
```

#### Return Type
**void**

---

### `rejectsUnknownRelativeDateLiterals()`

`ISTEST`

#### Signature
```apex
private static void rejectsUnknownRelativeDateLiterals()
```

#### Return Type
**void**

---

### `assertRange(literal, today, expectedStart, expectedEnd)`

#### Signature
```apex
private static void assertRange(String literal, Date today, Date expectedStart, Date expectedEnd)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| literal | String |  |
| today | Date |  |
| expectedStart | Date |  |
| expectedEnd | Date |  |

#### Return Type
**void**

## Classes
### ConditionCase Class

One table row: a condition and the Opportunity names it must keep.

#### Fields
##### `name`

###### Signature
```apex
private name
```

###### Type
String

---

##### `condition`

###### Signature
```apex
private condition
```

###### Type
BoardCondition.Node

---

##### `expected`

###### Signature
```apex
private expected
```

###### Type
Set<String>

#### Constructors
##### `ConditionCase(name, condition, expected)`

###### Signature
```apex
private ConditionCase(String name, BoardCondition.Node condition, List<String> expected)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| name | String |  |
| condition | BoardCondition.Node |  |
| expected | List<String> |  |

### MapBinder Class

Collects binds the way a query scope does, so the compiled clause runs through `queryWithBinds` .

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

---

##### `likePatterns`

###### Signature
```apex
private likePatterns
```

###### Type
Set<String>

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