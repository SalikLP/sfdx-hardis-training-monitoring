<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardDataProviderRequest Class

What a Data provider receives (see `BoardDataProvider` ): the Widget&#x27;s data scope as condition trees and its 
grouping and Measures. 
 
Every `Condition` came from one Filter binding or Base filter: `filterId` names it, `path` is the field it compiled 
onto on `objectApiName` (a child-relationship binding&#x27;s path is relative to its child object), and `values` hold 
typed values (Id, Date, Datetime, Decimal, Boolean, String). Text searches ( `SOSL` ) are not part of the trees.

## Class Diagram

```mermaid
graph LR
  BoardDataProviderRequest["BoardDataProviderRequest"]:::mainApexClass
  click BoardDataProviderRequest "../BoardDataProviderRequest/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardDataProvider["BoardDataProvider"]:::apexClass
  click BoardDataProvider "../BoardDataProvider/"
  BoardDataProviderResult["BoardDataProviderResult"]:::apexClass
  click BoardDataProviderResult "../BoardDataProviderResult/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardAveragePerRecordQueryTest["BoardAveragePerRecordQueryTest"]:::apexTestClass
  click BoardAveragePerRecordQueryTest "../BoardAveragePerRecordQueryTest/"
  BoardCrossObjectProviderTest["BoardCrossObjectProviderTest"]:::apexTestClass
  click BoardCrossObjectProviderTest "../BoardCrossObjectProviderTest/"
  BoardDataProviderCurrencyTest["BoardDataProviderCurrencyTest"]:::apexTestClass
  click BoardDataProviderCurrencyTest "../BoardDataProviderCurrencyTest/"
  BoardDataProviderRows["BoardDataProviderRows"]:::apexClass
  click BoardDataProviderRows "../BoardDataProviderRows/"
  BoardDataProviderRowsTest["BoardDataProviderRowsTest"]:::apexTestClass
  click BoardDataProviderRowsTest "../BoardDataProviderRowsTest/"
  BoardDataProvidersTest["BoardDataProvidersTest"]:::apexTestClass
  click BoardDataProvidersTest "../BoardDataProvidersTest/"
  BoardMeasureConditionTest["BoardMeasureConditionTest"]:::apexTestClass
  click BoardMeasureConditionTest "../BoardMeasureConditionTest/"
  BoardQuotaProvider["BoardQuotaProvider"]:::apexClass
  click BoardQuotaProvider "../BoardQuotaProvider/"
  BoardQuotaProviderTest["BoardQuotaProviderTest"]:::apexTestClass
  click BoardQuotaProviderTest "../BoardQuotaProviderTest/"

  BoardDataProviderRequest --> BoardCurrencyConverter
  BoardDataProviderRequest --> BoardDataProvider
  BoardDataProviderRequest --> BoardDataProviderResult
  BoardDataProviderRequest --> BoardDataProviders

  BoardAveragePerRecordQueryTest --> BoardDataProviderRequest
  BoardCrossObjectProviderTest --> BoardDataProviderRequest
  BoardDataProvider --> BoardDataProviderRequest
  BoardDataProviderCurrencyTest --> BoardDataProviderRequest
  BoardDataProviderRows --> BoardDataProviderRequest
  BoardDataProviderRowsTest --> BoardDataProviderRequest
  BoardDataProviders --> BoardDataProviderRequest
  BoardDataProvidersTest --> BoardDataProviderRequest
  BoardMeasureConditionTest --> BoardDataProviderRequest
  BoardQuotaProvider --> BoardDataProviderRequest
  BoardQuotaProviderTest --> BoardDataProviderRequest

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3 stroke:#4C9F70,stroke-width:4px;
linkStyle 4,5,6,7,8,9,10,11,12,13,14 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * What a Data provider receives (see `BoardDataProvider`): the Widget's data scope as condition trees and its
 * grouping and Measures.
 *
 * Every `Condition` came from one Filter binding or Base filter: `filterId` names it, `path` is the field it compiled
 * onto on `objectApiName` (a child-relationship binding's path is relative to its child object), and `values` hold
 * typed values (Id, Date, Datetime, Decimal, Boolean, String). Text searches (`SOSL`) are not part of the trees.
 */
global inherited sharing class BoardDataProviderRequest {
    /** `chart` or `metric`. */
    global String widgetType;
    global String objectApiName;
    /** Applied Board filters after Filter bindings, one condition (or AND / OR group) per filter. */
    global List<Condition> filters = new List<Condition>();
    /** The Widget's Base filters, one condition (or AND / OR group) per entry. */
    global List<Condition> baseFilters = new List<Condition>();
    /** Record context conditions (empty off a record page or when the Widget opts out). */
    global List<Condition> recordContext = new List<Condition>();
    /** Category field path (null on a Metric widget). */
    global String groupByField;
    global String dateGranularity;
    /** Series field path (null without a series field). */
    global String seriesField;
    /** Panel field path of Small multiples (null without): one more grouping, keyed by `Bucket.panelValue`. */
    global String panelField;
    /** Date granularity of a date Panel field (null otherwise). */
    global String panelDateGranularity;
    /** The Widget's Measures in order; each bucket returns one partial per Measure, in this order. */
    global List<Measure> measures = new List<Measure>();
    /**
     * The Widget's query request as sent by the Widget (`objectApiName`, `filters`, `baseFilters`, `groupByField`,
     * `measures`...). `runStandardQuery` runs it, so a provider can change it first (e.g. another object).
     */
    global Map<String, Object> query = new Map<String, Object>();
    /**
     * ISO code of the Board's Display currency, the currency the engine shows this Widget's amounts in (the org
     * currency in single-currency orgs). For information only: return amounts in the corporate currency.
     */
    global String displayCurrency;

    global BoardDataProviderRequest() {
    }

    /**
     * Engine helper: a corporate-currency amount in `displayCurrency` (e.g. for a label). Never use it on returned
     * partials: the engine converts those. Null stays null; single-currency orgs: unchanged.
     */
    global Decimal toDisplayCurrency(Decimal corporateAmount) {
        return (Decimal) BoardCurrencyConverter.forRequest().fromCorporate(corporateAmount, displayCurrency);
    }

    /**
     * Runs the standard query for `query` and returns its buckets in the provider result shape, ready to add to a
     * result (buckets with the same keys merge). Fails with the Widget's own errors (e.g. `LIMIT_EXCEEDED`).
     */
    global List<BoardDataProviderResult.Bucket> runStandardQuery() {
        return BoardDataProviders.standardBuckets(query);
    }

    /** A condition on one field path, or (with `logic`) an AND / OR group of `children`. */
    global class Condition {
        /** `AND` / `OR` for a group; null for a condition. */
        global String logic;
        global List<Condition> children = new List<Condition>();
        global String filterId;
        global String path;
        /** `EQ`, `NEQ`, `GT`, `GTE`, `LT`, `LTE`, `IN`, `NOT_IN`, `INCLUDES`, `EXCLUDES`, `LIKE`, `RELATIVE_DATE`. */
        global String operator;
        global List<Object> values = new List<Object>();

        global Condition() {
        }

        global Boolean isGroup() {
            return logic != null;
        }
    }

    /** One Measure of the Widget. */
    global class Measure {
        global Integer index;
        /** `COUNT`, `SUM`, `AVG`, `MIN` or `MAX`. */
        global String aggregateFunction;
        /** Value field path (null for `COUNT`). */
        global String valueFieldApiName;
        global String label;
        /** The Measure condition limiting the rows this Measure aggregates (null when none). */
        global Condition condition;

        global Measure() {
        }
    }
}
```

## Fields
### `widgetType`

`chart` or `metric` .

#### Signature
```apex
global widgetType
```

#### Type
String

---

### `objectApiName`

#### Signature
```apex
global objectApiName
```

#### Type
String

---

### `filters`

Applied Board filters after Filter bindings, one condition (or AND / OR group) per filter.

#### Signature
```apex
global filters
```

#### Type
List<Condition>

---

### `baseFilters`

The Widget&#x27;s Base filters, one condition (or AND / OR group) per entry.

#### Signature
```apex
global baseFilters
```

#### Type
List<Condition>

---

### `recordContext`

Record context conditions (empty off a record page or when the Widget opts out).

#### Signature
```apex
global recordContext
```

#### Type
List<Condition>

---

### `groupByField`

Category field path (null on a Metric widget).

#### Signature
```apex
global groupByField
```

#### Type
String

---

### `dateGranularity`

#### Signature
```apex
global dateGranularity
```

#### Type
String

---

### `seriesField`

Series field path (null without a series field).

#### Signature
```apex
global seriesField
```

#### Type
String

---

### `panelField`

Panel field path of Small multiples (null without): one more grouping, keyed by `Bucket.panelValue` .

#### Signature
```apex
global panelField
```

#### Type
String

---

### `panelDateGranularity`

Date granularity of a date Panel field (null otherwise).

#### Signature
```apex
global panelDateGranularity
```

#### Type
String

---

### `measures`

The Widget&#x27;s Measures in order; each bucket returns one partial per Measure, in this order.

#### Signature
```apex
global measures
```

#### Type
List<Measure>

---

### `query`

The Widget&#x27;s query request as sent by the Widget ( `objectApiName` , `filters` , `baseFilters` , `groupByField` , 
 `measures` ...). `runStandardQuery` runs it, so a provider can change it first (e.g. another object).

