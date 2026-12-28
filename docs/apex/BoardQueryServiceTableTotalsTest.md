<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardQueryServiceTableTotalsTest Class

`ISTEST`

Entry-point seam for the Table Total row: `queryTable` with `showTotalRow` and per-column Stacked summaries, 
over the whole scope or only the rows shown under a Row limit.

## Class Diagram

```mermaid
graph TD
  BoardQueryServiceTableTotalsTest["BoardQueryServiceTableTotalsTest"]:::mainApexClass
  click BoardQueryServiceTableTotalsTest "../BoardQueryServiceTableTotalsTest/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardTableEngine["BoardTableEngine"]:::apexClass
  click BoardTableEngine "../BoardTableEngine/"
  BoardTableQuery["BoardTableQuery"]:::apexClass
  click BoardTableQuery "../BoardTableQuery/"

  BoardQueryServiceTableTotalsTest --> BoardQueryService
  BoardQueryServiceTableTotalsTest --> BoardTableEngine
  BoardQueryServiceTableTotalsTest --> BoardTableQuery


  BoardQueryService --> BoardTableEngine
  BoardQueryService --> BoardTableQuery
  BoardTableEngine --> BoardQueryService
  BoardTableQuery --> BoardQueryService
  BoardTableQuery --> BoardTableEngine

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4,5,6,7 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Entry-point seam for the Table Total row: `queryTable` with `showTotalRow` and per-column Stacked summaries,
 * over the whole scope or only the rows shown under a Row limit.
 */
@IsTest
private class BoardQueryServiceTableTotalsTest {
    /** Opportunities with Amount 100, 200, ... 1,200 plus one with no Amount. */
    private static final Integer AMOUNT_COUNT = 12;

    @TestSetup
    static void setup() {
        List<Opportunity> opportunities = new List<Opportunity>();
        for (Integer i = 1; i <= AMOUNT_COUNT; i++) {
            opportunities.add(opportunity('Board Total ' + String.valueOf(i).leftPad(2, '0'), i * 100));
        }
        opportunities.add(opportunity('Board Total blank', null));
        insert opportunities;
    }

    private static Opportunity opportunity(String name, Decimal amount) {
        return new Opportunity(Name = name, StageName = 'Prospecting', CloseDate = Date.today(), Amount = amount);
    }

    @IsTest
    static void totalRowSummarizesAllMatchingRecordsNotJustTheFirstPage() {
        Map<String, Object> request = totalsRequest(new List<Object>{ 'SUM', 'AVG', 'MIN', 'MAX' });
        request.put('pageSize', 10);

        BoardQueryService.TableResult result = BoardQueryService.queryTable(JSON.serialize(request));

        Assert.areEqual(10, result.rows.size(), 'First page only');
        Assert.areEqual(1, result.totals.size(), 'Columns without summaries get no total');
        BoardTableEngine.ColumnTotal amount = result.totals[0];
        Assert.areEqual('amount', amount.columnId);
        assertSummaries(
            amount,
            new List<String>{ 'SUM', 'AVG', 'MIN', 'MAX' },
            new List<Decimal>{ 7800, 650, 100, 1200 }
        );
        Assert.isFalse(result.totalRowUnavailable);
    }

    @IsTest
    static void totalRowHonoursFilters() {
        Map<String, Object> request = totalsRequest(new List<Object>{ 'SUM' });
        request.put(
            'baseFilters',
            new List<Object>{
                new Map<String, Object>{ 'id' => 'big', 'fieldPath' => 'Amount', 'operator' => 'GTE', 'value' => 1000 }
            }
        );

        BoardQueryService.TableResult result = BoardQueryService.queryTable(JSON.serialize(request));

        assertSummaries(result.totals[0], new List<String>{ 'SUM' }, new List<Decimal>{ 3300 });
    }

    @IsTest
    static void totalRowUnderARowLimitSummarizesOnlyTheShownRows() {
        Map<String, Object> request = totalsRequest(new List<Object>{ 'MAX', 'SUM', 'AVG', 'MIN' });
        request.put('sortBy', 'Amount');
        request.put('sortDirection', 'DESC');
        request.put('rowLimit', 3);

        BoardQueryService.TableResult result = BoardQueryService.queryTable(JSON.serialize(request));

        Assert.areEqual(3, result.rows.size());
        Assert.areEqual(AMOUNT_COUNT + 1, result.totalCount, 'Badge still counts every match');
        assertSummaries(
            result.totals[0],
            new List<String>{ 'MAX', 'SUM', 'AVG', 'MIN' },
            new List<Decimal>{ 1200, 3300, 1100, 1000 }
        );
    }

    @IsTest
    static void totalRowOffReturnsNoTotals() {
        Map<String, Object> request = totalsRequest(new List<Object>{ 'SUM' });
        request.remove('showTotalRow');

        Assert.isNull(BoardQueryService.queryTable(JSON.serialize(request)).totals);
    }

    @IsTest
    static void summariesOnANonNumericOrUnknownColumnFailClosed() {
        Map<String, Object> request = totalsRequest(new List<Object>{ 'SUM' });
        ((Map<String, Object>) ((List<Object>) request.get('columns'))[0]).put('summaries', new List<Object>{ 'SUM' });
        Assert.areEqual('columns', expectConfigError(request).get('fieldPath'));

        Map<String, Object> countRequest = totalsRequest(new List<Object>{ 'COUNT' });
        Assert.areEqual('columns', expectConfigError(countRequest).get('fieldPath'));
    }

    @IsTest
    static void totalRowBeyondTheRowBudgetIsUnavailableInsteadOfFailing() {
        BoardTableQuery.TOTALS_MAX_ROWS = 5;

        BoardQueryService.TableResult result = BoardQueryService.queryTable(
            JSON.serialize(totalsRequest(new List<Object>{ 'SUM' }))
        );

        Assert.isNull(result.totals);
        Assert.isTrue(result.totalRowUnavailable, 'The Widget says why the Total row is blank');
        Assert.isFalse(result.rows.isEmpty(), 'Rows still load');
    }

    private static Map<String, Object> totalsRequest(List<Object> amountSummaries) {
        return new Map<String, Object>{
            'objectApiName' => 'Opportunity',
            'columns' => new List<Object>{
                new Map<String, Object>{ 'id' => 'name', 'fieldPath' => 'Name' },
                new Map<String, Object>{ 'id' => 'amount', 'fieldPath' => 'Amount', 'summaries' => amountSummaries }
            },
            'showTotalRow' => true,
            'filters' => new List<Object>(),
            'baseFilters' => new List<Object>(),
            'refreshToken' => 0
        };
    }

    private static void assertSummaries(
        BoardTableEngine.ColumnTotal total,
        List<String> expectedFunctions,
        List<Decimal> expectedValues
    ) {
        Assert.areEqual(expectedFunctions.size(), total.summaries.size(), 'Stacked summaries');
        for (Integer i = 0; i < expectedFunctions.size(); i++) {
            BoardTableEngine.SummaryValue summary = total.summaries[i];
            Assert.areEqual(expectedFunctions[i], summary.summaryFunction, 'Configured order');
            Assert.isTrue(
                summary.value != null && summary.value == expectedValues[i],
                summary.summaryFunction + ': expected ' + expectedValues[i] + ', got ' + summary.value
            );
        }
    }

    private static Map<String, Object> expectConfigError(Map<String, Object> request) {
        try {
            BoardQueryService.queryTable(JSON.serialize(request));
        } catch (AuraHandledException error) {
            Map<String, Object> payload = (Map<String, Object>) JSON.deserializeUntyped(error.getMessage());
            Assert.areEqual('CONFIG_ERROR', payload.get('category'), String.valueOf(payload));
            return payload;
        }
        Assert.fail('Expected CONFIG_ERROR for ' + JSON.serialize(request));
        return null;
    }
}
```

