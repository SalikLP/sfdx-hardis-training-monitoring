<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardQuotaProvider Class

Quota provider: the Data provider shipped with the product that supplies quota amounts as a Cross-object measure. 
An Admin names it ( `dataProvider: 'BoardQuotaProvider'` ) on a Cross-object measure whose source object is 
ForecastingQuota. 
 
- Viewers with the custom permission `Board_ViewAllQuotas` (permission set *Board Quota Viewer*) read in system mode 
without sharing: every quota the Filter context allows. 
- Everyone else reads in USER_MODE: exactly the quotas Salesforce already shows them (their own, plus their team&#x27;s 
when they&#x27;re a forecast manager in the forecast hierarchy). 
- No role cap of its own: the Measure&#x27;s request runs as the engine compiled it, so bound filters (including Team, 
 `QuotaOwner.UserRoleId` ) and the Measure condition ( `ForecastingType.DeveloperName` , already turned into 
 `ForecastingTypeId` ) still apply. 
- ForecastingQuota only, SUM or COUNT of `QuotaAmount` ; any other request is rejected as a config error. 
- Returns corporate amounts (like the standard query); the engine converts them to the Display currency. 
 
ForecastingQuota is only referenced dynamically, so this class compiles in orgs without Forecasting.

**Implements**

[BoardDataProvider](BoardDataProvider.md)

## Class Diagram

