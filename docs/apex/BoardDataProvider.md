<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardDataProvider Interface

Data provider: an Apex class an Admin names in a Metric or Chart Widget config ( `dataProvider` ) to supply that 
Widget&#x27;s aggregate results in place of the standard query. 
 
The engine calls `provide` once per run with the structured request (object, Filter context after Filter bindings, 
Base filters, Record context, Measure conditions, group / series / panel fields, Measures). The provider returns 
partial buckets (keys, labels, and `{ sum, count, min, max }` per Measure), never rows; the engine merges them by key, 
with the standard query&#x27;s own buckets when `includeStandardResult` is set, then sorts and caps them like any Widget. 
 `request.runStandardQuery()` runs the standard query for a request so a provider can add to it; 
 `BoardDataProviderRows` gives virtual rows the engine&#x27;s keys and labels (Bucket fields, date buckets, reference 
labels) and evaluates conditions against them. 
 
Currency: return amounts ( `sum` , `min` , `max` of SUM / AVG / MIN / MAX Measures on currency fields) in the org&#x27;s 
corporate currency, like `runStandardQuery` does. The engine converts them to the Board&#x27;s Display currency 
( `request.displayCurrency` ) and returns its ISO code, as for any aggregate; counts are never converted. 
 
Implementing classes need a public no-argument constructor.

## Class Diagram

```mermaid
graph LR
  BoardDataProvider["BoardDataProvider"]:::mainApexClass
  click BoardDataProvider "../BoardDataProvider/"
  BoardDataProviderRequest["BoardDataProviderRequest"]:::apexClass
  click BoardDataProviderRequest "../BoardDataProviderRequest/"
  BoardDataProviderResult["BoardDataProviderResult"]:::apexClass
  click BoardDataProviderResult "../BoardDataProviderResult/"
  BoardDataProviderRows["BoardDataProviderRows"]:::apexClass
  click BoardDataProviderRows "../BoardDataProviderRows/"
  BoardAveragePerRecordQueryTest["BoardAveragePerRecordQueryTest"]:::apexTestClass
  click BoardAveragePerRecordQueryTest "../BoardAveragePerRecordQueryTest/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCrossObjectMeasures["BoardCrossObjectMeasures"]:::apexClass
  click BoardCrossObjectMeasures "../BoardCrossObjectMeasures/"
  BoardCrossObjectProviderTest["BoardCrossObjectProviderTest"]:::apexTestClass
  click BoardCrossObjectProviderTest "../BoardCrossObjectProviderTest/"
  BoardDataProviderCurrencyTest["BoardDataProviderCurrencyTest"]:::apexTestClass
  click BoardDataProviderCurrencyTest "../BoardDataProviderCurrencyTest/"
  BoardDataProviderRowsTest["BoardDataProviderRowsTest"]:::apexTestClass
  click BoardDataProviderRowsTest "../BoardDataProviderRowsTest/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardDataProvidersTest["BoardDataProvidersTest"]:::apexTestClass
  click BoardDataProvidersTest "../BoardDataProvidersTest/"
  BoardMeasureConditionTest["BoardMeasureConditionTest"]:::apexTestClass
  click BoardMeasureConditionTest "../BoardMeasureConditionTest/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardQuotaProvider["BoardQuotaProvider"]:::apexClass
  click BoardQuotaProvider "../BoardQuotaProvider/"
  BoardQuotaProviderTest["BoardQuotaProviderTest"]:::apexTestClass
  click BoardQuotaProviderTest "../BoardQuotaProviderTest/"

  BoardDataProvider --> BoardDataProviderRequest
  BoardDataProvider --> BoardDataProviderResult
  BoardDataProvider --> BoardDataProviderRows

  BoardAveragePerRecordQueryTest --> BoardDataProvider
  BoardChartQuery --> BoardDataProvider
  BoardCrossObjectMeasures --> BoardDataProvider
  BoardCrossObjectProviderTest --> BoardDataProvider
  BoardDataProviderCurrencyTest --> BoardDataProvider
  BoardDataProviderRequest --> BoardDataProvider
  BoardDataProviderResult --> BoardDataProvider
  BoardDataProviderRows --> BoardDataProvider
  BoardDataProviderRowsTest --> BoardDataProvider
  BoardDataProviders --> BoardDataProvider
  BoardDataProvidersTest --> BoardDataProvider
  BoardMeasureConditionTest --> BoardDataProvider
  BoardQueryService --> BoardDataProvider
  BoardQuotaProvider --> BoardDataProvider
  BoardQuotaProviderTest --> BoardDataProvider

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4,5,6,7,8,9,10,11,12,13,14,15,16,17 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Data provider: an Apex class an Admin names in a Metric or Chart Widget config (`dataProvider`) to supply that
 * Widget's aggregate results in place of the standard query.
 *
 * The engine calls `provide` once per run with the structured request (object, Filter context after Filter bindings,
 * Base filters, Record context, Measure conditions, group / series / panel fields, Measures). The provider returns
 * partial buckets (keys, labels, and `{ sum, count, min, max }` per Measure), never rows; the engine merges them by key,
 * with the standard query's own buckets when `includeStandardResult` is set, then sorts and caps them like any Widget.
 * `request.runStandardQuery()` runs the standard query for a request so a provider can add to it;
 * `BoardDataProviderRows` gives virtual rows the engine's keys and labels (Bucket fields, date buckets, reference
 * labels) and evaluates conditions against them.
 *
 * Currency: return amounts (`sum`, `min`, `max` of SUM / AVG / MIN / MAX Measures on currency fields) in the org's
 * corporate currency, like `runStandardQuery` does. The engine converts them to the Board's Display currency
 * (`request.displayCurrency`) and returns its ISO code, as for any aggregate; counts are never converted.
 *
 * Implementing classes need a public no-argument constructor.
 */
global interface BoardDataProvider {
    BoardDataProviderResult provide(BoardDataProviderRequest request);
}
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