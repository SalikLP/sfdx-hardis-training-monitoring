<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardTableAggregateCursor Class

Cursor tier of a Table with Detail rows off. 
 
A Table whose groups exceed what one `GROUP BY` returns ( `BoardTableAggregate.MAX_GROUPS` ), or whose scope exceeds 
the single-aggregate row threshold, reads its scope through `Database.Cursor` chunks (up to the cursor cap; above it 
the Table is blocked). Each chunk&#x27;s records are flattened to the paths the aggregate needs, currency values 
converted to the corporate currency (as SOQL aggregates return them), and folded by `BoardTableAggregateEngine` . 
The first chunk comes from `queryTable` , the rest from `fetchTableAggregateChunk` with the previous response&#x27;s 
 `cursor` , `nextOffset` and `partialState` ; only the final chunk carries Group rows (final result only).

## Class Diagram

```mermaid
graph LR
  BoardTableAggregateCursor["BoardTableAggregateCursor"]:::mainApexClass
  click BoardTableAggregateCursor "../BoardTableAggregateCursor/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardTableAggregate["BoardTableAggregate"]:::apexClass
  click BoardTableAggregate "../BoardTableAggregate/"
  BoardTableAggregateEngine["BoardTableAggregateEngine"]:::apexClass
  click BoardTableAggregateEngine "../BoardTableAggregateEngine/"
  BoardTableAggregateCursorTest["BoardTableAggregateCursorTest"]:::apexTestClass
  click BoardTableAggregateCursorTest "../BoardTableAggregateCursorTest/"
  BoardTableBucketGroup["BoardTableBucketGroup"]:::apexClass
  click BoardTableBucketGroup "../BoardTableBucketGroup/"

  BoardTableAggregateCursor --> BoardCurrencyConverter
  BoardTableAggregateCursor --> BoardErrors
  BoardTableAggregateCursor --> BoardQueryService
  BoardTableAggregateCursor --> BoardTableAggregate
  BoardTableAggregateCursor --> BoardTableAggregateEngine

  BoardQueryService --> BoardTableAggregateCursor
  BoardTableAggregate --> BoardTableAggregateCursor
  BoardTableAggregateCursorTest --> BoardTableAggregateCursor
  BoardTableBucketGroup --> BoardTableAggregateCursor

  BoardCurrencyConverter --> BoardErrors
  BoardCurrencyConverter --> BoardQueryService
  BoardQueryService --> BoardCurrencyConverter
  BoardQueryService --> BoardErrors
  BoardQueryService --> BoardTableAggregate
  BoardTableAggregate --> BoardCurrencyConverter
  BoardTableAggregate --> BoardErrors
  BoardTableAggregate --> BoardQueryService
  BoardTableAggregate --> BoardTableAggregateEngine
  BoardTableAggregateEngine --> BoardErrors
  BoardTableAggregateEngine --> BoardQueryService
  BoardTableAggregateEngine --> BoardTableAggregate
  BoardTableAggregateCursorTest --> BoardQueryService
  BoardTableAggregateCursorTest --> BoardTableAggregate
  BoardTableBucketGroup --> BoardCurrencyConverter
  BoardTableBucketGroup --> BoardErrors
  BoardTableBucketGroup --> BoardQueryService
  BoardTableBucketGroup --> BoardTableAggregate
  BoardTableBucketGroup --> BoardTableAggregateEngine

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3,4 stroke:#4C9F70,stroke-width:4px;
linkStyle 5,6,7,8 stroke:#FF8C00,stroke-width:2px;
linkStyle 9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Cursor tier of a Table with Detail rows off.
 *
 * A Table whose groups exceed what one `GROUP BY` returns (`BoardTableAggregate.MAX_GROUPS`), or whose scope exceeds
 * the single-aggregate row threshold, reads its scope through `Database.Cursor` chunks (up to the cursor cap; above it
 * the Table is blocked). Each chunk's records are flattened to the paths the aggregate needs, currency values
 * converted to the corporate currency (as SOQL aggregates return them), and folded by `BoardTableAggregateEngine`.
 * The first chunk comes from `queryTable`, the rest from `fetchTableAggregateChunk` with the previous response's
 * `cursor`, `nextOffset` and `partialState`; only the final chunk carries Group rows (final result only).
 */
public with sharing class BoardTableAggregateCursor {
    /** Where a cursor-tier load stands, returned as `TableResult.aggregateCursor`. */
    public class Progress {
        @AuraEnabled
        public Boolean isComplete = false;
        /** Records the scope matches. */
        @AuraEnabled
        public Integer totalRows;
        /** Records read so far. */
        @AuraEnabled
        public Integer processedRows;
        /** Handle, next offset and running groups to send back to `fetchTableAggregateChunk`. */
        @AuraEnabled
        public String cursor;
        @AuraEnabled
        public Integer nextOffset;
        @AuraEnabled
        public String partialState;
    }

    /** One chunk's records as flattened `path -> value` maps, and the load's progress after it. */
    public class Chunk {
        public List<Map<String, Object>> rows = new List<Map<String, Object>>();
        public Progress progress = new Progress();
    }

    /** True for a `fetchTableAggregateChunk` request (it carries the cursor of an earlier chunk). */
    public static Boolean isContinuation(Map<String, Object> request) {
        return BoardQueryService.getString(request, 'cursor') != null;
    }

    /** Records the scope matches; more than the cursor tier aggregates blocks the Table. */
    public static Integer countWithinCap(BoardQueryService.QueryScope scope) {
        Integer totalRows = BoardQueryService.countScopeRows(scope);
        Integer maxRows = BoardQueryService.cursorMaxRows();
        if (totalRows > maxRows) {
            throw BoardErrors.error(
                BoardErrors.LIMIT_EXCEEDED,
                'This Table spans ' +
                    totalRows.format() +
                    ' records, more than the ' +
                    maxRows.format() +
                    ' a Table with Detail rows off can aggregate. Narrow the filters to show it.',
                null,
                null
            );
        }
        return totalRows;
    }

    /** True when one SOQL aggregate cannot read `totalRows` records. */
    public static Boolean exceedsSingleAggregate(Integer totalRows) {
        return totalRows > BoardQueryService.cursorAggregateThreshold();
    }

    /**
     * Reads the next chunk: opens a cursor over the scope on the first call, else continues the request's `cursor`
     * at its `offset`. `isoPathByPath` lists every path to read, mapped to its `CurrencyIsoCode` path when the value
     * converts to the corporate currency (else null).
     */
    public static Chunk read(
        BoardQueryService.QueryScope scope,
        Map<String, Object> request,
        Map<String, String> isoPathByPath
    ) {
        Database.Cursor cursor;
        Integer offset = 0;
        if (isContinuation(request)) {
            cursor = BoardQueryService.restoreCursor(BoardQueryService.getString(request, 'cursor'));
            Integer requestedOffset = BoardQueryService.getInteger(request, 'offset');
            offset = requestedOffset == null ? 0 : requestedOffset;
        } else {
            cursor = Database.getCursorWithBinds(
                scope.buildSoql(selectList(isoPathByPath), null, ''),
                scope.binds,
                AccessLevel.USER_MODE
            );
        }
        BoardQueryService.CursorRows records = BoardQueryService.readCursorRows(cursor, offset);
        BoardCurrencyConverter converter = BoardCurrencyConverter.forRequest();
        Chunk chunk = new Chunk();
        for (SObject record : records.records) {
            Map<String, Object> values = new Map<String, Object>();
            for (String path : isoPathByPath.keySet()) {
                Object value = BoardQueryService.readPath(record, path);
                String isoPath = isoPathByPath.get(path);
                if (isoPath != null && value != null) {
                    value = converter.toCorporate(
                        BoardQueryService.toDecimal(value),
                        (String) BoardQueryService.readPath(record, isoPath)
                    );
                }
                values.put(path, value);
            }
            chunk.rows.add(values);
        }
        chunk.progress.cursor = JSON.serialize(cursor);
        chunk.progress.totalRows = records.totalRows;
        chunk.progress.processedRows = records.nextOffset;
        chunk.progress.nextOffset = records.nextOffset;
        chunk.progress.isComplete = records.nextOffset >= records.totalRows;
        return chunk;
    }

    /** Every path and `CurrencyIsoCode` path once (paths compare case-insensitively). */
    private static String selectList(Map<String, String> isoPathByPath) {
        List<String> paths = new List<String>();
        Set<String> seen = new Set<String>();
        List<String> candidates = new List<String>(isoPathByPath.keySet());
        candidates.addAll(isoPathByPath.values());
        for (String path : candidates) {
            if (path != null && seen.add(path.toLowerCase())) {
                paths.add(path);
            }
        }
        return String.join(paths, ', ');
    }
}
```

