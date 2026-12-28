<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardErrors Class

`BoardErrorPayload` contract shared by the Board Apex services. 
 
Services throw `BoardErrors.BoardException` (via `error(...)` ) and convert every failure at the `@AuraEnabled` 
boundary with `toAuraException` , whose message is the serialized payload 
 `{ category, message, filterId, fieldPath, retryable }` . Unknown exceptions get a generic retryable message; their 
details (which may contain compiled SOQL/SOSL) are logged, never returned.

## Class Diagram

```mermaid
graph LR
  BoardErrors["BoardErrors"]:::mainApexClass
  click BoardErrors "../BoardErrors/"
  BoardAveragePerRecord["BoardAveragePerRecord"]:::apexClass
  click BoardAveragePerRecord "../BoardAveragePerRecord/"
  BoardAveragePerRecordTest["BoardAveragePerRecordTest"]:::apexTestClass
  click BoardAveragePerRecordTest "../BoardAveragePerRecordTest/"
  BoardBucketField["BoardBucketField"]:::apexClass
  click BoardBucketField "../BoardBucketField/"
  BoardBucketFieldTest["BoardBucketFieldTest"]:::apexTestClass
  click BoardBucketFieldTest "../BoardBucketFieldTest/"
  BoardChartEngine["BoardChartEngine"]:::apexClass
  click BoardChartEngine "../BoardChartEngine/"
  BoardChartEngineTest["BoardChartEngineTest"]:::apexTestClass
  click BoardChartEngineTest "../BoardChartEngineTest/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardChartQueryReferenceLineTest["BoardChartQueryReferenceLineTest"]:::apexTestClass
  click BoardChartQueryReferenceLineTest "../BoardChartQueryReferenceLineTest/"
  BoardCondition["BoardCondition"]:::apexClass
  click BoardCondition "../BoardCondition/"
  BoardConditionTest["BoardConditionTest"]:::apexTestClass
  click BoardConditionTest "../BoardConditionTest/"
  BoardCrossObjectMeasures["BoardCrossObjectMeasures"]:::apexClass
  click BoardCrossObjectMeasures "../BoardCrossObjectMeasures/"
  BoardCrossObjectMeasuresTest["BoardCrossObjectMeasuresTest"]:::apexTestClass
  click BoardCrossObjectMeasuresTest "../BoardCrossObjectMeasuresTest/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardCurrencyConverterTest["BoardCurrencyConverterTest"]:::apexTestClass
  click BoardCurrencyConverterTest "../BoardCurrencyConverterTest/"
  BoardCurrencyRangeFilterTest["BoardCurrencyRangeFilterTest"]:::apexTestClass
  click BoardCurrencyRangeFilterTest "../BoardCurrencyRangeFilterTest/"
  BoardDataProviderRows["BoardDataProviderRows"]:::apexClass
  click BoardDataProviderRows "../BoardDataProviderRows/"
  BoardDataProviderRowsTest["BoardDataProviderRowsTest"]:::apexTestClass
  click BoardDataProviderRowsTest "../BoardDataProviderRowsTest/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardDescribe["BoardDescribe"]:::apexClass
  click BoardDescribe "../BoardDescribe/"
  BoardForecastingQuota["BoardForecastingQuota"]:::apexClass
  click BoardForecastingQuota "../BoardForecastingQuota/"
  BoardForecastingQuotaTest["BoardForecastingQuotaTest"]:::apexTestClass
  click BoardForecastingQuotaTest "../BoardForecastingQuotaTest/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"
  BoardFormulaMeasureQueryTest["BoardFormulaMeasureQueryTest"]:::apexTestClass
  click BoardFormulaMeasureQueryTest "../BoardFormulaMeasureQueryTest/"
  BoardFormulaMeasures["BoardFormulaMeasures"]:::apexClass
  click BoardFormulaMeasures "../BoardFormulaMeasures/"
  BoardFormulaMeasuresTest["BoardFormulaMeasuresTest"]:::apexTestClass
  click BoardFormulaMeasuresTest "../BoardFormulaMeasuresTest/"
  BoardFormulaTest["BoardFormulaTest"]:::apexTestClass
  click BoardFormulaTest "../BoardFormulaTest/"
  BoardMetricQuery["BoardMetricQuery"]:::apexClass
  click BoardMetricQuery "../BoardMetricQuery/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardQueryServiceTeamTest["BoardQueryServiceTeamTest"]:::apexTestClass
  click BoardQueryServiceTeamTest "../BoardQueryServiceTeamTest/"
  BoardQueryServiceTest["BoardQueryServiceTest"]:::apexTestClass
  click BoardQueryServiceTest "../BoardQueryServiceTest/"
  BoardQuotaProvider["BoardQuotaProvider"]:::apexClass
  click BoardQuotaProvider "../BoardQuotaProvider/"
  BoardQuotaProviderTest["BoardQuotaProviderTest"]:::apexTestClass
  click BoardQuotaProviderTest "../BoardQuotaProviderTest/"
  BoardSchemaService["BoardSchemaService"]:::apexClass
  click BoardSchemaService "../BoardSchemaService/"
  BoardTableAggregate["BoardTableAggregate"]:::apexClass
  click BoardTableAggregate "../BoardTableAggregate/"
  BoardTableAggregateCursor["BoardTableAggregateCursor"]:::apexClass
  click BoardTableAggregateCursor "../BoardTableAggregateCursor/"
  BoardTableAggregateEngine["BoardTableAggregateEngine"]:::apexClass
  click BoardTableAggregateEngine "../BoardTableAggregateEngine/"
  BoardTableAggregateEngineTest["BoardTableAggregateEngineTest"]:::apexTestClass
  click BoardTableAggregateEngineTest "../BoardTableAggregateEngineTest/"
  BoardTableBucketGroup["BoardTableBucketGroup"]:::apexClass
  click BoardTableBucketGroup "../BoardTableBucketGroup/"
  BoardTableEngine["BoardTableEngine"]:::apexClass
  click BoardTableEngine "../BoardTableEngine/"
  BoardTableEngineTest["BoardTableEngineTest"]:::apexTestClass
  click BoardTableEngineTest "../BoardTableEngineTest/"
  BoardTableGrouping["BoardTableGrouping"]:::apexClass
  click BoardTableGrouping "../BoardTableGrouping/"
  BoardTableGroupLevel["BoardTableGroupLevel"]:::apexClass
  click BoardTableGroupLevel "../BoardTableGroupLevel/"
  BoardTableQuery["BoardTableQuery"]:::apexClass
  click BoardTableQuery "../BoardTableQuery/"
  BoardTableRowLimit["BoardTableRowLimit"]:::apexClass
  click BoardTableRowLimit "../BoardTableRowLimit/"


  BoardAveragePerRecord --> BoardErrors
  BoardAveragePerRecordTest --> BoardErrors
  BoardBucketField --> BoardErrors
  BoardBucketFieldTest --> BoardErrors
  BoardChartEngine --> BoardErrors
  BoardChartEngineTest --> BoardErrors
  BoardChartQuery --> BoardErrors
  BoardChartQueryReferenceLineTest --> BoardErrors
  BoardCondition --> BoardErrors
  BoardConditionTest --> BoardErrors
  BoardCrossObjectMeasures --> BoardErrors
  BoardCrossObjectMeasuresTest --> BoardErrors
  BoardCurrencyConverter --> BoardErrors
  BoardCurrencyConverterTest --> BoardErrors
  BoardCurrencyRangeFilterTest --> BoardErrors
  BoardDataProviderRows --> BoardErrors
  BoardDataProviderRowsTest --> BoardErrors
  BoardDataProviders --> BoardErrors
  BoardDescribe --> BoardErrors
  BoardForecastingQuota --> BoardErrors
  BoardForecastingQuotaTest --> BoardErrors
  BoardFormula --> BoardErrors
  BoardFormulaMeasureQueryTest --> BoardErrors
  BoardFormulaMeasures --> BoardErrors
  BoardFormulaMeasuresTest --> BoardErrors
  BoardFormulaTest --> BoardErrors
  BoardMetricQuery --> BoardErrors
  BoardQueryService --> BoardErrors
  BoardQueryServiceTeamTest --> BoardErrors
  BoardQueryServiceTest --> BoardErrors
  BoardQuotaProvider --> BoardErrors
  BoardQuotaProviderTest --> BoardErrors
  BoardSchemaService --> BoardErrors
  BoardTableAggregate --> BoardErrors
  BoardTableAggregateCursor --> BoardErrors
  BoardTableAggregateEngine --> BoardErrors
  BoardTableAggregateEngineTest --> BoardErrors
  BoardTableBucketGroup --> BoardErrors
  BoardTableEngine --> BoardErrors
  BoardTableEngineTest --> BoardErrors
  BoardTableGrouping --> BoardErrors
  BoardTableGroupLevel --> BoardErrors
  BoardTableQuery --> BoardErrors
  BoardTableRowLimit --> BoardErrors

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * `BoardErrorPayload` contract shared by the Board Apex services.
 *
 * Services throw `BoardErrors.BoardException` (via `error(...)`) and convert every failure at the `@AuraEnabled`
 * boundary with `toAuraException`, whose message is the serialized payload
 * `{ category, message, filterId, fieldPath, retryable }`. Unknown exceptions get a generic retryable message; their
 * details (which may contain compiled SOQL/SOSL) are logged, never returned.
 */
public with sharing class BoardErrors {
    public static final String CONFIG_ERROR = 'CONFIG_ERROR';
    public static final String ACCESS_ERROR = 'ACCESS_ERROR';
    public static final String LIMIT_EXCEEDED = 'LIMIT_EXCEEDED';
    public static final String QUERY_ERROR = 'QUERY_ERROR';

    @TestVisible
    private static final String GENERIC_MESSAGE = 'The request failed. Retry, or contact your admin.';
    private static final String NON_SELECTIVE_MESSAGE = 'This view spans too many records for a selective query. Narrow the Date Range or add filters to view results.';

    /** Tests: the last unexpected (non-Board) failure turned into the generic message, to report its real cause. */
    @TestVisible
    private static Exception lastUnexpected;

    public static BoardException error(String category, String message, String filterId, String fieldPath) {
        return error(category, message, filterId, fieldPath, false);
    }

    public static BoardException error(
        String category,
        String message,
        String filterId,
        String fieldPath,
        Boolean retryable
    ) {
        BoardException boardError = new BoardException(message);
        boardError.category = category;
        boardError.filterId = filterId;
        boardError.fieldPath = fieldPath;
        boardError.retryable = retryable;
        return boardError;
    }

    /** Serializes any failure into a `BoardErrorPayload` `AuraHandledException`. */
    public static AuraHandledException toAuraException(Exception failure) {
        Map<String, Object> payload = new Map<String, Object>{
            'category' => QUERY_ERROR,
            'message' => GENERIC_MESSAGE,
            'filterId' => null,
            'fieldPath' => null,
            'retryable' => true
        };
        if (failure instanceof BoardException) {
            BoardException boardError = (BoardException) failure;
            payload.put('category', boardError.category);
            payload.put('message', boardError.getMessage());
            payload.put('filterId', boardError.filterId);
            payload.put('fieldPath', boardError.fieldPath);
            payload.put('retryable', boardError.retryable == true);
        } else if (failure instanceof QueryException && failure.getMessage().containsIgnoreCase('non-selective')) {
            payload.put('category', LIMIT_EXCEEDED);
            payload.put('message', NON_SELECTIVE_MESSAGE);
            payload.put('retryable', false);
        } else {
            lastUnexpected = failure;
            System.debug(
                LoggingLevel.ERROR,
                'Board request failed: ' +
                    failure.getTypeName() +
                    ': ' +
                    failure.getMessage() +
                    '\n' +
                    failure.getStackTraceString()
            );
        }
        String serialized = JSON.serialize(payload);
        AuraHandledException auraError = new AuraHandledException(serialized);
        auraError.setMessage(serialized);
        return auraError;
    }

    /** A classified Board failure (`category`, optional `filterId`/`fieldPath`, `retryable`). */
    public class BoardException extends Exception {
        public String category;
        public String filterId;
        public String fieldPath;
        public Boolean retryable;
    }
}
```

