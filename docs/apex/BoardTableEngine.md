<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardTableEngine Class

Pure in-memory Table engine: summary computation over rows already in memory, with no SOQL and no describes. 
 
The seam the SOQL tier and the cursor tier of the Table share, so Total rows, Group rows and Subtotal rows compute 
their summaries (and, with Row grouping, order their groups) the same way whichever tier read the rows. Rows are 
flattened `path -> value` maps ( `BoardQueryService.TableRow.values` ).

## Class Diagram

```mermaid
graph LR
  BoardTableEngine["BoardTableEngine"]:::mainApexClass
  click BoardTableEngine "../BoardTableEngine/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardCurrencyTableSummariesTest["BoardCurrencyTableSummariesTest"]:::apexTestClass
  click BoardCurrencyTableSummariesTest "../BoardCurrencyTableSummariesTest/"
  BoardQueryServiceTableAggregateTest["BoardQueryServiceTableAggregateTest"]:::apexTestClass
  click BoardQueryServiceTableAggregateTest "../BoardQueryServiceTableAggregateTest/"
  BoardQueryServiceTableGroupingLevelsTest["BoardQueryServiceTableGroupingLevelsTest"]:::apexTestClass
  click BoardQueryServiceTableGroupingLevelsTest "../BoardQueryServiceTableGroupingLevelsTest/"
  BoardQueryServiceTableGroupingTest["BoardQueryServiceTableGroupingTest"]:::apexTestClass
  click BoardQueryServiceTableGroupingTest "../BoardQueryServiceTableGroupingTest/"
  BoardQueryServiceTableGroupSummariesTest["BoardQueryServiceTableGroupSummariesTest"]:::apexTestClass
  click BoardQueryServiceTableGroupSummariesTest "../BoardQueryServiceTableGroupSummariesTest/"
  BoardQueryServiceTableTotalsTest["BoardQueryServiceTableTotalsTest"]:::apexTestClass
  click BoardQueryServiceTableTotalsTest "../BoardQueryServiceTableTotalsTest/"
  BoardTableAggregate["BoardTableAggregate"]:::apexClass
  click BoardTableAggregate "../BoardTableAggregate/"
  BoardTableAggregateCursorTest["BoardTableAggregateCursorTest"]:::apexTestClass
  click BoardTableAggregateCursorTest "../BoardTableAggregateCursorTest/"
  BoardTableAggregateEngine["BoardTableAggregateEngine"]:::apexClass
  click BoardTableAggregateEngine "../BoardTableAggregateEngine/"
  BoardTableAggregateEngineLevelsTest["BoardTableAggregateEngineLevelsTest"]:::apexTestClass
  click BoardTableAggregateEngineLevelsTest "../BoardTableAggregateEngineLevelsTest/"
  BoardTableAggregateEngineTest["BoardTableAggregateEngineTest"]:::apexTestClass
  click BoardTableAggregateEngineTest "../BoardTableAggregateEngineTest/"
  BoardTableBucketGroup["BoardTableBucketGroup"]:::apexClass
  click BoardTableBucketGroup "../BoardTableBucketGroup/"
  BoardTableCurrency["BoardTableCurrency"]:::apexClass
  click BoardTableCurrency "../BoardTableCurrency/"
  BoardTableEngineTest["BoardTableEngineTest"]:::apexTestClass
  click BoardTableEngineTest "../BoardTableEngineTest/"
  BoardTableGroupBarScales["BoardTableGroupBarScales"]:::apexClass
  click BoardTableGroupBarScales "../BoardTableGroupBarScales/"
  BoardTableGrouping["BoardTableGrouping"]:::apexClass
  click BoardTableGrouping "../BoardTableGrouping/"
  BoardTableGroupLevel["BoardTableGroupLevel"]:::apexClass
  click BoardTableGroupLevel "../BoardTableGroupLevel/"
  BoardTableGroupSummaries["BoardTableGroupSummaries"]:::apexClass
  click BoardTableGroupSummaries "../BoardTableGroupSummaries/"
  BoardTableQuery["BoardTableQuery"]:::apexClass
  click BoardTableQuery "../BoardTableQuery/"
  BoardTableRowLimitGroupedTest["BoardTableRowLimitGroupedTest"]:::apexTestClass
  click BoardTableRowLimitGroupedTest "../BoardTableRowLimitGroupedTest/"

  BoardTableEngine --> BoardErrors
  BoardTableEngine --> BoardQueryService

  BoardCurrencyConverter --> BoardTableEngine
  BoardCurrencyTableSummariesTest --> BoardTableEngine
  BoardQueryService --> BoardTableEngine
  BoardQueryServiceTableAggregateTest --> BoardTableEngine
  BoardQueryServiceTableGroupingLevelsTest --> BoardTableEngine
  BoardQueryServiceTableGroupingTest --> BoardTableEngine
  BoardQueryServiceTableGroupSummariesTest --> BoardTableEngine
  BoardQueryServiceTableTotalsTest --> BoardTableEngine
  BoardTableAggregate --> BoardTableEngine
  BoardTableAggregateCursorTest --> BoardTableEngine
  BoardTableAggregateEngine --> BoardTableEngine
  BoardTableAggregateEngineLevelsTest --> BoardTableEngine
  BoardTableAggregateEngineTest --> BoardTableEngine
  BoardTableBucketGroup --> BoardTableEngine
  BoardTableCurrency --> BoardTableEngine
  BoardTableEngineTest --> BoardTableEngine
  BoardTableGroupBarScales --> BoardTableEngine
  BoardTableGrouping --> BoardTableEngine
  BoardTableGroupLevel --> BoardTableEngine
  BoardTableGroupSummaries --> BoardTableEngine
  BoardTableQuery --> BoardTableEngine
  BoardTableRowLimitGroupedTest --> BoardTableEngine

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1 stroke:#4C9F70,stroke-width:4px;
linkStyle 2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Pure in-memory Table engine: summary computation over rows already in memory, with no SOQL and no describes.
 *
 * The seam the SOQL tier and the cursor tier of the Table share, so Total rows, Group rows and Subtotal rows compute
 * their summaries (and, with Row grouping, order their groups) the same way whichever tier read the rows. Rows are
 * flattened `path -> value` maps (`BoardQueryService.TableRow.values`).
 */
public with sharing class BoardTableEngine {
    /** Table summaries a numeric column can stack (no Count: the badge carries it). */
    public static final Set<String> SUMMARY_FUNCTIONS = new Set<String>{ 'SUM', 'AVG', 'MIN', 'MAX' };

    /** `Schema.DisplayType` names of fields a Data bar can draw: number, currency and percent. */
    private static final Set<String> DATA_BAR_TYPES = new Set<String>{
        'INTEGER',
        'LONG',
        'DOUBLE',
        'CURRENCY',
        'PERCENT'
    };

    public static Boolean isDataBarType(String dataType) {
        return dataType != null && DATA_BAR_TYPES.contains(dataType.toUpperCase());
    }

    /** Max records an ungrouped Table with a Row limit returns. */
    public static final Integer MAX_ROW_LIMIT = 2000;

    /**
     * Validated Row limit: null when unset, else a whole number from 1 to `MAX_ROW_LIMIT`. A Row limit needs a sort,
     * so "Top N" always means something.
     */
    public static Integer resolveRowLimit(Object rawLimit, String sortBy) {
        if (rawLimit == null || (rawLimit instanceof String && String.isBlank((String) rawLimit))) {
            return null;
        }
        Decimal parsed = BoardQueryService.toDecimalOrNull(rawLimit);
        if (parsed == null || parsed != parsed.setScale(0) || parsed < 1 || parsed > MAX_ROW_LIMIT) {
            throw BoardErrors.error(
                BoardErrors.CONFIG_ERROR,
                'Row limit must be a whole number from 1 to 2,000.',
                null,
                'rowLimit'
            );
        }
        if (String.isBlank(sortBy)) {
            throw BoardErrors.error(BoardErrors.CONFIG_ERROR, 'A Row limit needs a sort.', null, 'rowLimit');
        }
        return parsed.intValue();
    }

    /** Most summaries one numeric column can stack. */
    public static final Integer MAX_STACKED_SUMMARIES = 4;

    /**
     * A column's ordered Stacked summaries: blank for none, else a list of 1-4 distinct `SUM`/`AVG`/`MIN`/`MAX`
     * (case-insensitive), normalized to upper case in the configured order.
     */
    public static List<String> resolveSummaryFunctions(Object rawSummaries, String columnId) {
        List<String> functions = new List<String>();
        if (rawSummaries == null) {
            return functions;
        }
        if (!(rawSummaries instanceof List<Object>)) {
            throw summariesError(columnId, 'must be a list');
        }
        for (Object rawFunction : (List<Object>) rawSummaries) {
            String name = rawFunction == null ? '' : String.valueOf(rawFunction).trim().toUpperCase();
            if (!SUMMARY_FUNCTIONS.contains(name)) {
                throw summariesError(columnId, 'Sum, Average, Min or Max only (got ' + rawFunction + ')');
            }
            if (functions.contains(name)) {
                throw summariesError(columnId, 'lists ' + name + ' twice');
            }
            functions.add(name);
        }
        if (functions.size() > MAX_STACKED_SUMMARIES) {
            throw summariesError(columnId, 'at most 4');
        }
        return functions;
    }

    private static BoardErrors.BoardException summariesError(String columnId, String problem) {
        return BoardErrors.error(
            BoardErrors.CONFIG_ERROR,
            'Summaries of column ' + columnId + ': ' + problem + '.',
            null,
            'columns'
        );
    }

    /** Total row over in-memory rows: one `ColumnTotal` per spec, its summaries in the spec's order. */
    public static List<ColumnTotal> totalsOverRows(List<Map<String, Object>> rows, List<SummarySpec> specs) {
        List<ColumnTotal> totals = new List<ColumnTotal>();
        for (SummarySpec spec : specs) {
            Summary summary = summarize(rows, spec.fieldPath);
            ColumnTotal total = new ColumnTotal(spec.columnId);
            for (String summaryFunction : spec.functions) {
                total.add(summaryFunction, summary.value(summaryFunction));
            }
            totals.add(total);
        }
        return totals;
    }

    /** One numeric column's Stacked summaries to compute: column id, row value path, ordered functions. */
    public class SummarySpec {
        public String columnId;
        public String fieldPath;
        public List<String> functions;

        public SummarySpec(String columnId, String fieldPath, List<String> functions) {
            this.columnId = columnId;
            this.fieldPath = fieldPath;
            this.functions = functions;
        }
    }

    /** One column's cell in the Total row: its Stacked summaries in the configured order. */
    public class ColumnTotal {
        @AuraEnabled
        public String columnId;
        @AuraEnabled
        public List<SummaryValue> summaries = new List<SummaryValue>();

        public ColumnTotal(String columnId) {
            this.columnId = columnId;
        }

        /** Appends one summary; `rawValue` is any number (or null when no cell had a value). */
        public void add(String summaryFunction, Object rawValue) {
            SummaryValue summary = new SummaryValue();
            summary.summaryFunction = summaryFunction;
            summary.value = BoardQueryService.toDecimal(rawValue);
            summaries.add(summary);
        }
    }

    /** One summary of a column: `SUM`, `AVG`, `MIN` or `MAX` and its value (null when blank). */
    public class SummaryValue {
        @AuraEnabled
        public String summaryFunction;
        @AuraEnabled
        public Decimal value;
    }

    /** Summary of one column over `rows`; blank cells are skipped. */
    public static Summary summarize(List<Map<String, Object>> rows, String fieldPath) {
        Summary summary = new Summary();
        for (Map<String, Object> row : rows) {
            summary.add(row.get(fieldPath));
        }
        return summary;
    }

    /**
     * The distinct groups of group-sorted rows, in row order: one per `keyPath` value (lookups by record Id, so
     * same-named records stay separate; blanks form one group with a null key), labelled by `labelPath` (a lookup's
     * record name) or else by the key. Counts are left to the caller: they cover the whole group, not these rows.
     */
    public static List<TableGroup> groupsInRowOrder(List<Map<String, Object>> rows, String keyPath, String labelPath) {
        List<TableGroup> groups = new List<TableGroup>();
        Set<String> seenKeys = new Set<String>();
        Boolean seenBlank = false;
        for (Map<String, Object> row : rows) {
            Object rawKey = row.get(keyPath);
            String key = rawKey == null ? null : String.valueOf(rawKey);
            if (String.isBlank(key)) {
                if (seenBlank) {
                    continue;
                }
                seenBlank = true;
                key = null;
            } else if (!seenKeys.add(key)) {
                continue;
            }
            TableGroup tableGroup = new TableGroup();
            tableGroup.key = key;
            if (key != null) {
                Object rawLabel = labelPath == null ? rawKey : row.get(labelPath);
                tableGroup.label = rawLabel == null ? key : String.valueOf(rawLabel);
            }
            groups.add(tableGroup);
        }
        return groups;
    }

    /** One group of a Table with Row grouping, as its Group row shows it. */
    public class TableGroup {
        /** Row grouping level: 1 for the first group field, 2 for groups nested under a first-level group. */
        @AuraEnabled
        public Integer level = 1;
        /** Second-level groups: the `key` of the first-level group they are nested under. */
        @AuraEnabled
        public String parentKey;
        /** Group value (record Id for lookups, API value for picklists); null for the "(Blank)" group. */
        @AuraEnabled
        public String key;
        /** Display value (lookup record name, picklist label); null for the "(Blank)" group. */
        @AuraEnabled
        public String label;
        /** Record the Group row links to (lookup groups only). */
        @AuraEnabled
        public String recordId;
        /** Records in the whole group, not only the loaded page. */
        @AuraEnabled
        public Integer count;
        /** Stacked summaries of the whole group (Group and Subtotal rows), one per summarized column; empty when none. */
        @AuraEnabled
        public List<ColumnTotal> summaries = new List<ColumnTotal>();
    }

    /** Running `{ sum, count, min, max }` of one numeric column; mergeable chunk by chunk. */
    public class Summary {
        public Decimal sum = 0;
        public Integer count = 0;
        public Decimal min;
        public Decimal max;

        public void add(Object rawValue) {
            Decimal value = BoardQueryService.toDecimal(rawValue);
            if (value == null) {
                return;
            }
            sum += value;
            count++;
            min = (min == null || value < min) ? value : min;
            max = (max == null || value > max) ? value : max;
        }

        /**
         * Merges a pre-aggregated chunk (`SUM`, `COUNT`, `MIN`, `MAX` of the non-blank cells, e.g. one `GROUP BY`
         * row); a chunk with no non-blank cells changes nothing.
         */
        public void addAggregate(Object rawSum, Object rawCount, Object rawMin, Object rawMax) {
            Decimal chunkCount = BoardQueryService.toDecimal(rawCount);
            if (chunkCount == null || chunkCount == 0) {
                return;
            }
            Decimal chunkSum = BoardQueryService.toDecimal(rawSum);
            Decimal chunkMin = BoardQueryService.toDecimal(rawMin);
            Decimal chunkMax = BoardQueryService.toDecimal(rawMax);
            if (chunkSum != null) {
                sum += chunkSum;
            }
            count += chunkCount.intValue();
            min = (min == null || (chunkMin != null && chunkMin < min)) ? chunkMin : min;
            max = (max == null || (chunkMax != null && chunkMax > max)) ? chunkMax : max;
        }

        /** `SUM`, `AVG`, `MIN` or `MAX`; null when no cell had a value. */
        public Decimal value(String summaryFunction) {
            String name = summaryFunction == null ? null : summaryFunction.trim().toUpperCase();
            if (!SUMMARY_FUNCTIONS.contains(name)) {
                throw BoardErrors.error(
                    BoardErrors.CONFIG_ERROR,
                    'Unsupported table summary: ' + summaryFunction,
                    null,
                    null
                );
            }
            if (count == 0) {
                return null;
            }
            switch on name {
                when 'SUM' {
                    return sum;
                }
                when 'AVG' {
                    return sum / count;
                }
                when 'MIN' {
                    return min;
                }
                when else {
                    return max;
                }
            }
        }
    }
}
```

