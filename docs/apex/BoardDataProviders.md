<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardDataProviders Class

Data provider dispatch for Metric and Chart widgets whose request names a `dataProvider` class, and for a 
Cross-object measure naming one ( `scanCrossObject` , called by `BoardCrossObjectMeasures` ). 
 
Resolves the class (a missing class, or one not implementing `BoardDataProvider` , is a `CONFIG_ERROR` ), compiles the 
Widget&#x27;s scope with `BoardQueryService.QueryScope` , hands the provider a `BoardDataProviderRequest` built from the 
scope&#x27;s condition tree, and merges the returned partial buckets (with the standard leg when the provider asks for 
it) into the grouped rows the Widget shapes. `COUNT_DISTINCT` Measures can&#x27;t merge and are rejected up front. 
 
Cursor tier hand-off: when the standard leg spans more rows than one SOQL aggregate reads, it opens the cursor tier 
like any Widget. The provider is still called once, on the first call; its buckets come back as one more partial 
chunk merged into that first response, and chunk continuations ( `fetchChartChunk` , `fetchAggregateChunk` ) never 
reach this class.

## Class Diagram

```mermaid
graph LR
  BoardDataProviders["BoardDataProviders"]:::mainApexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardBucketField["BoardBucketField"]:::apexClass
  click BoardBucketField "../BoardBucketField/"
  BoardChartEngine["BoardChartEngine"]:::apexClass
  click BoardChartEngine "../BoardChartEngine/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCondition["BoardCondition"]:::apexClass
  click BoardCondition "../BoardCondition/"
  BoardCrossObjectMeasures["BoardCrossObjectMeasures"]:::apexClass
  click BoardCrossObjectMeasures "../BoardCrossObjectMeasures/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardDataProvider["BoardDataProvider"]:::apexClass
  click BoardDataProvider "../BoardDataProvider/"
  BoardDataProviderRequest["BoardDataProviderRequest"]:::apexClass
  click BoardDataProviderRequest "../BoardDataProviderRequest/"
  BoardDataProviderResult["BoardDataProviderResult"]:::apexClass
  click BoardDataProviderResult "../BoardDataProviderResult/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardMetricQuery["BoardMetricQuery"]:::apexClass
  click BoardMetricQuery "../BoardMetricQuery/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardDataProvidersTest["BoardDataProvidersTest"]:::apexTestClass
  click BoardDataProvidersTest "../BoardDataProvidersTest/"
  BoardQuotaProvider["BoardQuotaProvider"]:::apexClass
  click BoardQuotaProvider "../BoardQuotaProvider/"
  BoardQuotaProviderTest["BoardQuotaProviderTest"]:::apexTestClass
  click BoardQuotaProviderTest "../BoardQuotaProviderTest/"

  BoardDataProviders --> BoardBucketField
  BoardDataProviders --> BoardChartEngine
  BoardDataProviders --> BoardChartQuery
  BoardDataProviders --> BoardCondition
  BoardDataProviders --> BoardCrossObjectMeasures
  BoardDataProviders --> BoardCurrencyConverter
  BoardDataProviders --> BoardDataProvider
  BoardDataProviders --> BoardDataProviderRequest
  BoardDataProviders --> BoardDataProviderResult
  BoardDataProviders --> BoardErrors
  BoardDataProviders --> BoardMetricQuery
  BoardDataProviders --> BoardQueryService

  BoardChartQuery --> BoardDataProviders
  BoardCrossObjectMeasures --> BoardDataProviders
  BoardDataProviderRequest --> BoardDataProviders
  BoardDataProvidersTest --> BoardDataProviders
  BoardQueryService --> BoardDataProviders
  BoardQuotaProvider --> BoardDataProviders
  BoardQuotaProviderTest --> BoardDataProviders

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3,4,5,6,7,8,9,10,11 stroke:#4C9F70,stroke-width:4px;
linkStyle 12,13,14,15,16,17,18 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Data provider dispatch for Metric and Chart widgets whose request names a `dataProvider` class, and for a
 * Cross-object measure naming one (`scanCrossObject`, called by `BoardCrossObjectMeasures`).
 *
 * Resolves the class (a missing class, or one not implementing `BoardDataProvider`, is a `CONFIG_ERROR`), compiles the
 * Widget's scope with `BoardQueryService.QueryScope`, hands the provider a `BoardDataProviderRequest` built from the
 * scope's condition tree, and merges the returned partial buckets (with the standard leg when the provider asks for
 * it) into the grouped rows the Widget shapes. `COUNT_DISTINCT` Measures can't merge and are rejected up front.
 *
 * Cursor tier hand-off: when the standard leg spans more rows than one SOQL aggregate reads, it opens the cursor tier
 * like any Widget. The provider is still called once, on the first call; its buckets come back as one more partial
 * chunk merged into that first response, and chunk continuations (`fetchChartChunk`, `fetchAggregateChunk`) never
 * reach this class.
 */
public with sharing class BoardDataProviders {
    private static final String CONFIG_KEY = 'dataProvider';
    private static final String RECORD_CONTEXT_TYPE = 'RECORD_CONTEXT';

    /** True when the Widget request names a Data provider. */
    public static Boolean isNamed(Map<String, Object> request) {
        return String.isNotBlank(BoardQueryService.getString(request, CONFIG_KEY));
    }

    /**
     * A Chart widget's grouped rows from its Data provider, unshaped (see `BoardChartQuery`). With Small multiples the
     * Panel field is one more grouping of the provider's buckets.
     */
    public static BoardChartQuery.ChartResult scanChart(Map<String, Object> request) {
        if (BoardChartQuery.hasPanelField(request)) {
            Boolean bucketGrouping =
                BoardBucketField.referencedId(BoardQueryService.getString(request, 'panelField')) != null ||
                BoardBucketField.referencedId(BoardQueryService.getString(request, 'groupByField')) != null ||
                BoardBucketField.referencedId(BoardQueryService.getString(request, 'stackByField')) != null;
            if (bucketGrouping) {
                throw configError(
                    'Small multiples with a Data provider cannot be grouped, split or panelled by a Bucket field yet.',
                    'panelField'
                );
            }
        }
        BoardQueryService.QueryScope scope = new BoardQueryService.QueryScope(request);
        return run(scope, request, 'chart', true, 0);
    }

    /**
     * One Cross-object measure's grouped partials from the Data provider it names: `request` is that Measure's leg
     * request (its source object, the category and panel mappings as grouping, Filter context after its Filter
     * bindings, the one Measure), `scope` compiled from it. Ungrouped (no `groupByField`) on a Metric widget. The
     * standard leg (`includeStandardResult`) never opens the cursor tier. `measureIndex` is the Measure's place in the
     * Widget, for error messages.
     */
    public static BoardChartQuery.ChartResult scanCrossObject(
        BoardQueryService.QueryScope scope,
        Map<String, Object> request,
        Integer measureIndex
    ) {
        String widgetType = String.isBlank(BoardQueryService.getString(request, 'groupByField')) ? 'metric' : 'chart';
        return run(scope, request, widgetType, false, measureIndex);
    }

    /** A Metric widget's value from its Data provider: its visible Measure merged over every bucket. */
    public static BoardQueryService.MetricResult queryMetric(Map<String, Object> request) {
        Integer visible = BoardMetricQuery.visibleMeasureIndex(request);
        Map<String, Object> chartRequest = metricAsChart(request);
        BoardQueryService.QueryScope scope = new BoardQueryService.QueryScope(chartRequest);
        BoardChartQuery.ChartResult merged = run(scope, chartRequest, 'metric', true, 0);
        String aggregateFunction = merged.aggregateFunctions[visible];
        BoardQueryService.MetricResult result = new BoardQueryService.MetricResult(aggregateFunction, scope);
        result.valueType = merged.valueTypes[visible];
        result.totalRows = merged.totalRows;
        result.appliedFilterIds = merged.appliedFilterIds;
        result.ignoredFilterIds = merged.ignoredFilterIds;
        BoardChartEngine.Partial total = new BoardChartEngine.Partial();
        for (BoardChartEngine.GroupedRow row : merged.accumulator.rows) {
            total.combine(row.partials[visible]);
        }
        if (merged.isComplete) {
            result.value = total.value(aggregateFunction);
            return result;
        }
        // First cursor chunk: the standard rows read so far plus the provider's partial, merged by the client.
        BoardChartEngine.Partial bucket = new BoardChartEngine.Partial();
        bucket.sum = total.sum;
        bucket.count = total.count;
        bucket.min = total.min;
        bucket.max = total.max;
        BoardQueryService.AggregateChunk chunk = new BoardQueryService.AggregateChunk();
        chunk.cursor = merged.cursor;
        chunk.offset = 0;
        chunk.nextOffset = merged.nextOffset;
        chunk.totalRows = merged.totalRows;
        chunk.isComplete = false;
        chunk.buckets = new List<BoardChartEngine.Partial>{ bucket };
        result.mode = merged.mode;
        result.isComplete = false;
        result.chunk = chunk;
        return result;
    }

    /** Engine helper behind `BoardDataProviderRequest.runStandardQuery`: the standard query's buckets for `query`. */
    public static List<BoardDataProviderResult.Bucket> standardBuckets(Map<String, Object> query) {
        return standardBuckets(query, null);
    }

    /**
     * `standardBuckets` with the queries and counts run by `executor` (e.g. system mode for the Quota provider; null
     * for USER_MODE). Never opens the cursor tier.
     */
    public static List<BoardDataProviderResult.Bucket> standardBuckets(
        Map<String, Object> query,
        BoardQueryService.QueryExecutor executor
    ) {
        Map<String, Object> request = query == null ? new Map<String, Object>() : query.clone();
        request.remove(CONFIG_KEY);
        if (!request.containsKey('measures')) {
            request = metricAsChart(request);
        }
        BoardQueryService.QueryScope scope = new BoardQueryService.QueryScope(request);
        scope.executor = executor;
        BoardChartQuery.ChartResult standard = BoardQueryService.scanPartials(scope, request, true);
        List<BoardDataProviderResult.Bucket> buckets = new List<BoardDataProviderResult.Bucket>();
        for (BoardChartEngine.GroupedRow row : standard.accumulator.rows) {
            BoardDataProviderResult.Bucket bucket = new BoardDataProviderResult.Bucket(
                row.categoryValue,
                row.categoryLabel,
                row.seriesValue,
                row.seriesLabel
            );
            bucket.panelValue = row.panelValue;
            bucket.panelLabel = row.panelLabel;
            for (BoardChartEngine.Partial partial : row.partials) {
                bucket.measures.add(
                    new BoardDataProviderResult.Partial(partial.sum, partial.count, partial.min, partial.max)
                );
            }
            buckets.add(bucket);
        }
        return buckets;
    }

    /**
     * Calls the provider once and merges its buckets (with the standard leg when asked; `allowCursor` lets that leg
     * open the cursor tier). `measureOffset` shifts Measure numbers in error messages (a Cross-object measure's leg).
     */
    private static BoardChartQuery.ChartResult run(
        BoardQueryService.QueryScope scope,
        Map<String, Object> request,
        String widgetType,
        Boolean allowCursor,
        Integer measureOffset
    ) {
        String className = BoardQueryService.getString(request, CONFIG_KEY).trim();
        BoardDataProvider provider = instantiate(className);
        // Header only (groups, Measures): validates the config, incl. unmergeable Measures, before the provider runs.
        BoardChartQuery.ChartResult result = BoardQueryService.scanPartials(scope, request, false);
        Integer measureCount = result.aggregateFunctions.size();

        BoardDataProviderResult supplied = provider.provide(buildRequest(scope, request, widgetType, result));
        if (supplied == null) {
            supplied = new BoardDataProviderResult();
        }
        for (Integer index : supplied.rejectedMeasures.keySet()) {
            String reason = supplied.rejectedMeasures.get(index);
            throw configError(
                'Data provider ' +
                    className +
                    ' can\'t supply Measure ' +
                    (index == null ? '?' : String.valueOf(index + measureOffset + 1)) +
                    (String.isBlank(reason) ? '.' : ': ' + reason),
                'measures'
            );
        }

        if (supplied.includeStandardResult == true) {
            // Above the single-query threshold this is the first cursor chunk; the provider buckets join it below.
            result = BoardQueryService.scanPartials(scope, request, true, allowCursor);
        }
        List<BoardDataProviderResult.Bucket> buckets = supplied.buckets == null
            ? new List<BoardDataProviderResult.Bucket>()
            : supplied.buckets;
        for (BoardDataProviderResult.Bucket bucket : buckets) {
            if (bucket == null) {
                continue;
            }
            if (bucket.measures == null || bucket.measures.size() != measureCount) {
                throw configError(
                    'Data provider ' +
                        className +
                        ' returned a bucket without one value per Measure (' +
                        measureCount +
                        ' expected).',
                    'measures'
                );
            }
            List<BoardChartEngine.Partial> partials = new List<BoardChartEngine.Partial>();
            for (BoardDataProviderResult.Partial supplier : bucket.measures) {
                BoardChartEngine.Partial partial = new BoardChartEngine.Partial();
                if (supplier != null) {
                    partial.sum = supplier.sum == null ? 0 : supplier.sum;
                    partial.count = supplier.count == null ? 0 : supplier.count;
                    partial.min = supplier.min;
                    partial.max = supplier.max;
                }
                partials.add(partial);
            }
            result.accumulator.addPartials(
                bucket.panelValue,
                bucket.panelLabel,
                bucket.categoryValue,
                bucket.categoryLabel,
                bucket.seriesValue,
                bucket.seriesLabel,
                partials
            );
        }
        reportFilters(result, supplied);
        return result;
    }

    /** The provider's applied / ignored filter ids override the scope's own classification of those ids. */
    private static void reportFilters(BoardChartQuery.ChartResult result, BoardDataProviderResult supplied) {
        Set<String> providerApplied = new Set<String>(
            supplied.appliedFilterIds == null ? new List<String>() : supplied.appliedFilterIds
        );
        Set<String> providerIgnored = new Set<String>(
            supplied.ignoredFilterIds == null ? new List<String>() : supplied.ignoredFilterIds
        );
        List<String> applied = new List<String>();
        List<String> ignored = new List<String>();
        List<String> candidates = new List<String>();
        candidates.addAll(result.appliedFilterIds);
        candidates.addAll(result.ignoredFilterIds);
        candidates.addAll(providerApplied);
        candidates.addAll(providerIgnored);
        Set<String> scopeApplied = new Set<String>(result.appliedFilterIds);
        Set<String> seen = new Set<String>();
        for (String filterId : candidates) {
            if (!seen.add(filterId)) {
                continue;
            }
            Boolean isApplied = providerIgnored.contains(filterId)
                ? false
                : providerApplied.contains(filterId) || scopeApplied.contains(filterId);
            if (isApplied) {
                applied.add(filterId);
            } else {
                ignored.add(filterId);
            }
        }
        result.appliedFilterIds = applied;
        result.ignoredFilterIds = ignored;
    }

    private static BoardDataProvider instantiate(String className) {
        Type providerType;
        try {
            providerType = Type.forName(className);
        } catch (Exception invalidName) {
            providerType = null;
        }
        if (providerType == null) {
            throw configError('Data provider class not found: ' + className + '.', CONFIG_KEY);
        }
        Object instance;
        try {
            instance = providerType.newInstance();
        } catch (Exception notConstructible) {
            instance = null;
        }
        if (!(instance instanceof BoardDataProvider)) {
            throw configError(
                'Data provider class ' +
                    className +
                    ' must implement BoardDataProvider and have a public no-argument constructor.',
                CONFIG_KEY
            );
        }
        return (BoardDataProvider) instance;
    }

    private static BoardDataProviderRequest buildRequest(
        BoardQueryService.QueryScope scope,
        Map<String, Object> request,
        String widgetType,
        BoardChartQuery.ChartResult header
    ) {
        BoardDataProviderRequest providerRequest = new BoardDataProviderRequest();
        providerRequest.widgetType = widgetType;
        providerRequest.objectApiName = scope.objectDescribe.getName();
        providerRequest.groupByField = header.groupBy == null ? null : header.groupBy.fieldPath;
        providerRequest.dateGranularity = header.groupBy == null ? null : header.groupBy.dateGranularity;
        providerRequest.seriesField = header.stackBy == null ? null : header.stackBy.fieldPath;
        providerRequest.panelField = header.panelBy == null ? null : header.panelBy.fieldPath;
        providerRequest.panelDateGranularity = header.panelBy == null ? null : header.panelBy.dateGranularity;
        providerRequest.query = (Map<String, Object>) JSON.deserializeUntyped(JSON.serialize(request));
        providerRequest.displayCurrency = BoardCurrencyConverter.forRequest().displayIsoCode(request);

        Map<String, String> filterTypes = new Map<String, String>();
        for (Object rawFilter : BoardQueryService.getList(request, 'filters')) {
            Map<String, Object> filter = BoardQueryService.asMap(rawFilter);
            String filterType = BoardQueryService.getString(filter, 'type');
            filterTypes.put(
                BoardQueryService.getString(filter, 'filterId'),
                filterType == null ? '' : filterType.toUpperCase()
            );
        }
        for (BoardCondition.Node node : scope.conditions.children) {
            String filterId = firstFilterId(node);
            BoardDataProviderRequest.Condition condition = toCondition(node);
            if (!filterTypes.containsKey(filterId)) {
                providerRequest.baseFilters.add(condition);
            } else if (filterTypes.get(filterId) == RECORD_CONTEXT_TYPE) {
                providerRequest.recordContext.add(condition);
            } else {
                providerRequest.filters.add(condition);
            }
        }

        List<Object> rawMeasures = BoardQueryService.getList(request, 'measures');
        for (Integer i = 0; i < header.aggregateFunctions.size(); i++) {
            Map<String, Object> rawMeasure = i < rawMeasures.size()
                ? BoardQueryService.asMap(rawMeasures[i])
                : new Map<String, Object>();
            BoardDataProviderRequest.Measure measure = new BoardDataProviderRequest.Measure();
            measure.index = i;
            measure.aggregateFunction = header.aggregateFunctions[i];
            measure.valueFieldApiName = measure.aggregateFunction == 'COUNT'
                ? null
                : BoardQueryService.getString(rawMeasure, 'valueFieldApiName');
            measure.label = BoardQueryService.getString(rawMeasure, 'label');
            BoardCondition.Node condition = scope.measureConditionNode(rawMeasure.get('condition'));
            measure.condition = condition == null ? null : toCondition(condition);
            providerRequest.measures.add(measure);
        }
        return providerRequest;
    }

    /** The filter id of a scope node: its first condition's (a group's conditions share one filter or Base filter). */
    private static String firstFilterId(BoardCondition.Node node) {
        if (node instanceof BoardCondition.Predicate) {
            return ((BoardCondition.Predicate) node).filterId;
        }
        if (node instanceof BoardBucketField.Selection) {
            return ((BoardBucketField.Selection) node).filterId;
        }
        for (BoardCondition.Node child : ((BoardCondition.Junction) node).children) {
            String filterId = firstFilterId(child);
            if (filterId != null) {
                return filterId;
            }
        }
        return null;
    }

    private static BoardDataProviderRequest.Condition toCondition(BoardCondition.Node node) {
        BoardDataProviderRequest.Condition condition = new BoardDataProviderRequest.Condition();
        if (node instanceof BoardCondition.Predicate) {
            BoardCondition.Predicate predicate = (BoardCondition.Predicate) node;
            condition.filterId = predicate.filterId;
            condition.path = predicate.path;
            condition.operator = predicate.operator;
            condition.values = new List<Object>(predicate.values);
            return condition;
        }
        if (node instanceof BoardBucketField.Selection) {
            // A Bucket filter: `bucket:<id> IN (selected labels)`.
            BoardBucketField.Selection selection = (BoardBucketField.Selection) node;
            condition.filterId = selection.filterId;
            condition.path = BoardBucketField.REFERENCE_PREFIX + selection.bucketField.id;
            condition.operator = 'IN';
            condition.values = new List<Object>();
            for (String label : selection.labels()) {
                condition.values.add(label);
            }
            return condition;
        }
        BoardCondition.Junction junction = (BoardCondition.Junction) node;
        condition.logic = junction.logic;
        condition.filterId = firstFilterId(junction);
        for (BoardCondition.Node child : junction.children) {
            condition.children.add(toCondition(child));
        }
        return condition;
    }

    /** A Metric request as a one-Measure, ungrouped Chart request (`measures` kept when the Widget sends them). */
    private static Map<String, Object> metricAsChart(Map<String, Object> request) {
        Map<String, Object> chartRequest = request.clone();
        if (!chartRequest.containsKey('measures')) {
            chartRequest.put(
                'measures',
                new List<Object>{
                    new Map<String, Object>{
                        'aggregateFunction' => request.get('aggregateFunction'),
                        'valueFieldApiName' => request.get('valueFieldApiName')
                    }
                }
            );
        }
        chartRequest.remove('groupByField');
        chartRequest.remove('stackByField');
        return chartRequest;
    }

    private static BoardErrors.BoardException configError(String message, String fieldPath) {
        return BoardErrors.error(BoardErrors.CONFIG_ERROR, message, null, fieldPath);
    }
}
```