## Fields
### `CONFIG_ERROR`

#### Signature
```apex
public static final CONFIG_ERROR
```

#### Type
String

---

### `ACCESS_ERROR`

#### Signature
```apex
public static final ACCESS_ERROR
```

#### Type
String

---

### `LIMIT_EXCEEDED`

#### Signature
```apex
public static final LIMIT_EXCEEDED
```

#### Type
String

---

### `QUERY_ERROR`

#### Signature
```apex
public static final QUERY_ERROR
```

#### Type
String

---

### `GENERIC_MESSAGE`

`TESTVISIBLE`

#### Signature
```apex
private static final GENERIC_MESSAGE
```

#### Type
String

---

### `NON_SELECTIVE_MESSAGE`

#### Signature
```apex
private static final NON_SELECTIVE_MESSAGE
```

#### Type
String

---

### `lastUnexpected`

`TESTVISIBLE`

Tests: the last unexpected (non-Board) failure turned into the generic message, to report its real cause.

#### Signature
```apex
private static lastUnexpected
```

#### Type
Exception

## Methods
### `error(category, message, filterId, fieldPath)`

#### Signature
```apex
public static BoardException error(String category, String message, String filterId, String fieldPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| category | String |  |
| message | String |  |
| filterId | String |  |
| fieldPath | String |  |

#### Return Type
**BoardException**

---

### `error(category, message, filterId, fieldPath, retryable)`

#### Signature
```apex
public static BoardException error(String category, String message, String filterId, String fieldPath, Boolean retryable)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| category | String |  |
| message | String |  |
| filterId | String |  |
| fieldPath | String |  |
| retryable | Boolean |  |

#### Return Type
**BoardException**

---

### `toAuraException(failure)`

Serializes any failure into a `BoardErrorPayload`  `AuraHandledException` .

#### Signature
```apex
public static AuraHandledException toAuraException(Exception failure)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| failure | Exception |  |

#### Return Type
**AuraHandledException**

## Classes
### BoardException Class

A classified Board failure ( `category` , optional `filterId` / `fieldPath` , `retryable` ).

#### Fields
##### `category`

###### Signature
```apex
public category
```

###### Type
String

---

##### `filterId`

###### Signature
```apex
public filterId
```

###### Type
String

---

##### `fieldPath`

###### Signature
```apex
public fieldPath
```

###### Type
String

---

##### `retryable`

###### Signature
```apex
public retryable
```

###### Type
Boolean