```mermaid
graph LR
  BoardQuotaProvider["BoardQuotaProvider"]:::mainApexClass
  click BoardQuotaProvider "../BoardQuotaProvider/"
  BoardDataProvider["BoardDataProvider"]:::apexClass
  click BoardDataProvider "../BoardDataProvider/"
  BoardDataProviderRequest["BoardDataProviderRequest"]:::apexClass
  click BoardDataProviderRequest "../BoardDataProviderRequest/"
  BoardDataProviderResult["BoardDataProviderResult"]:::apexClass
  click BoardDataProviderResult "../BoardDataProviderResult/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardForecastingQuota["BoardForecastingQuota"]:::apexClass
  click BoardForecastingQuota "../BoardForecastingQuota/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardQuotaProviderTest["BoardQuotaProviderTest"]:::apexTestClass
  click BoardQuotaProviderTest "../BoardQuotaProviderTest/"

  BoardQuotaProvider --> BoardDataProvider
  BoardQuotaProvider --> BoardDataProviderRequest
  BoardQuotaProvider --> BoardDataProviderResult
  BoardQuotaProvider --> BoardDataProviders
  BoardQuotaProvider --> BoardErrors
  BoardQuotaProvider --> BoardForecastingQuota
  BoardQuotaProvider --> BoardQueryService

  BoardForecastingQuota --> BoardQuotaProvider
  BoardQuotaProviderTest --> BoardQuotaProvider

  BoardDataProvider --> BoardDataProviderRequest
  BoardDataProvider --> BoardDataProviderResult
  BoardDataProviderRequest --> BoardDataProvider
  BoardDataProviderRequest --> BoardDataProviderResult
  BoardDataProviderRequest --> BoardDataProviders
  BoardDataProviderResult --> BoardDataProvider
  BoardDataProviders --> BoardDataProvider
  BoardDataProviders --> BoardDataProviderRequest
  BoardDataProviders --> BoardDataProviderResult
  BoardDataProviders --> BoardErrors
  BoardDataProviders --> BoardQueryService
  BoardForecastingQuota --> BoardErrors
  BoardQueryService --> BoardDataProvider
  BoardQueryService --> BoardDataProviders
  BoardQueryService --> BoardErrors
  BoardQuotaProviderTest --> BoardDataProvider
  BoardQuotaProviderTest --> BoardDataProviderRequest
  BoardQuotaProviderTest --> BoardDataProviderResult
  BoardQuotaProviderTest --> BoardDataProviders
  BoardQuotaProviderTest --> BoardErrors
  BoardQuotaProviderTest --> BoardForecastingQuota
  BoardQuotaProviderTest --> BoardQueryService

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3,4,5,6 stroke:#4C9F70,stroke-width:4px;
linkStyle 7,8 stroke:#FF8C00,stroke-width:2px;
linkStyle 9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Quota provider: the Data provider shipped with the product that supplies quota amounts as a Cross-object measure.
 * An Admin names it (`dataProvider: 'BoardQuotaProvider'`) on a Cross-object measure whose source object is
 * ForecastingQuota.
 *
 * - Viewers with the custom permission `Board_ViewAllQuotas` (permission set *Board Quota Viewer*) read in system mode
 *   without sharing: every quota the Filter context allows.
 * - Everyone else reads in USER_MODE: exactly the quotas Salesforce already shows them (their own, plus their team's
 *   when they're a forecast manager in the forecast hierarchy).
 * - No role cap of its own: the Measure's request runs as the engine compiled it, so bound filters (including Team,
 *   `QuotaOwner.UserRoleId`) and the Measure condition (`ForecastingType.DeveloperName`, already turned into
 *   `ForecastingTypeId`) still apply.
 * - ForecastingQuota only, SUM or COUNT of `QuotaAmount`; any other request is rejected as a config error.
 * - Returns corporate amounts (like the standard query); the engine converts them to the Display currency.
 *
 * ForecastingQuota is only referenced dynamically, so this class compiles in orgs without Forecasting.
 */
global with sharing class BoardQuotaProvider implements BoardDataProvider {
    /** Custom permission granting system-mode quota reads (permission set *Board Quota Viewer*). */
    public static final String VIEW_ALL_PERMISSION = 'Board_ViewAllQuotas';
    private static final String AMOUNT_FIELD = 'QuotaAmount';

    /** Runs the Measure's standard query (`request.query`) in system mode or USER_MODE; buckets in corporate currency. */
    public interface QuotaQuery {
        List<BoardDataProviderResult.Bucket> run(Map<String, Object> query, Boolean systemMode);
    }

    @TestVisible
    private static QuotaQuery activeQuery = new EngineQuery();

    global BoardQuotaProvider() {
    }

    global BoardDataProviderResult provide(BoardDataProviderRequest request) {
        BoardDataProviderResult result = new BoardDataProviderResult();
        Boolean isQuotaSource = BoardForecastingQuota.isForecastingQuota(request.objectApiName);
        for (BoardDataProviderRequest.Measure measure : request.measures) {
            String reason = isQuotaSource
                ? measureProblem(measure)
                : 'The Quota provider only reads ForecastingQuota, not ' + request.objectApiName + '.';
            if (reason != null) {
                result.rejectMeasure(measure.index, reason);
            }
        }
        if (!result.rejectedMeasures.isEmpty()) {
            return result;
        }
        result.buckets = activeQuery.run(request.query, canViewAllQuotas());
        return result;
    }

    /** True when the running user has the custom permission `Board_ViewAllQuotas`. */
    public static Boolean canViewAllQuotas() {
        return FeatureManagement.checkPermission(VIEW_ALL_PERMISSION);
    }

    /** Why the Quota provider can't supply `measure` (null when it can: SUM or COUNT of QuotaAmount). */
    private static String measureProblem(BoardDataProviderRequest.Measure measure) {
        String aggregateFunction = measure.aggregateFunction == null ? '' : measure.aggregateFunction.toUpperCase();
        if (aggregateFunction == 'COUNT') {
            return null;
        }
        if (aggregateFunction != 'SUM') {
            return 'The Quota provider supports only SUM or COUNT of ' +
                AMOUNT_FIELD +
                ', not ' +
                aggregateFunction +
                '.';
        }
        String valueField = measure.valueFieldApiName == null ? '' : measure.valueFieldApiName.trim();
        if (!valueField.equalsIgnoreCase(AMOUNT_FIELD)) {
            return 'The Quota provider can only sum ' + AMOUNT_FIELD + ', not ' + valueField + '.';
        }
        return null;
    }

    /** The engine's standard query for the Measure's request, read in the chosen mode. */
    public class EngineQuery implements QuotaQuery {
        public List<BoardDataProviderResult.Bucket> run(Map<String, Object> query, Boolean systemMode) {
            return BoardDataProviders.standardBuckets(query, systemMode ? new SystemModeQueries() : null);
        }
    }

    /**
     * Reads in system mode without sharing: object, field and record access are all ignored. Private, and it checks
     * `Board_ViewAllQuotas` itself on every statement, so no other code path can use it to read in system mode.
     */
    @TestVisible
    private without sharing class SystemModeQueries implements BoardQueryService.QueryExecutor {
        public List<SObject> query(String soql, Map<String, Object> binds) {
            requireViewAll();
            return Database.queryWithBinds(soql, binds, AccessLevel.SYSTEM_MODE);
        }

        public Integer countQuery(String soql, Map<String, Object> binds) {
            requireViewAll();
            return Database.countQueryWithBinds(soql, binds, AccessLevel.SYSTEM_MODE);
        }

        private void requireViewAll() {
            if (!canViewAllQuotas()) {
                throw BoardErrors.error(
                    BoardErrors.ACCESS_ERROR,
                    'Reading all quotas needs the ' + VIEW_ALL_PERMISSION + ' permission.',
                    null,
                    null
                );
            }
        }
    }
}
```

