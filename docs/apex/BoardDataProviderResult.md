<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardDataProviderResult Class

What a Data provider returns (see `BoardDataProvider` ): partial buckets, which filters it applied or ignored, and 
the Measures it can&#x27;t supply. Never rows.

## Class Diagram

```mermaid
graph LR
  BoardDataProviderResult["BoardDataProviderResult"]:::mainApexClass
  click BoardDataProviderResult "../BoardDataProviderResult/"
  BoardDataProvider["BoardDataProvider"]:::apexClass
  click BoardDataProvider "../BoardDataProvider/"
  BoardAveragePerRecordQueryTest["BoardAveragePerRecordQueryTest"]:::apexTestClass
  click BoardAveragePerRecordQueryTest "../BoardAveragePerRecordQueryTest/"
  BoardCrossObjectProviderTest["BoardCrossObjectProviderTest"]:::apexTestClass
  click BoardCrossObjectProviderTest "../BoardCrossObjectProviderTest/"
  BoardDataProviderCurrencyTest["BoardDataProviderCurrencyTest"]:::apexTestClass
  click BoardDataProviderCurrencyTest "../BoardDataProviderCurrencyTest/"
  BoardDataProviderRequest["BoardDataProviderRequest"]:::apexClass
  click BoardDataProviderRequest "../BoardDataProviderRequest/"
  BoardDataProviderRows["BoardDataProviderRows"]:::apexClass
  click BoardDataProviderRows "../BoardDataProviderRows/"
  BoardDataProviderRowsTest["BoardDataProviderRowsTest"]:::apexTestClass
  click BoardDataProviderRowsTest "../BoardDataProviderRowsTest/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardDataProvidersTest["BoardDataProvidersTest"]:::apexTestClass
  click BoardDataProvidersTest "../BoardDataProvidersTest/"
  BoardMeasureConditionTest["BoardMeasureConditionTest"]:::apexTestClass
  click BoardMeasureConditionTest "../BoardMeasureConditionTest/"
  BoardQuotaProvider["BoardQuotaProvider"]:::apexClass
  click BoardQuotaProvider "../BoardQuotaProvider/"
  BoardQuotaProviderTest["BoardQuotaProviderTest"]:::apexTestClass
  click BoardQuotaProviderTest "../BoardQuotaProviderTest/"

  BoardDataProviderResult --> BoardDataProvider

  BoardAveragePerRecordQueryTest --> BoardDataProviderResult
  BoardCrossObjectProviderTest --> BoardDataProviderResult
  BoardDataProvider --> BoardDataProviderResult
  BoardDataProviderCurrencyTest --> BoardDataProviderResult
  BoardDataProviderRequest --> BoardDataProviderResult
  BoardDataProviderRows --> BoardDataProviderResult
  BoardDataProviderRowsTest --> BoardDataProviderResult
  BoardDataProviders --> BoardDataProviderResult
  BoardDataProvidersTest --> BoardDataProviderResult
  BoardMeasureConditionTest --> BoardDataProviderResult
  BoardQuotaProvider --> BoardDataProviderResult
  BoardQuotaProviderTest --> BoardDataProviderResult

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
linkStyle 1,2,3,4,5,6,7,8,9,10,11,12 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * What a Data provider returns (see `BoardDataProvider`): partial buckets, which filters it applied or ignored, and
 * the Measures it can't supply. Never rows.
 */
global inherited sharing class BoardDataProviderResult {
    /** Partial buckets; buckets with the same Panel, category and series value merge. */
    global List<Bucket> buckets = new List<Bucket>();
    /** True to merge `buckets` into the standard query's buckets; false (default) replaces the standard query. */
    global Boolean includeStandardResult = false;
    /** Filter ids the provider applied (shown as applied on the Widget). */
    global List<String> appliedFilterIds = new List<String>();
    /** Filter ids the provider ignored (shown as ignored on the Widget). */
    global List<String> ignoredFilterIds = new List<String>();
    /** Rejected Measures: index to reason. */
    public Map<Integer, String> rejectedMeasures = new Map<Integer, String>();

    global BoardDataProviderResult() {
    }

    /** Rejects Measure `measureIndex` (e.g. a `COUNT_DISTINCT` it can't merge): the Widget shows a config error. */
    global void rejectMeasure(Integer measureIndex, String reason) {
        rejectedMeasures.put(measureIndex, reason);
    }

    /**
     * One group: its category and series keys (the engine's keys: record Id, picklist API value, date bucket key such
     * as `2026-03`; null for "(Blank)" and on a Metric widget) and labels, its Panel key and label with Small
     * multiples (`request.panelField`; null without), and one partial per Measure.
     */
    global class Bucket {
        global String panelValue;
        global String panelLabel;
        global String categoryValue;
        global String categoryLabel;
        global String seriesValue;
        global String seriesLabel;
        /** One partial per request Measure, in Measure order. */
        global List<Partial> measures = new List<Partial>();

        global Bucket() {
        }

        global Bucket(String categoryValue, String categoryLabel, String seriesValue, String seriesLabel) {
            this.categoryValue = categoryValue;
            this.categoryLabel = categoryLabel;
            this.seriesValue = seriesValue;
            this.seriesLabel = seriesLabel;
        }
    }

    /**
     * One Measure in one bucket: sum, count, min and max of its values (corporate currency for amounts). `count` is
     * the number of rows for `COUNT`, else of non-null values; `AVG` is the merged `sum / count`. For Average per
     * record (`AVG_PER`) each value is one record's value: `count` counts records, `sum` adds their values.
     */
    global class Partial {
        global Decimal sum = 0;
        global Integer count = 0;
        global Decimal min;
        global Decimal max;

        global Partial() {
        }

        global Partial(Decimal sum, Integer count, Decimal min, Decimal max) {
            this.sum = sum;
            this.count = count;
            this.min = min;
            this.max = max;
        }
    }
}
```

