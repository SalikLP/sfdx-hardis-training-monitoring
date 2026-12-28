<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardAveragePerRecord Class

Average per record ( `aggregateFunction: 'AVG_PER'` ): pure, in memory (no SOQL, no describes). 
 
A Measure `{ aggregateFunction: 'AVG_PER', perField, inner, valueFieldApiName }` averages one value per record of 
its per-record lookup `perField` (e.g. `OpportunityId` on Opportunity Product) instead of one per row, so line items 
don&#x27;t skew the average. Each record&#x27;s value is taken with `inner` : `SUM` (default) adds up its rows (deal size), 
 `ONCE` counts a value repeated on every row once (the `MAX` of its rows; days to close). Records whose value is null, 
and rows without a record, are skipped like a normal average. 
 
SOQL tier: the query groups by category (+ series) + `perField` with `innerExpression` , and each returned row is one 
record&#x27;s value, averaged per category in Apex ( `BoardChartEngine.Accumulator` with `AVG_PER` partials). Cursor tier: 
the cursor is ordered by `perField` , `RecordFold` folds a chunk&#x27;s rows into one value per record and category, and 
 `completeRecords` ends every chunk before the rows of its last record, which the next chunk re-reads, so each 
record&#x27;s rows are folded in one chunk and the running state stays a plain `{ sum, count }` per category.

## Class Diagram

