<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardTableGroupBarScales Class

Data bar scales of an aggregated table (Row grouping with Detail rows off): bars sit on Group rows, so each Data bar 
column is scaled over the Group rows rather than the records. A column with summaries is scaled over its first 
summary (the value its Group-row bar shows); any other Data bar column (a number reached through the lookup group 
field) over its value per group. Groups without a value are skipped; no values leave the scale&#x27;s max and min null.

## Class Diagram

```mermaid
graph TD
  BoardTableGroupBarScales["BoardTableGroupBarScales"]:::mainApexClass
  click BoardTableGroupBarScales "../BoardTableGroupBarScales/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardTableAggregate["BoardTableAggregate"]:::apexClass
  click BoardTableAggregate "../BoardTableAggregate/"
  BoardTableEngine["BoardTableEngine"]:::apexClass
  click BoardTableEngine "../BoardTableEngine/"
  BoardTableQuery["BoardTableQuery"]:::apexClass
  click BoardTableQuery "../BoardTableQuery/"

  BoardTableGroupBarScales --> BoardQueryService
  BoardTableGroupBarScales --> BoardTableAggregate
  BoardTableGroupBarScales --> BoardTableEngine

  BoardTableQuery --> BoardTableGroupBarScales

  BoardQueryService --> BoardTableAggregate
  BoardQueryService --> BoardTableEngine
  BoardQueryService --> BoardTableQuery
  BoardTableAggregate --> BoardQueryService
  BoardTableAggregate --> BoardTableEngine
  BoardTableAggregate --> BoardTableQuery
  BoardTableEngine --> BoardQueryService
  BoardTableQuery --> BoardQueryService
  BoardTableQuery --> BoardTableAggregate
  BoardTableQuery --> BoardTableEngine

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3 stroke:#FF8C00,stroke-width:2px;
linkStyle 4,5,6,7,8,9,10,11,12,13 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Data bar scales of an aggregated table (Row grouping with Detail rows off): bars sit on Group rows, so each Data bar
 * column is scaled over the Group rows rather than the records. A column with summaries is scaled over its first
 * summary (the value its Group-row bar shows); any other Data bar column (a number reached through the lookup group
 * field) over its value per group. Groups without a value are skipped; no values leave the scale's max and min null.
 */
public with sharing class BoardTableGroupBarScales {
    private BoardTableGroupBarScales() {
    }

    /** One scale per Data bar column (in column order) over `groupRows`. */
    public static List<BoardQueryService.BarScale> overGroups(
        List<BoardQueryService.TableColumn> barColumns,
        List<BoardTableAggregate.GroupRow> groupRows
    ) {
        List<BoardQueryService.BarScale> scales = new List<BoardQueryService.BarScale>();
        List<BoardTableAggregate.GroupRow> scaledRows = groupRows == null
            ? new List<BoardTableAggregate.GroupRow>()
            : groupRows;
        for (BoardQueryService.TableColumn barColumn : barColumns) {
            BoardQueryService.BarScale scale = new BoardQueryService.BarScale();
            scale.columnId = barColumn.id;
            for (BoardTableAggregate.GroupRow groupRow : scaledRows) {
                Decimal value = barValue(barColumn, groupRow);
                if (value != null) {
                    scale.max = scale.max == null ? value : Math.max(scale.max, value);
                    scale.min = scale.min == null ? value : Math.min(scale.min, value);
                }
            }
            scales.add(scale);
        }
        return scales;
    }

    /** The number a Group row's bar shows: the column's first summary, else its value through the group lookup. */
    private static Decimal barValue(BoardQueryService.TableColumn barColumn, BoardTableAggregate.GroupRow groupRow) {
        for (BoardTableEngine.ColumnTotal columnSummaries : groupRow.summaries) {
            if (columnSummaries.columnId == barColumn.id) {
                return columnSummaries.summaries.isEmpty() ? null : columnSummaries.summaries[0].value;
            }
        }
        return groupRow.values == null ? null : BoardQueryService.toDecimal(groupRow.values.get(barColumn.fieldPath));
    }
}
```

## Constructors
### `BoardTableGroupBarScales()`

#### Signature
```apex
private BoardTableGroupBarScales()
```

## Methods
### `overGroups(barColumns, groupRows)`

One scale per Data bar column (in column order) over `groupRows` .

#### Signature
```apex
public static List<BoardQueryService.BarScale> overGroups(List<BoardQueryService.TableColumn> barColumns, List<BoardTableAggregate.GroupRow> groupRows)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| barColumns | List<BoardQueryService.TableColumn> |  |
| groupRows | List<BoardTableAggregate.GroupRow> |  |

#### Return Type
**List<BoardQueryService.BarScale>**

---

### `barValue(barColumn, groupRow)`

The number a Group row&#x27;s bar shows: the column&#x27;s first summary, else its value through the group lookup.

#### Signature
```apex
private static Decimal barValue(BoardQueryService.TableColumn barColumn, BoardTableAggregate.GroupRow groupRow)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| barColumn | BoardQueryService.TableColumn |  |
| groupRow | BoardTableAggregate.GroupRow |  |

#### Return Type
**Decimal**