## Methods
### `isContinuation(request)`

True for a `fetchTableAggregateChunk` request (it carries the cursor of an earlier chunk).

#### Signature
```apex
public static Boolean isContinuation(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**Boolean**

---

### `countWithinCap(scope)`

Records the scope matches; more than the cursor tier aggregates blocks the Table.

#### Signature
```apex
public static Integer countWithinCap(BoardQueryService.QueryScope scope)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| scope | BoardQueryService.QueryScope |  |

#### Return Type
**Integer**

---

### `exceedsSingleAggregate(totalRows)`

True when one SOQL aggregate cannot read `totalRows` records.

#### Signature
```apex
public static Boolean exceedsSingleAggregate(Integer totalRows)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| totalRows | Integer |  |

#### Return Type
**Boolean**

---

### `read(scope, request, isoPathByPath)`

Reads the next chunk: opens a cursor over the scope on the first call, else continues the request&#x27;s `cursor` 
at its `offset` . `isoPathByPath` lists every path to read, mapped to its `CurrencyIsoCode` path when the value 
converts to the corporate currency (else null).

#### Signature
```apex
public static Chunk read(BoardQueryService.QueryScope scope, Map<String,Object> request, Map<String,String> isoPathByPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| scope | BoardQueryService.QueryScope |  |
| request | Map<String,Object> |  |
| isoPathByPath | Map<String,String> |  |

#### Return Type
**Chunk**

---

### `selectList(isoPathByPath)`

Every path and `CurrencyIsoCode` path once (paths compare case-insensitively).

#### Signature
```apex
private static String selectList(Map<String,String> isoPathByPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| isoPathByPath | Map<String,String> |  |

#### Return Type
**String**

## Classes
### Progress Class

Where a cursor-tier load stands, returned as `TableResult.aggregateCursor` .

#### Fields
##### `isComplete`

`AURAENABLED`

###### Signature
```apex
public isComplete
```

###### Type
Boolean

---

##### `totalRows`

`AURAENABLED`

Records the scope matches.

###### Signature
```apex
public totalRows
```

###### Type
Integer

---

##### `processedRows`

`AURAENABLED`

Records read so far.

###### Signature
```apex
public processedRows
```

###### Type
Integer

---

##### `cursor`

`AURAENABLED`

Handle, next offset and running groups to send back to `fetchTableAggregateChunk` .

###### Signature
```apex
public cursor
```

###### Type
String

---

##### `nextOffset`

`AURAENABLED`

###### Signature
```apex
public nextOffset
```

###### Type
Integer

---

##### `partialState`

`AURAENABLED`

###### Signature
```apex
public partialState
```

###### Type
String

### Chunk Class

One chunk&#x27;s records as flattened `path -> value` maps, and the load&#x27;s progress after it.

#### Fields
##### `rows`

###### Signature
```apex
public rows
```

###### Type
List<Map<String,Object>>

---

##### `progress`

###### Signature
```apex
public progress
```

###### Type
Progress