```mermaid
graph LR
  BoardAveragePerRecord["BoardAveragePerRecord"]:::mainApexClass
  click BoardAveragePerRecord "../BoardAveragePerRecord/"
  BoardChartEngine["BoardChartEngine"]:::apexClass
  click BoardChartEngine "../BoardChartEngine/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardAveragePerRecordQueryTest["BoardAveragePerRecordQueryTest"]:::apexTestClass
  click BoardAveragePerRecordQueryTest "../BoardAveragePerRecordQueryTest/"
  BoardAveragePerRecordTest["BoardAveragePerRecordTest"]:::apexTestClass
  click BoardAveragePerRecordTest "../BoardAveragePerRecordTest/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardMeasureGroups["BoardMeasureGroups"]:::apexClass
  click BoardMeasureGroups "../BoardMeasureGroups/"

  BoardAveragePerRecord --> BoardChartEngine
  BoardAveragePerRecord --> BoardErrors
  BoardAveragePerRecord --> BoardQueryService

  BoardAveragePerRecordQueryTest --> BoardAveragePerRecord
  BoardAveragePerRecordTest --> BoardAveragePerRecord
  BoardChartEngine --> BoardAveragePerRecord
  BoardChartQuery --> BoardAveragePerRecord
  BoardCurrencyConverter --> BoardAveragePerRecord
  BoardMeasureGroups --> BoardAveragePerRecord
  BoardQueryService --> BoardAveragePerRecord

  BoardChartEngine --> BoardErrors
  BoardChartEngine --> BoardQueryService
  BoardQueryService --> BoardChartEngine
  BoardQueryService --> BoardChartQuery
  BoardQueryService --> BoardCurrencyConverter
  BoardQueryService --> BoardErrors
  BoardQueryService --> BoardMeasureGroups
  BoardAveragePerRecordQueryTest --> BoardChartEngine
  BoardAveragePerRecordQueryTest --> BoardChartQuery
  BoardAveragePerRecordQueryTest --> BoardQueryService
  BoardAveragePerRecordTest --> BoardChartEngine
  BoardAveragePerRecordTest --> BoardErrors
  BoardAveragePerRecordTest --> BoardMeasureGroups
  BoardChartQuery --> BoardChartEngine
  BoardChartQuery --> BoardCurrencyConverter
  BoardChartQuery --> BoardErrors
  BoardChartQuery --> BoardQueryService
  BoardCurrencyConverter --> BoardChartEngine
  BoardCurrencyConverter --> BoardChartQuery
  BoardCurrencyConverter --> BoardErrors
  BoardCurrencyConverter --> BoardQueryService
  BoardMeasureGroups --> BoardChartEngine
  BoardMeasureGroups --> BoardQueryService

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4,5,6,7,8,9 stroke:#FF8C00,stroke-width:2px;
linkStyle 10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Average per record (`aggregateFunction: 'AVG_PER'`): pure, in memory (no SOQL, no describes).
 *
 * A Measure `{ aggregateFunction: 'AVG_PER', perField, inner, valueFieldApiName }` averages one value per record of
 * its per-record lookup `perField` (e.g. `OpportunityId` on Opportunity Product) instead of one per row, so line items
 * don't skew the average. Each record's value is taken with `inner`: `SUM` (default) adds up its rows (deal size),
 * `ONCE` counts a value repeated on every row once (the `MAX` of its rows; days to close). Records whose value is null,
 * and rows without a record, are skipped like a normal average.
 *
 * SOQL tier: the query groups by category (+ series) + `perField` with `innerExpression`, and each returned row is one
 * record's value, averaged per category in Apex (`BoardChartEngine.Accumulator` with `AVG_PER` partials). Cursor tier:
 * the cursor is ordered by `perField`, `RecordFold` folds a chunk's rows into one value per record and category, and
 * `completeRecords` ends every chunk before the rows of its last record, which the next chunk re-reads, so each
 * record's rows are folded in one chunk and the running state stays a plain `{ sum, count }` per category.
 */
public with sharing class BoardAveragePerRecord {
    public static final String AGGREGATE_FUNCTION = 'AVG_PER';
    /** Each record's value is the sum of its rows. */
    public static final String INNER_SUM = 'SUM';
    /** Each record's value is repeated on every row: counted once (the largest of its rows). */
    public static final String INNER_ONCE = 'ONCE';
    private static final Set<String> INNER_MODES = new Set<String>{ INNER_SUM, INNER_ONCE };

    /** True for an Average per record Measure. */
    public static Boolean isPerRecord(Object rawMeasure) {
        if (!(rawMeasure instanceof Map<String, Object>)) {
            return false;
        }
        Object aggregateFunction = ((Map<String, Object>) rawMeasure).get('aggregateFunction');
        return aggregateFunction != null &&
            String.valueOf(aggregateFunction).trim().toUpperCase() == AGGREGATE_FUNCTION;
    }

    /** The Measure's per-record lookup path, trimmed; null when blank. */
    public static String perFieldOf(Object rawMeasure) {
        if (!(rawMeasure instanceof Map<String, Object>)) {
            return null;
        }
        Object perField = ((Map<String, Object>) rawMeasure).get('perField');
        return perField == null || String.isBlank(String.valueOf(perField)) ? null : String.valueOf(perField).trim();
    }

    /** The per-record lookup path of Measure `index` (0-based); a blank one is a config error. */
    public static String requirePerField(Object rawMeasure, Integer index) {
        String perField = perFieldOf(rawMeasure);
        if (perField == null) {
            throw configError(
                'Measure ' +
                    (index + 1) +
                    ': Average per record needs a per-record field (a lookup, e.g. OpportunityId).'
            );
        }
        return perField;
    }

    /** How Measure `index` takes each record's value: `SUM` (default) or `ONCE`; anything else is a config error. */
    public static String innerOf(Object rawMeasure, Integer index) {
        Object raw = rawMeasure instanceof Map<String, Object> ? ((Map<String, Object>) rawMeasure).get('inner') : null;
        if (raw == null || String.isBlank(String.valueOf(raw))) {
            return INNER_SUM;
        }
        String innerMode = String.valueOf(raw).trim().toUpperCase();
        if (!INNER_MODES.contains(innerMode)) {
            throw configError(
                'Measure ' + (index + 1) + ': each record\'s value must be taken as SUM or ONCE, not ' + raw + '.'
            );
        }
        return innerMode;
    }

    /**
     * Measure grouping key suffix: Average per record Measures query per record of their `perField`, so they never
     * share a query with plain Measures, and share one only with Measures of the same per-record field.
     */
    public static String groupKeySuffix(Object rawMeasure) {
        if (!isPerRecord(rawMeasure)) {
            return '';
        }
        String perField = perFieldOf(rawMeasure);
        return '|perRecord:' + (perField == null ? '' : perField.toLowerCase());
    }

    /** The `SOQL` aggregate giving one record's value: `SUM(path)`, or `MAX(path)` for `ONCE`. */
    public static String innerExpression(String innerMode, String valuePath) {
        return (innerMode == INNER_ONCE ? 'MAX(' : 'SUM(') + valuePath + ')';
    }

    /**
     * How many leading rows of a cursor chunk (ordered by the per-record field, one record key per row) to read now:
     * every row on the last chunk, else up to the first row of the chunk's last record, which the next chunk re-reads.
     * Rows without a record are never held back. A record spanning a whole chunk can't be folded: `LIMIT_EXCEEDED`.
     */
    public static Integer completeRecords(List<Object> recordKeys, Boolean isLastChunk) {
        Integer size = recordKeys.size();
        if (isLastChunk || size == 0 || recordKeys[size - 1] == null) {
            return size;
        }
        String last = String.valueOf(recordKeys[size - 1]);
        Integer endIndex = size;
        while (
            endIndex > 0 &&
            recordKeys[endIndex - 1] != null &&
            String.valueOf(recordKeys[endIndex - 1]).equals(last)
        ) {
            endIndex--;
        }
        if (endIndex == 0) {
            throw BoardErrors.error(
                BoardErrors.LIMIT_EXCEEDED,
                'One record has too many rows to average per record. Narrow the Date Range or add filters to view results.',
                null,
                null
            );
        }
        return endIndex;
    }

    /**
     * Folds cursor rows into one value per record, category and series for every Average per record Measure (`inners`:
     * one per Widget Measure, null for the other Measures, which are not folded).
     */
    public class RecordFold {
        private List<String> inners;
        private List<FoldedRecord> folded = new List<FoldedRecord>();
        private Map<String, FoldedRecord> index = new Map<String, FoldedRecord>();

        public RecordFold(List<String> inners) {
            this.inners = inners;
        }

        /** One row of record `recordKey` (null: no record, skipped): its value per Widget Measure. */
        public void add(
            String categoryValue,
            String categoryLabel,
            String seriesValue,
            String seriesLabel,
            Object recordKey,
            List<Object> rowValues
        ) {
            add(null, null, categoryValue, categoryLabel, seriesValue, seriesLabel, recordKey, rowValues);
        }

        /** `add` in the Panel of `panelValue` (Small multiples): records fold per Panel, category and series. */
        public void add(
            String panelValue,
            String panelLabel,
            String categoryValue,
            String categoryLabel,
            String seriesValue,
            String seriesLabel,
            Object recordKey,
            List<Object> rowValues
        ) {
            if (recordKey == null) {
                return;
            }
            String key = JSON.serialize(
                new List<String>{ panelValue, categoryValue, seriesValue, String.valueOf(recordKey) }
            );
            FoldedRecord record = index.get(key);
            if (record == null) {
                record = new FoldedRecord(categoryValue, categoryLabel, seriesValue, seriesLabel, inners.size());
                record.panelValue = panelValue;
                record.panelLabel = panelLabel;
                folded.add(record);
                index.put(key, record);
            }
            for (Integer i = 0; i < inners.size(); i++) {
                if (inners[i] != null) {
                    record.fold(i, inners[i], BoardQueryService.toDecimal(rowValues[i]));
                }
            }
        }

        /** Adds each folded record's value to its Panel / category / series row of `accumulator` (others: nothing). */
        public void putInto(BoardChartEngine.Accumulator accumulator) {
            for (FoldedRecord record : folded) {
                accumulator.add(
                    record.panelValue,
                    record.panelLabel,
                    record.categoryValue,
                    record.categoryLabel,
                    record.seriesValue,
                    record.seriesLabel,
                    record.values
                );
            }
        }
    }

    /** One record's folded value per Measure within one category / series. */
    private class FoldedRecord {
        String panelValue;
        String panelLabel;
        String categoryValue;
        String categoryLabel;
        String seriesValue;
        String seriesLabel;
        List<Object> values = new List<Object>();

        FoldedRecord(
            String categoryValue,
            String categoryLabel,
            String seriesValue,
            String seriesLabel,
            Integer measureCount
        ) {
            this.categoryValue = categoryValue;
            this.categoryLabel = categoryLabel;
            this.seriesValue = seriesValue;
            this.seriesLabel = seriesLabel;
            for (Integer i = 0; i < measureCount; i++) {
                values.add(null);
            }
        }

        void fold(Integer measureIndex, String innerMode, Decimal value) {
            if (value == null) {
                return;
            }
            Decimal current = (Decimal) values[measureIndex];
            if (current == null) {
                values[measureIndex] = value;
            } else if (innerMode == INNER_ONCE) {
                values[measureIndex] = Math.max(current, value);
            } else {
                values[measureIndex] = current + value;
            }
        }
    }

    private static BoardErrors.BoardException configError(String message) {
        return BoardErrors.error(BoardErrors.CONFIG_ERROR, message, null, 'measures');
    }
}
```