## Fields
### `SUMMARY_FUNCTIONS`

Table summaries a numeric column can stack (no Count: the badge carries it).

#### Signature
```apex
public static final SUMMARY_FUNCTIONS
```

#### Type
Set<String>

---

### `DATA_BAR_TYPES`

`Schema.DisplayType` names of fields a Data bar can draw: number, currency and percent.

#### Signature
```apex
private static final DATA_BAR_TYPES
```

#### Type
Set<String>

---

### `MAX_ROW_LIMIT`

Max records an ungrouped Table with a Row limit returns.

#### Signature
```apex
public static final MAX_ROW_LIMIT
```

#### Type
Integer

---

### `MAX_STACKED_SUMMARIES`

Most summaries one numeric column can stack.

#### Signature
```apex
public static final MAX_STACKED_SUMMARIES
```

#### Type
Integer

## Methods
### `isDataBarType(dataType)`

#### Signature
```apex
public static Boolean isDataBarType(String dataType)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| dataType | String |  |

#### Return Type
**Boolean**

---

### `resolveRowLimit(rawLimit, sortBy)`

Validated Row limit: null when unset, else a whole number from 1 to `MAX_ROW_LIMIT` . A Row limit needs a sort, 
so &quot;Top N&quot; always means something.

#### Signature
```apex
public static Integer resolveRowLimit(Object rawLimit, String sortBy)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawLimit | Object |  |
| sortBy | String |  |