## Fields
### `CONFIG_KEY`

#### Signature
```apex
private static final CONFIG_KEY
```

#### Type
String

---

### `RECORD_CONTEXT_TYPE`

#### Signature
```apex
private static final RECORD_CONTEXT_TYPE
```

#### Type
String

## Methods
### `isNamed(request)`

True when the Widget request names a Data provider.

#### Signature
```apex
public static Boolean isNamed(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**Boolean**

---

### `scanChart(request)`

A Chart widget&#x27;s grouped rows from its Data provider, unshaped (see `BoardChartQuery` ). With Small multiples the 
Panel field is one more grouping of the provider&#x27;s buckets.

#### Signature
```apex
public static BoardChartQuery.ChartResult scanChart(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**BoardChartQuery.ChartResult**

---

### `scanCrossObject(scope, request, measureIndex)`

One Cross-object measure&#x27;s grouped partials from the Data provider it names: `request` is that Measure&#x27;s leg 
request (its source object, the category and panel mappings as grouping, Filter context after its Filter 
bindings, the one Measure), `scope` compiled from it. Ungrouped (no `groupByField` ) on a Metric widget. The 
standard leg ( `includeStandardResult` ) never opens the cursor tier. `measureIndex` is the Measure&#x27;s place in the 
Widget, for error messages.

#### Signature
```apex
public static BoardChartQuery.ChartResult scanCrossObject(BoardQueryService.QueryScope scope, Map<String,Object> request, Integer measureIndex)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| scope | BoardQueryService.QueryScope |  |
| request | Map<String,Object> |  |
| measureIndex | Integer |  |

#### Return Type
**BoardChartQuery.ChartResult**

---

### `queryMetric(request)`

A Metric widget&#x27;s value from its Data provider: its visible Measure merged over every bucket.

#### Signature
```apex
public static BoardQueryService.MetricResult queryMetric(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**BoardQueryService.MetricResult**

---

### `standardBuckets(query)`

Engine helper behind `BoardDataProviderRequest.runStandardQuery` : the standard query&#x27;s buckets for `query` .

#### Signature
```apex
public static List<BoardDataProviderResult.Bucket> standardBuckets(Map<String,Object> query)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| query | Map<String,Object> |  |

#### Return Type
**List<BoardDataProviderResult.Bucket>**

---

### `standardBuckets(query, executor)`

`standardBuckets` with the queries and counts run by `executor` (e.g. system mode for the Quota provider; null 
for USER_MODE). Never opens the cursor tier.

#### Signature
```apex
public static List<BoardDataProviderResult.Bucket> standardBuckets(Map<String,Object> query, BoardQueryService.QueryExecutor executor)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| query | Map<String,Object> |  |
| executor | BoardQueryService.QueryExecutor |  |

#### Return Type
**List<BoardDataProviderResult.Bucket>**

---

### `run(scope, request, widgetType, allowCursor, measureOffset)`

Calls the provider once and merges its buckets (with the standard leg when asked; `allowCursor` lets that leg 
open the cursor tier). `measureOffset` shifts Measure numbers in error messages (a Cross-object measure&#x27;s leg).

#### Signature
```apex
private static BoardChartQuery.ChartResult run(BoardQueryService.QueryScope scope, Map<String,Object> request, String widgetType, Boolean allowCursor, Integer measureOffset)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| scope | BoardQueryService.QueryScope |  |
| request | Map<String,Object> |  |
| widgetType | String |  |
| allowCursor | Boolean |  |
| measureOffset | Integer |  |

#### Return Type
**BoardChartQuery.ChartResult**

---

### `reportFilters(result, supplied)`

The provider&#x27;s applied / ignored filter ids override the scope&#x27;s own classification of those ids.

#### Signature
```apex
private static void reportFilters(BoardChartQuery.ChartResult result, BoardDataProviderResult supplied)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| result | BoardChartQuery.ChartResult |  |
| supplied | [BoardDataProviderResult](BoardDataProviderResult.md) |  |

#### Return Type
**void**

---

### `instantiate(className)`

#### Signature
```apex
private static BoardDataProvider instantiate(String className)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| className | String |  |

#### Return Type
**[BoardDataProvider](BoardDataProvider.md)**

---

### `buildRequest(scope, request, widgetType, header)`

#### Signature
```apex
private static BoardDataProviderRequest buildRequest(BoardQueryService.QueryScope scope, Map<String,Object> request, String widgetType, BoardChartQuery.ChartResult header)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| scope | BoardQueryService.QueryScope |  |
| request | Map<String,Object> |  |
| widgetType | String |  |
| header | BoardChartQuery.ChartResult |  |

#### Return Type
**[BoardDataProviderRequest](BoardDataProviderRequest.md)**

---

### `firstFilterId(node)`

The filter id of a scope node: its first condition&#x27;s (a group&#x27;s conditions share one filter or Base filter).

#### Signature
```apex
private static String firstFilterId(BoardCondition.Node node)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| node | BoardCondition.Node |  |

#### Return Type
**String**

---

### `toCondition(node)`

#### Signature
```apex
private static BoardDataProviderRequest.Condition toCondition(BoardCondition.Node node)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| node | BoardCondition.Node |  |

#### Return Type
**BoardDataProviderRequest.Condition**

---

### `metricAsChart(request)`

A Metric request as a one-Measure, ungrouped Chart request ( `measures` kept when the Widget sends them).

#### Signature
```apex
private static Map<String,Object> metricAsChart(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**Map<String,Object>**

---

### `configError(message, fieldPath)`

#### Signature
```apex
private static BoardErrors.BoardException configError(String message, String fieldPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| message | String |  |
| fieldPath | String |  |

#### Return Type
**BoardErrors.BoardException**