## Fields
### `AGGREGATE_FUNCTION`

#### Signature
```apex
public static final AGGREGATE_FUNCTION
```

#### Type
String

---

### `INNER_SUM`

Each record&#x27;s value is the sum of its rows.

#### Signature
```apex
public static final INNER_SUM
```

#### Type
String

---

### `INNER_ONCE`

Each record&#x27;s value is repeated on every row: counted once (the largest of its rows).

#### Signature
```apex
public static final INNER_ONCE
```

#### Type
String

---

### `INNER_MODES`

#### Signature
```apex
private static final INNER_MODES
```

#### Type
Set<String>

## Methods
### `isPerRecord(rawMeasure)`

True for an Average per record Measure.

#### Signature
```apex
public static Boolean isPerRecord(Object rawMeasure)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawMeasure | Object |  |

#### Return Type
**Boolean**

---

### `perFieldOf(rawMeasure)`

The Measure&#x27;s per-record lookup path, trimmed; null when blank.

#### Signature
```apex
public static String perFieldOf(Object rawMeasure)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawMeasure | Object |  |

#### Return Type
**String**

---

### `requirePerField(rawMeasure, index)`

The per-record lookup path of Measure `index` (0-based); a blank one is a config error.

#### Signature
```apex
public static String requirePerField(Object rawMeasure, Integer index)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawMeasure | Object |  |
| index | Integer |  |

#### Return Type
**String**

---

### `innerOf(rawMeasure, index)`

How Measure `index` takes each record&#x27;s value: `SUM` (default) or `ONCE` ; anything else is a config error.

#### Signature
```apex
public static String innerOf(Object rawMeasure, Integer index)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawMeasure | Object |  |
| index | Integer |  |