#### Return Type
**Integer**

---

### `resolveSummaryFunctions(rawSummaries, columnId)`

A column&#x27;s ordered Stacked summaries: blank for none, else a list of 1-4 distinct `SUM` / `AVG` / `MIN` / `MAX` 
(case-insensitive), normalized to upper case in the configured order.

#### Signature
```apex
public static List<String> resolveSummaryFunctions(Object rawSummaries, String columnId)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawSummaries | Object |  |
| columnId | String |  |

#### Return Type
**List<String>**

---

### `summariesError(columnId, problem)`

#### Signature
```apex
private static BoardErrors.BoardException summariesError(String columnId, String problem)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| columnId | String |  |
| problem | String |  |

#### Return Type
**BoardErrors.BoardException**

---

### `totalsOverRows(rows, specs)`

Total row over in-memory rows: one `ColumnTotal` per spec, its summaries in the spec&#x27;s order.

#### Signature
```apex
public static List<ColumnTotal> totalsOverRows(List<Map<String,Object>> rows, List<SummarySpec> specs)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rows | List<Map<String,Object>> |  |
| specs | List<SummarySpec> |  |

#### Return Type
**List<ColumnTotal>**

---

### `summarize(rows, fieldPath)`

Summary of one column over `rows` ; blank cells are skipped.

#### Signature
```apex
public static Summary summarize(List<Map<String,Object>> rows, String fieldPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rows | List<Map<String,Object>> |  |
| fieldPath | String |  |

#### Return Type
**Summary**

---

### `groupsInRowOrder(rows, keyPath, labelPath)`

The distinct groups of group-sorted rows, in row order: one per `keyPath` value (lookups by record Id, so 
same-named records stay separate; blanks form one group with a null key), labelled by `labelPath` (a lookup&#x27;s 
record name) or else by the key. Counts are left to the caller: they cover the whole group, not these rows.

#### Signature
```apex
public static List<TableGroup> groupsInRowOrder(List<Map<String,Object>> rows, String keyPath, String labelPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rows | List<Map<String,Object>> |  |
| keyPath | String |  |
| labelPath | String |  |

#### Return Type
**List<TableGroup>**

## Classes
### SummarySpec Class

One numeric column&#x27;s Stacked summaries to compute: column id, row value path, ordered functions.

#### Fields
##### `columnId`

###### Signature
```apex
public columnId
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

##### `functions`

###### Signature
```apex
public functions
```

###### Type
List<String>

#### Constructors
##### `SummarySpec(columnId, fieldPath, functions)`

###### Signature
```apex
public SummarySpec(String columnId, String fieldPath, List<String> functions)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| columnId | String |  |
| fieldPath | String |  |
| functions | List<String> |  |

### ColumnTotal Class

One column&#x27;s cell in the Total row: its Stacked summaries in the configured order.

#### Fields
##### `columnId`

`AURAENABLED`

###### Signature
```apex
public columnId
```

###### Type
String

---

##### `summaries`

`AURAENABLED`

###### Signature
```apex
public summaries
```

###### Type
List<SummaryValue>

#### Constructors
##### `ColumnTotal(columnId)`

###### Signature
```apex
public ColumnTotal(String columnId)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| columnId | String |  |

#### Methods
##### `add(summaryFunction, rawValue)`

Appends one summary; `rawValue` is any number (or null when no cell had a value).

###### Signature
```apex
public void add(String summaryFunction, Object rawValue)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| summaryFunction | String |  |
| rawValue | Object |  |

###### Return Type
**void**

### SummaryValue Class

One summary of a column: `SUM` , `AVG` , `MIN` or `MAX` and its value (null when blank).

#### Fields
##### `summaryFunction`

`AURAENABLED`

###### Signature
```apex
public summaryFunction
```

###### Type
String

---

##### `value`

`AURAENABLED`

###### Signature
```apex
public value
```

###### Type
Decimal

### TableGroup Class

One group of a Table with Row grouping, as its Group row shows it.

#### Fields
##### `level`

`AURAENABLED`

Row grouping level: 1 for the first group field, 2 for groups nested under a first-level group.

###### Signature
```apex
public level
```

###### Type
Integer

---

##### `parentKey`

`AURAENABLED`

Second-level groups: the `key` of the first-level group they are nested under.

###### Signature
```apex
public parentKey
```

###### Type
String

---

##### `key`

`AURAENABLED`

Group value (record Id for lookups, API value for picklists); null for the &quot;(Blank)&quot; group.

###### Signature
```apex
public key
```

###### Type
String

---

##### `label`

`AURAENABLED`

Display value (lookup record name, picklist label); null for the &quot;(Blank)&quot; group.

###### Signature
```apex
public label
```

###### Type
String

---

##### `recordId`

`AURAENABLED`

Record the Group row links to (lookup groups only).

###### Signature
```apex
public recordId
```

###### Type
String

---

##### `count`

`AURAENABLED`

Records in the whole group, not only the loaded page.

###### Signature
```apex
public count
```

###### Type
Integer

---

##### `summaries`

`AURAENABLED`

Stacked summaries of the whole group (Group and Subtotal rows), one per summarized column; empty when none.

###### Signature
```apex
public summaries
```

###### Type
List<ColumnTotal>

### Summary Class

Running `{ sum, count, min, max }` of one numeric column; mergeable chunk by chunk.

#### Fields
##### `sum`

###### Signature
```apex
public sum
```

###### Type
Decimal

---

##### `count`

###### Signature
```apex
public count
```

###### Type
Integer

---

##### `min`

###### Signature
```apex
public min
```

###### Type
Decimal

---

##### `max`

###### Signature
```apex
public max
```

###### Type
Decimal

#### Methods
##### `add(rawValue)`

###### Signature
```apex
public void add(Object rawValue)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawValue | Object |  |

###### Return Type
**void**

---

##### `addAggregate(rawSum, rawCount, rawMin, rawMax)`

Merges a pre-aggregated chunk ( `SUM` , `COUNT` , `MIN` , `MAX` of the non-blank cells, e.g. one `GROUP BY` 
row); a chunk with no non-blank cells changes nothing.

###### Signature
```apex
public void addAggregate(Object rawSum, Object rawCount, Object rawMin, Object rawMax)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawSum | Object |  |
| rawCount | Object |  |
| rawMin | Object |  |
| rawMax | Object |  |

###### Return Type
**void**

---

##### `value(summaryFunction)`

`SUM` , `AVG` , `MIN` or `MAX` ; null when no cell had a value.

###### Signature
```apex
public Decimal value(String summaryFunction)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| summaryFunction | String |  |

###### Return Type
**Decimal**