## Fields
### `buckets`

Partial buckets; buckets with the same Panel, category and series value merge.

#### Signature
```apex
global buckets
```

#### Type
List<Bucket>

---

### `includeStandardResult`

True to merge `buckets` into the standard query&#x27;s buckets; false (default) replaces the standard query.

#### Signature
```apex
global includeStandardResult
```

#### Type
Boolean

---

### `appliedFilterIds`

Filter ids the provider applied (shown as applied on the Widget).

#### Signature
```apex
global appliedFilterIds
```

#### Type
List<String>

---

### `ignoredFilterIds`

Filter ids the provider ignored (shown as ignored on the Widget).

#### Signature
```apex
global ignoredFilterIds
```

#### Type
List<String>

---

### `rejectedMeasures`

Rejected Measures: index to reason.

#### Signature
```apex
public rejectedMeasures
```

#### Type
Map<Integer,String>

## Constructors
### `BoardDataProviderResult()`

#### Signature
```apex
global BoardDataProviderResult()
```

## Methods
### `rejectMeasure(measureIndex, reason)`

Rejects Measure `measureIndex` (e.g. a `COUNT_DISTINCT` it can&#x27;t merge): the Widget shows a config error.

#### Signature
```apex
global void rejectMeasure(Integer measureIndex, String reason)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| measureIndex | Integer |  |
| reason | String |  |

#### Return Type
**void**

## Classes
### Bucket Class

One group: its category and series keys (the engine&#x27;s keys: record Id, picklist API value, date bucket key such 
as `2026-03` ; null for &quot;(Blank)&quot; and on a Metric widget) and labels, its Panel key and label with Small 
multiples ( `request.panelField` ; null without), and one partial per Measure.

#### Fields
##### `panelValue`

###### Signature
```apex
global panelValue
```

###### Type
String

---

##### `panelLabel`

###### Signature
```apex
global panelLabel
```

###### Type
String

---

##### `categoryValue`

###### Signature
```apex
global categoryValue
```

###### Type
String

---

##### `categoryLabel`

###### Signature
```apex
global categoryLabel
```

###### Type
String

---

##### `seriesValue`

###### Signature
```apex
global seriesValue
```

###### Type
String

---

##### `seriesLabel`

###### Signature
```apex
global seriesLabel
```

###### Type
String

---

##### `measures`

One partial per request Measure, in Measure order.

###### Signature
```apex
global measures
```

###### Type
List<Partial>

#### Constructors
##### `Bucket()`

###### Signature
```apex
global Bucket()
```

---

##### `Bucket(categoryValue, categoryLabel, seriesValue, seriesLabel)`

###### Signature
```apex
global Bucket(String categoryValue, String categoryLabel, String seriesValue, String seriesLabel)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| categoryValue | String |  |
| categoryLabel | String |  |
| seriesValue | String |  |
| seriesLabel | String |  |

### Partial Class

One Measure in one bucket: sum, count, min and max of its values (corporate currency for amounts). `count` is 
the number of rows for `COUNT` , else of non-null values; `AVG` is the merged `sum / count` . For Average per 
record ( `AVG_PER` ) each value is one record&#x27;s value: `count` counts records, `sum` adds their values.

#### Fields
##### `sum`

###### Signature
```apex
global sum
```

###### Type
Decimal

---

##### `count`

###### Signature
```apex
global count
```

###### Type
Integer

---

##### `min`

###### Signature
```apex
global min
```

###### Type
Decimal

---

##### `max`

###### Signature
```apex
global max
```

###### Type
Decimal

#### Constructors
##### `Partial()`

###### Signature
```apex
global Partial()
```

---

##### `Partial(sum, count, min, max)`

###### Signature
```apex
global Partial(Decimal sum, Integer count, Decimal min, Decimal max)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| sum | Decimal |  |
| count | Integer |  |
| min | Decimal |  |
| max | Decimal |  |