#### Return Type
**String**

---

### `groupKeySuffix(rawMeasure)`

Measure grouping key suffix: Average per record Measures query per record of their `perField` , so they never 
share a query with plain Measures, and share one only with Measures of the same per-record field.

#### Signature
```apex
public static String groupKeySuffix(Object rawMeasure)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawMeasure | Object |  |

#### Return Type
**String**

---

### `innerExpression(innerMode, valuePath)`

The `SOQL` aggregate giving one record&#x27;s value: `SUM(path)` , or `MAX(path)` for `ONCE` .

#### Signature
```apex
public static String innerExpression(String innerMode, String valuePath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| innerMode | String |  |
| valuePath | String |  |

#### Return Type
**String**

---

### `completeRecords(recordKeys, isLastChunk)`

How many leading rows of a cursor chunk (ordered by the per-record field, one record key per row) to read now: 
every row on the last chunk, else up to the first row of the chunk&#x27;s last record, which the next chunk re-reads. 
Rows without a record are never held back. A record spanning a whole chunk can&#x27;t be folded: `LIMIT_EXCEEDED` .

#### Signature
```apex
public static Integer completeRecords(List<Object> recordKeys, Boolean isLastChunk)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| recordKeys | List<Object> |  |
| isLastChunk | Boolean |  |

#### Return Type
**Integer**

---

### `configError(message)`

#### Signature
```apex
private static BoardErrors.BoardException configError(String message)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| message | String |  |

#### Return Type
**BoardErrors.BoardException**

## Classes
### RecordFold Class

Folds cursor rows into one value per record, category and series for every Average per record Measure ( `inners` : 
one per Widget Measure, null for the other Measures, which are not folded).

#### Fields
##### `inners`

###### Signature
```apex
private inners
```

###### Type
List<String>

---

##### `folded`

###### Signature
```apex
private folded
```

###### Type
List<FoldedRecord>

---

##### `index`

###### Signature
```apex
private index
```

###### Type
Map<String,FoldedRecord>

#### Constructors
##### `RecordFold(inners)`

###### Signature
```apex
public RecordFold(List<String> inners)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| inners | List<String> |  |

#### Methods
##### `add(categoryValue, categoryLabel, seriesValue, seriesLabel, recordKey, rowValues)`

One row of record `recordKey` (null: no record, skipped): its value per Widget Measure.

###### Signature
```apex
public void add(String categoryValue, String categoryLabel, String seriesValue, String seriesLabel, Object recordKey, List<Object> rowValues)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| categoryValue | String |  |
| categoryLabel | String |  |
| seriesValue | String |  |
| seriesLabel | String |  |
| recordKey | Object |  |
| rowValues | List<Object> |  |

###### Return Type
**void**

---

##### `add(panelValue, panelLabel, categoryValue, categoryLabel, seriesValue, seriesLabel, recordKey, rowValues)`

`add` in the Panel of `panelValue` (Small multiples): records fold per Panel, category and series.

###### Signature
```apex
public void add(String panelValue, String panelLabel, String categoryValue, String categoryLabel, String seriesValue, String seriesLabel, Object recordKey, List<Object> rowValues)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| panelValue | String |  |
| panelLabel | String |  |
| categoryValue | String |  |
| categoryLabel | String |  |
| seriesValue | String |  |
| seriesLabel | String |  |
| recordKey | Object |  |
| rowValues | List<Object> |  |

###### Return Type
**void**

---

##### `putInto(accumulator)`

Adds each folded record&#x27;s value to its Panel / category / series row of `accumulator` (others: nothing).

###### Signature
```apex
public void putInto(BoardChartEngine.Accumulator accumulator)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| accumulator | BoardChartEngine.Accumulator |  |

###### Return Type
**void**

### FoldedRecord Class

One record&#x27;s folded value per Measure within one category / series.

#### Fields
##### `panelValue`

###### Signature
```apex
private panelValue
```

###### Type
String

---

##### `panelLabel`

###### Signature
```apex
private panelLabel
```

###### Type
String

---

##### `categoryValue`

###### Signature
```apex
private categoryValue
```

###### Type
String

---

##### `categoryLabel`

###### Signature
```apex
private categoryLabel
```

###### Type
String

---

##### `seriesValue`

###### Signature
```apex
private seriesValue
```

###### Type
String

---

##### `seriesLabel`

###### Signature
```apex
private seriesLabel
```

###### Type
String

---

##### `values`

###### Signature
```apex
private values
```

###### Type
List<Object>

#### Constructors
##### `FoldedRecord(categoryValue, categoryLabel, seriesValue, seriesLabel, measureCount)`

###### Signature
```apex
private FoldedRecord(String categoryValue, String categoryLabel, String seriesValue, String seriesLabel, Integer measureCount)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| categoryValue | String |  |
| categoryLabel | String |  |
| seriesValue | String |  |
| seriesLabel | String |  |
| measureCount | Integer |  |

#### Methods
##### `fold(measureIndex, innerMode, value)`

###### Signature
```apex
private void fold(Integer measureIndex, String innerMode, Decimal value)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| measureIndex | Integer |  |
| innerMode | String |  |
| value | Decimal |  |

###### Return Type
**void**