#### Signature
```apex
global query
```

#### Type
Map<String,Object>

---

### `displayCurrency`

ISO code of the Board&#x27;s Display currency, the currency the engine shows this Widget&#x27;s amounts in (the org 
currency in single-currency orgs). For information only: return amounts in the corporate currency.

#### Signature
```apex
global displayCurrency
```

#### Type
String

## Constructors
### `BoardDataProviderRequest()`

#### Signature
```apex
global BoardDataProviderRequest()
```

## Methods
### `toDisplayCurrency(corporateAmount)`

Engine helper: a corporate-currency amount in `displayCurrency` (e.g. for a label). Never use it on returned 
partials: the engine converts those. Null stays null; single-currency orgs: unchanged.

#### Signature
```apex
global Decimal toDisplayCurrency(Decimal corporateAmount)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| corporateAmount | Decimal |  |

#### Return Type
**Decimal**

---

### `runStandardQuery()`

Runs the standard query for `query` and returns its buckets in the provider result shape, ready to add to a 
result (buckets with the same keys merge). Fails with the Widget&#x27;s own errors (e.g. `LIMIT_EXCEEDED` ).

#### Signature
```apex
global List<BoardDataProviderResult.Bucket> runStandardQuery()
```

#### Return Type
**List<BoardDataProviderResult.Bucket>**

## Classes
### Condition Class

A condition on one field path, or (with `logic` ) an AND / OR group of `children` .

#### Fields
##### `logic`

`AND` / `OR` for a group; null for a condition.

###### Signature
```apex
global logic
```

###### Type
String

---

##### `children`

###### Signature
```apex
global children
```

###### Type
List<Condition>

---

##### `filterId`

###### Signature
```apex
global filterId
```

###### Type
String

---

##### `path`

###### Signature
```apex
global path
```

###### Type
String

---

##### `operator`

`EQ` , `NEQ` , `GT` , `GTE` , `LT` , `LTE` , `IN` , `NOT_IN` , `INCLUDES` , `EXCLUDES` , `LIKE` , `RELATIVE_DATE` .

###### Signature
```apex
global operator
```

###### Type
String

---

##### `values`

###### Signature
```apex
global values
```

###### Type
List<Object>

#### Constructors
##### `Condition()`

###### Signature
```apex
global Condition()
```

#### Methods
##### `isGroup()`

###### Signature
```apex
global Boolean isGroup()
```

###### Return Type
**Boolean**

### Measure Class

One Measure of the Widget.

#### Fields
##### `index`

###### Signature
```apex
global index
```

###### Type
Integer

---

##### `aggregateFunction`

`COUNT` , `SUM` , `AVG` , `MIN` or `MAX` .

###### Signature
```apex
global aggregateFunction
```

###### Type
String

---

##### `valueFieldApiName`

Value field path (null for `COUNT` ).

###### Signature
```apex
global valueFieldApiName
```

###### Type
String

---

##### `label`

###### Signature
```apex
global label
```

###### Type
String

---

##### `condition`

The Measure condition limiting the rows this Measure aggregates (null when none).

###### Signature
```apex
global condition
```

###### Type
Condition

#### Constructors
##### `Measure()`

###### Signature
```apex
global Measure()
```