<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardQueryServiceCurrencyTest Class

`ISTEST`

Entry-point tests for mixed-currency totals: every query path returns currency amounts in the corporate currency. 
The single-call SOQL aggregate (corporate in multi-currency orgs) is the source of truth; the `Database.Cursor` 
tier and ungrouped MIN/MAX must match it. 
 
Needs a multi-currency org with at least two active currencies; every test skips gracefully otherwise. 
Data: two Accounts (corporate 1,000 revenue; other-currency 2,000 revenue) and five Opportunities in two stages, 
amounts in both currencies.

## Class Diagram

```mermaid
graph TD
  BoardQueryServiceCurrencyTest["BoardQueryServiceCurrencyTest"]:::mainApexClass
  click BoardQueryServiceCurrencyTest "../BoardQueryServiceCurrencyTest/"
  BoardChartEngine["BoardChartEngine"]:::apexClass
  click BoardChartEngine "../BoardChartEngine/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"

  BoardQueryServiceCurrencyTest --> BoardChartEngine
  BoardQueryServiceCurrencyTest --> BoardChartQuery
  BoardQueryServiceCurrencyTest --> BoardCurrencyConverter
  BoardQueryServiceCurrencyTest --> BoardQueryService


  BoardChartEngine --> BoardQueryService
  BoardChartQuery --> BoardChartEngine
  BoardChartQuery --> BoardCurrencyConverter
  BoardChartQuery --> BoardQueryService
  BoardCurrencyConverter --> BoardChartEngine
  BoardCurrencyConverter --> BoardChartQuery
  BoardCurrencyConverter --> BoardQueryService
  BoardQueryService --> BoardChartEngine
  BoardQueryService --> BoardChartQuery
  BoardQueryService --> BoardCurrencyConverter

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3 stroke:#4C9F70,stroke-width:4px;
linkStyle 4,5,6,7,8,9,10,11,12,13 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Entry-point tests for mixed-currency totals: every query path returns currency amounts in the corporate currency.
 * The single-call SOQL aggregate (corporate in multi-currency orgs) is the source of truth; the `Database.Cursor`
 * tier and ungrouped MIN/MAX must match it.
 *
 * Needs a multi-currency org with at least two active currencies; every test skips gracefully otherwise.
 * Data: two Accounts (corporate 1,000 revenue; other-currency 2,000 revenue) and five Opportunities in two stages,
 * amounts in both currencies.
 */
@IsTest
private class BoardQueryServiceCurrencyTest {
    private static final Decimal TOLERANCE = 0.01;

    @TestSetup
    static void setup() {
        String other = otherActiveIsoCode();
        if (other == null) {
            return;
        }
        String corporate = BoardCurrencyConverter.forRequest().getCorporateIsoCode();
        Account corporateAccount = (Account) withCurrency(
            new Account(Name = 'Currency Corporate', AnnualRevenue = 1000),
            corporate
        );
        Account otherAccount = (Account) withCurrency(
            new Account(Name = 'Currency Other', AnnualRevenue = 2000),
            other
        );
        insert new List<Account>{ corporateAccount, otherAccount };
        insert new List<Opportunity>{
            opportunity('Corporate 100', corporateAccount.Id, 100, 'Prospecting', corporate),
            opportunity('Corporate 300', corporateAccount.Id, 300, 'Qualification', corporate),
            opportunity('Other 7', otherAccount.Id, 7, 'Prospecting', other),
            opportunity('Other 50', otherAccount.Id, 50, 'Qualification', other),
            opportunity('Other 1000', otherAccount.Id, 1000, 'Qualification', other)
        };
    }

    @IsTest
    static void metricCursorSumAndAvgEqualTheSingleCallSoqlResult() {
        if (otherActiveIsoCode() == null) {
            return;
        }
        for (String valueField : new List<String>{ 'Amount', 'Account.AnnualRevenue' }) {
            Decimal singleSum = (Decimal) run(metricRequest('SUM', valueField)).value;
            Decimal singleAvg = (Decimal) run(metricRequest('AVG', valueField)).value;
            Assert.areEqual(soqlAggregate('SUM', valueField), singleSum, 'Single-call path is the SOQL aggregate');

            BoardQueryService.CURSOR_AGGREGATE_THRESHOLD = 2;
            BoardQueryService.CURSOR_CHUNK_SIZE = 2;
            Map<String, Object> request = metricRequest('SUM', valueField);
            BoardQueryService.MetricResult first = run(request);
            Assert.areEqual('CURSOR', first.mode);
            BoardChartEngine.Partial merged = mergeMetricChunks(request, first.chunk);
            assertClose(singleSum, merged.sum, 'Cursor SUM of ' + valueField);
            assertClose(singleAvg, merged.sum / merged.count, 'Cursor AVG of ' + valueField);
            BoardQueryService.CURSOR_AGGREGATE_THRESHOLD = 49900;
        }
    }

    @IsTest
    static void metricMinAndMaxReturnCorporateValues() {
        if (otherActiveIsoCode() == null) {
            return;
        }
        for (String aggregateFunction : new List<String>{ 'MIN', 'MAX' }) {
            for (String valueField : new List<String>{ 'Amount', 'Account.AnnualRevenue' }) {
                assertClose(
                    soqlAggregate(aggregateFunction, valueField),
                    (Decimal) run(metricRequest(aggregateFunction, valueField)).value,
                    aggregateFunction + ' of ' + valueField
                );
            }
        }
    }

    @IsTest
    static void chartCursorCategoriesEqualSingleCallCategories() {
        if (otherActiveIsoCode() == null) {
            return;
        }
        for (String aggregateFunction : new List<String>{ 'SUM', 'MIN', 'MAX' }) {
            Map<String, Object> request = chartRequest(aggregateFunction, 'StageName');
            Map<String, Decimal> single = chartValues(BoardChartQuery.queryChart(JSON.serialize(request)));

            BoardQueryService.CURSOR_AGGREGATE_THRESHOLD = 2;
            BoardQueryService.CURSOR_CHUNK_SIZE = 2;
            BoardChartQuery.ChartResult first = BoardChartQuery.queryChart(JSON.serialize(request));
            Assert.areEqual('CURSOR', first.mode);
            Map<String, Decimal> merged = chartValues(completeChart(request, first));
            Assert.areEqual(single.keySet(), merged.keySet(), aggregateFunction);
            for (String stage : single.keySet()) {
                assertClose(single.get(stage), merged.get(stage), aggregateFunction + ' ' + stage);
            }
            BoardQueryService.CURSOR_AGGREGATE_THRESHOLD = 49900;
        }
    }

    @IsTest
    static void chartGroupedByCurrencyIsoCodeSelectsItOnce() {
        if (otherActiveIsoCode() == null) {
            return;
        }
        Map<String, Object> request = chartRequest('SUM', 'CurrencyIsoCode');
        BoardQueryService.CURSOR_AGGREGATE_THRESHOLD = 2;
        BoardQueryService.CURSOR_CHUNK_SIZE = 10;
        BoardChartQuery.ChartResult result = BoardChartQuery.queryChart(JSON.serialize(request));
        Assert.areEqual('CURSOR', result.mode);
        Assert.isTrue(result.isComplete);
        Map<String, Decimal> values = chartValues(result);
        Assert.areEqual(2, values.size(), 'One category per record currency');
        Decimal total = 0;
        for (Decimal value : values.values()) {
            total += value;
        }
        assertClose(soqlAggregate('SUM', 'Amount'), total, 'Converted total across currency categories');
    }

    // ---------------------------------------------------------------------------------------------------------
    // Helpers
    // ---------------------------------------------------------------------------------------------------------

    /** A non-corporate active currency, or null when the org cannot run these tests. */
    private static String otherActiveIsoCode() {
        if (!UserInfo.isMultiCurrencyOrganization()) {
            return null;
        }
        List<SObject> rows = Database.query(
            'SELECT IsoCode FROM CurrencyType WHERE IsActive = true AND IsCorporate = false ORDER BY IsoCode LIMIT 1'
        );
        return rows.isEmpty() ? null : (String) rows[0].get('IsoCode');
    }

    private static SObject withCurrency(SObject record, String isoCode) {
        record.put('CurrencyIsoCode', isoCode);
        return record;
    }

    private static Opportunity opportunity(String name, Id accountId, Decimal amount, String stage, String isoCode) {
        return (Opportunity) withCurrency(
            new Opportunity(
                Name = name,
                AccountId = accountId,
                Amount = amount,
                CloseDate = Date.today(),
                StageName = stage
            ),
            isoCode
        );
    }

    /** The single-call SOQL aggregate over every test Opportunity (corporate currency in multi-currency orgs). */
    private static Decimal soqlAggregate(String aggregateFunction, String valueField) {
        List<AggregateResult> rows = Database.query(
            'SELECT ' + aggregateFunction + '(' + valueField + ') v FROM Opportunity'
        );
        return (Decimal) rows[0].get('v');
    }

    private static Map<String, Object> metricRequest(String aggregateFunction, String valueField) {
        return new Map<String, Object>{
            'objectApiName' => 'Opportunity',
            'aggregateFunction' => aggregateFunction,
            'valueFieldApiName' => valueField,
            'filters' => new List<Object>(),
            'baseFilters' => new List<Object>(),
            // Compared with corporate SOQL aggregates: show them in the corporate currency.
            'displayCurrency' => BoardCurrencyConverter.forRequest().getCorporateIsoCode(),
            'refreshToken' => 0
        };
    }

    private static BoardQueryService.MetricResult run(Map<String, Object> request) {
        return BoardQueryService.queryMetric(JSON.serialize(request));
    }

    /** Merges every Metric cursor chunk's partial bucket. */
    private static BoardChartEngine.Partial mergeMetricChunks(
        Map<String, Object> request,
        BoardQueryService.AggregateChunk first
    ) {
        BoardChartEngine.Partial total;
        BoardQueryService.AggregateChunk chunk = first;
        Boolean complete = false;
        while (!complete) {
            for (BoardChartEngine.Partial bucket : chunk.buckets) {
                if (total == null) {
                    total = bucket;
                    continue;
                }
                total.sum += bucket.sum;
                total.count += bucket.count;
                total.min = total.min == null || (bucket.min != null && bucket.min < total.min)
                    ? bucket.min
                    : total.min;
                total.max = total.max == null || (bucket.max != null && bucket.max > total.max)
                    ? bucket.max
                    : total.max;
            }
            complete = chunk.isComplete;
            if (!complete) {
                Map<String, Object> next = request.clone();
                next.put('cursor', chunk.cursor);
                next.put('offset', chunk.nextOffset);
                chunk = BoardQueryService.fetchAggregateChunk(JSON.serialize(next));
            }
        }
        return total;
    }

    /** A one-Measure Chart widget request on Amount, in the corporate currency. */
    private static Map<String, Object> chartRequest(String aggregateFunction, String groupByField) {
        Map<String, Object> request = metricRequest(aggregateFunction, 'Amount');
        request.remove('aggregateFunction');
        request.remove('valueFieldApiName');
        request.put(
            'measures',
            new List<Object>{
                new Map<String, Object>{ 'aggregateFunction' => aggregateFunction, 'valueFieldApiName' => 'Amount' }
            }
        );
        request.put('groupByField', groupByField);
        return request;
    }

    /** Follows a Chart cursor until `isComplete`. */
    private static BoardChartQuery.ChartResult completeChart(
        Map<String, Object> request,
        BoardChartQuery.ChartResult first
    ) {
        BoardChartQuery.ChartResult result = first;
        while (!result.isComplete) {
            Map<String, Object> next = request.clone();
            next.put('cursor', result.cursor);
            next.put('offset', result.nextOffset);
            next.put('partialState', result.partialState);
            result = BoardChartQuery.fetchChartChunk(JSON.serialize(next));
        }
        return result;
    }

    /** Category label -> value of the only Measure. */
    private static Map<String, Decimal> chartValues(BoardChartQuery.ChartResult result) {
        Map<String, String> labels = new Map<String, String>();
        for (BoardChartEngine.ChartKey category : result.categories) {
            labels.put(category.key, category.label);
        }
        Map<String, Decimal> values = new Map<String, Decimal>();
        for (BoardChartEngine.ChartPoint point : result.points) {
            values.put(labels.get(point.categoryKey), point.value);
        }
        return values;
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
### `setup()`

`TESTSETUP`

#### Signature
```apex
private static void setup()
```

#### Return Type
**void**

---

### `metricCursorSumAndAvgEqualTheSingleCallSoqlResult()`

`ISTEST`

#### Signature
```apex
private static void metricCursorSumAndAvgEqualTheSingleCallSoqlResult()
```

#### Return Type
**void**

---

### `metricMinAndMaxReturnCorporateValues()`

`ISTEST`

#### Signature
```apex
private static void metricMinAndMaxReturnCorporateValues()
```

#### Return Type
**void**

---

### `chartCursorCategoriesEqualSingleCallCategories()`

`ISTEST`

#### Signature
```apex
private static void chartCursorCategoriesEqualSingleCallCategories()
```

#### Return Type
**void**

---

### `chartGroupedByCurrencyIsoCodeSelectsItOnce()`

`ISTEST`

#### Signature
```apex
private static void chartGroupedByCurrencyIsoCodeSelectsItOnce()
```

#### Return Type
**void**

---

### `otherActiveIsoCode()`

A non-corporate active currency, or null when the org cannot run these tests.

#### Signature
```apex
private static String otherActiveIsoCode()
```

#### Return Type
**String**

---

### `withCurrency(record, isoCode)`

#### Signature
```apex
private static SObject withCurrency(SObject record, String isoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| record | SObject |  |
| isoCode | String |  |

#### Return Type
**SObject**

---

### `opportunity(name, accountId, amount, stage, isoCode)`

#### Signature
```apex
private static Opportunity opportunity(String name, Id accountId, Decimal amount, String stage, String isoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| name | String |  |
| accountId | Id |  |
| amount | Decimal |  |
| stage | String |  |
| isoCode | String |  |

#### Return Type
**[Opportunity](../objects/Opportunity.md)**

---

### `soqlAggregate(aggregateFunction, valueField)`

The single-call SOQL aggregate over every test Opportunity (corporate currency in multi-currency orgs).

#### Signature
```apex
private static Decimal soqlAggregate(String aggregateFunction, String valueField)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| aggregateFunction | String |  |
| valueField | String |  |

#### Return Type
**Decimal**

---

### `metricRequest(aggregateFunction, valueField)`

#### Signature
```apex
private static Map<String,Object> metricRequest(String aggregateFunction, String valueField)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| aggregateFunction | String |  |
| valueField | String |  |

#### Return Type
**Map<String,Object>**

---

### `run(request)`

#### Signature
```apex
private static BoardQueryService.MetricResult run(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**BoardQueryService.MetricResult**

---

### `mergeMetricChunks(request, first)`

Merges every Metric cursor chunk&#x27;s partial bucket.

#### Signature
```apex
private static BoardChartEngine.Partial mergeMetricChunks(Map<String,Object> request, BoardQueryService.AggregateChunk first)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |
| first | BoardQueryService.AggregateChunk |  |

#### Return Type
**BoardChartEngine.Partial**

---

### `chartRequest(aggregateFunction, groupByField)`

A one-Measure Chart widget request on Amount, in the corporate currency.

#### Signature
```apex
private static Map<String,Object> chartRequest(String aggregateFunction, String groupByField)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| aggregateFunction | String |  |
| groupByField | String |  |

#### Return Type
**Map<String,Object>**

---

### `completeChart(request, first)`

Follows a Chart cursor until `isComplete` .

#### Signature
```apex
private static BoardChartQuery.ChartResult completeChart(Map<String,Object> request, BoardChartQuery.ChartResult first)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |
| first | BoardChartQuery.ChartResult |  |

#### Return Type
**BoardChartQuery.ChartResult**

---

### `chartValues(result)`

Category label -&gt; value of the only Measure.

#### Signature
```apex
private static Map<String,Decimal> chartValues(BoardChartQuery.ChartResult result)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| result | BoardChartQuery.ChartResult |  |

#### Return Type
**Map<String,Decimal>**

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