## Fields
### `AMOUNT_COUNT`

Opportunities with Amount 100, 200, ... 1,200 plus one with no Amount.

#### Signature
```apex
private static final AMOUNT_COUNT
```

#### Type
Integer

## Methods
### `setup()`

`TESTSETUP`

#### Signature
```apex
private static void setup()
```

#### Return Type
**void**

---

### `opportunity(name, amount)`

#### Signature
```apex
private static Opportunity opportunity(String name, Decimal amount)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| name | String |  |
| amount | Decimal |  |

#### Return Type
**[Opportunity](../objects/Opportunity.md)**

---

### `totalRowSummarizesAllMatchingRecordsNotJustTheFirstPage()`

`ISTEST`

#### Signature
```apex
private static void totalRowSummarizesAllMatchingRecordsNotJustTheFirstPage()
```

#### Return Type
**void**

---

### `totalRowHonoursFilters()`

`ISTEST`

#### Signature
```apex
private static void totalRowHonoursFilters()
```

#### Return Type
**void**

---

### `totalRowUnderARowLimitSummarizesOnlyTheShownRows()`

`ISTEST`

#### Signature
```apex
private static void totalRowUnderARowLimitSummarizesOnlyTheShownRows()
```

#### Return Type
**void**

---

### `totalRowOffReturnsNoTotals()`

`ISTEST`

#### Signature
```apex
private static void totalRowOffReturnsNoTotals()
```

#### Return Type
**void**

---

### `summariesOnANonNumericOrUnknownColumnFailClosed()`

`ISTEST`

#### Signature
```apex
private static void summariesOnANonNumericOrUnknownColumnFailClosed()
```

#### Return Type
**void**

---

### `totalRowBeyondTheRowBudgetIsUnavailableInsteadOfFailing()`

`ISTEST`

#### Signature
```apex
private static void totalRowBeyondTheRowBudgetIsUnavailableInsteadOfFailing()
```

#### Return Type
**void**

---

### `totalsRequest(amountSummaries)`

#### Signature
```apex
private static Map<String,Object> totalsRequest(List<Object> amountSummaries)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| amountSummaries | List<Object> |  |

#### Return Type
**Map<String,Object>**

---

### `assertSummaries(total, expectedFunctions, expectedValues)`

#### Signature
```apex
private static void assertSummaries(BoardTableEngine.ColumnTotal total, List<String> expectedFunctions, List<Decimal> expectedValues)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| total | BoardTableEngine.ColumnTotal |  |
| expectedFunctions | List<String> |  |
| expectedValues | List<Decimal> |  |

#### Return Type
**void**

---

### `expectConfigError(request)`

#### Signature
```apex
private static Map<String,Object> expectConfigError(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**Map<String,Object>**