## Fields
### `VIEW_ALL_PERMISSION`

Custom permission granting system-mode quota reads (permission set *Board Quota Viewer*).

#### Signature
```apex
public static final VIEW_ALL_PERMISSION
```

#### Type
String

---

### `AMOUNT_FIELD`

#### Signature
```apex
private static final AMOUNT_FIELD
```

#### Type
String

---

### `activeQuery`

`TESTVISIBLE`

#### Signature
```apex
private static activeQuery
```

#### Type
QuotaQuery

## Constructors
### `BoardQuotaProvider()`

#### Signature
```apex
global BoardQuotaProvider()
```

## Methods
### `provide(request)`

#### Signature
```apex
global BoardDataProviderResult provide(BoardDataProviderRequest request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | [BoardDataProviderRequest](BoardDataProviderRequest.md) |  |

#### Return Type
**[BoardDataProviderResult](BoardDataProviderResult.md)**

---

### `canViewAllQuotas()`

True when the running user has the custom permission `Board_ViewAllQuotas` .

#### Signature
```apex
public static Boolean canViewAllQuotas()
```

#### Return Type
**Boolean**

---

### `measureProblem(measure)`

Why the Quota provider can&#x27;t supply `measure` (null when it can: SUM or COUNT of QuotaAmount).

#### Signature
```apex
private static String measureProblem(BoardDataProviderRequest.Measure measure)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| measure | BoardDataProviderRequest.Measure |  |

#### Return Type
**String**

## Classes
### EngineQuery Class

The engine&#x27;s standard query for the Measure&#x27;s request, read in the chosen mode.

**Implements**

QuotaQuery

#### Methods
##### `run(query, systemMode)`

###### Signature
```apex
public List<BoardDataProviderResult.Bucket> run(Map<String,Object> query, Boolean systemMode)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| query | Map<String,Object> |  |
| systemMode | Boolean |  |

###### Return Type
**List<BoardDataProviderResult.Bucket>**

### SystemModeQueries Class

`TESTVISIBLE`

Reads in system mode without sharing: object, field and record access are all ignored. Private, and it checks 
 `Board_ViewAllQuotas` itself on every statement, so no other code path can use it to read in system mode.

**Implements**

BoardQueryService.QueryExecutor

#### Methods
##### `query(soql, binds)`

###### Signature
```apex
public List<SObject> query(String soql, Map<String,Object> binds)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| soql | String |  |
| binds | Map<String,Object> |  |

###### Return Type
**List<SObject>**

---

##### `countQuery(soql, binds)`

###### Signature
```apex
public Integer countQuery(String soql, Map<String,Object> binds)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| soql | String |  |
| binds | Map<String,Object> |  |

###### Return Type
**Integer**

---

##### `requireViewAll()`

###### Signature
```apex
private void requireViewAll()
```

###### Return Type
**void**

## Interfaces
### QuotaQuery Interface

Runs the Measure&#x27;s standard query ( `request.query` ) in system mode or USER_MODE; buckets in corporate currency.

#### Methods
##### `run(query, systemMode)`

###### Signature
```apex
public List<BoardDataProviderResult.Bucket> run(Map<String,Object> query, Boolean systemMode)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| query | Map<String,Object> |  |
| systemMode | Boolean |  |

###### Return Type
**List<BoardDataProviderResult.Bucket>**