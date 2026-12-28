<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardQueryServiceTableBucketTest Class

`ISTEST`

Entry-point seam for a Bucket field as Table column ( `queryTable` , `fetchGroupedTablePage` ): each fetched record 
shows its bucket label, evaluated in memory; the fields the rules read are fetched but shown in no column; the 
column is not sortable.

## Class Diagram

```mermaid
graph TD
  BoardQueryServiceTableBucketTest["BoardQueryServiceTableBucketTest"]:::mainApexClass
  click BoardQueryServiceTableBucketTest "../BoardQueryServiceTableBucketTest/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"

  BoardQueryServiceTableBucketTest --> BoardQueryService



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Entry-point seam for a Bucket field as Table column (`queryTable`, `fetchGroupedTablePage`): each fetched record
 * shows its bucket label, evaluated in memory; the fields the rules read are fetched but shown in no column; the
 * column is not sortable.
 */
@IsTest
private class BoardQueryServiceTableBucketTest {
    private static final String BUCKET_PATH = 'bucket:dealSize';

    /** Bucket Row 1 (100, Web), 2 (200), 3 (350), 4 (no Amount). */
    @TestSetup
    static void setup() {
        Account account = new Account(Name = 'Bucket Table Account');
        insert account;
        Opportunity web = opportunity('Bucket Row 1', account.Id, 100);
        web.LeadSource = 'Web';
        insert new List<Opportunity>{
            web,
            opportunity('Bucket Row 2', account.Id, 200),
            opportunity('Bucket Row 3', account.Id, 350),
            opportunity('Bucket Row 4', account.Id, null)
        };
    }

    @IsTest
    static void eachRowShowsItsBucketLabelAndTheRuleFieldsAreNoColumn() {
        BoardQueryService.TableResult result = BoardQueryService.queryTable(JSON.serialize(tableRequest(null)));

        Assert.areEqual(2, result.columns.size(), 'Amount and Lead source are fetched, not shown');
        BoardQueryService.TableColumn bucketColumn = result.columns[1];
        Assert.areEqual('size', bucketColumn.id);
        Assert.areEqual(BUCKET_PATH, bucketColumn.fieldPath);
        Assert.areEqual('Deal size', bucketColumn.label);
        Assert.areEqual('STRING', bucketColumn.dataType);
        Assert.isFalse(bucketColumn.isSortable, 'A Bucket field column is not sortable');
        Assert.isNull(bucketColumn.linkPath);
        Assert.areEqual(
            new Map<String, Object>{
                'Bucket Row 1' => 'Web',
                'Bucket Row 2' => 'Medium',
                'Bucket Row 3' => 'Large',
                'Bucket Row 4' => 'Other'
            },
            bucketsByName(result.rows),
            'First matching rule wins (Row 3 also matches Medium); no match gets the fallback label'
        );
    }

    @IsTest
    static void excludedFallbackLeavesTheCellBlank() {
        Map<String, Object> request = tableRequest(new Map<String, Object>{ 'label' => 'Rest', 'exclude' => true });

        BoardQueryService.TableResult result = BoardQueryService.queryTable(JSON.serialize(request));

        Map<String, Object> buckets = bucketsByName(result.rows);
        Assert.areEqual(4, result.rows.size(), 'The Table still shows every record');
        Assert.isNull(buckets.get('Bucket Row 4'), 'Excluded leftovers get no label');
        Assert.areEqual('Large', buckets.get('Bucket Row 3'));
    }

    @IsTest
    static void laterPagesAndRowLimitedTablesAreLabelledToo() {
        Account account = [SELECT Id FROM Account WHERE Name = 'Bucket Table Account'];
        List<Opportunity> more = new List<Opportunity>();
        for (Integer i = 5; i <= 12; i++) {
            more.add(opportunity('Bucket Row ' + String.valueOf(i).leftPad(2, '0'), account.Id, 500));
        }
        insert more;
        Map<String, Object> request = tableRequest(null);
        request.put('pageSize', 10);

        BoardQueryService.TableResult first = BoardQueryService.queryTable(JSON.serialize(request));
        BoardQueryService.TablePage second = BoardQueryService.fetchGroupedTablePage(
            JSON.serialize(request),
            first.paginationCursor,
            first.nextIndex
        );

        Assert.areEqual(10, first.rows.size());
        Assert.areEqual(2, second.rows.size());
        for (BoardQueryService.TableRow row : second.rows) {
            Assert.areEqual('Large', row.values.get(BUCKET_PATH), String.valueOf(row.values));
        }

        request.remove('pageSize');
        request.put('sortBy', 'Name');
        request.put('rowLimit', 3);
        BoardQueryService.TableResult limited = BoardQueryService.queryTable(JSON.serialize(request));
        Assert.areEqual(3, limited.rows.size());
        Assert.areEqual(
            new Map<String, Object>{
                'Bucket Row 05' => 'Large',
                'Bucket Row 06' => 'Large',
                'Bucket Row 07' => 'Large'
            },
            bucketsByName(limited.rows),
            'Row limit: the first three by Name, labelled'
        );
    }

    @IsTest
    static void boardLevelBucketFieldAsColumn() {
        Map<String, Object> request = tableRequest(null);
        request.put('boardBucketFields', request.remove('bucketFields'));

        BoardQueryService.TableResult result = BoardQueryService.queryTable(JSON.serialize(request));

        Assert.areEqual('Deal size', result.columns[1].label);
        Assert.areEqual(
            'Web',
            bucketsByName(result.rows).get('Bucket Row 1'),
            'The Board-level Bucket field labels rows'
        );
    }

    @IsTest
    static void rejectsSortingByABucketColumnAndAnUnknownBucketField() {
        Map<String, Object> sorted = tableRequest(null);
        sorted.put('sortBy', BUCKET_PATH);
        Map<String, Object> payload = expectError(sorted, 'CONFIG_ERROR');
        Assert.isTrue(((String) payload.get('message')).contains('not sortable'), String.valueOf(payload));

        Map<String, Object> unknown = tableRequest(null);
        unknown.put('bucketFields', new List<Object>());
        expectError(unknown, 'CONFIG_ERROR');
    }

    // ---------------------------------------------------------------------------------------------------------
    // Helpers
    // ---------------------------------------------------------------------------------------------------------

    /** Columns Name and the `dealSize` Bucket field: Large (Amount >= 300), Medium (>= 150), Web (Lead source Web). */
    private static Map<String, Object> tableRequest(Map<String, Object> fallback) {
        Map<String, Object> bucketField = new Map<String, Object>{
            'id' => 'dealSize',
            'label' => 'Deal size',
            'rules' => new List<Object>{
                rule('Large', 'Amount', 'GTE', 300),
                rule('Medium', 'Amount', 'GTE', 150),
                rule('Web', 'LeadSource', 'EQ', 'web')
            }
        };
        if (fallback != null) {
            bucketField.put('fallback', fallback);
        }
        return new Map<String, Object>{
            'objectApiName' => 'Opportunity',
            'columns' => new List<Object>{
                new Map<String, Object>{ 'id' => 'name', 'fieldPath' => 'Name' },
                new Map<String, Object>{ 'id' => 'size', 'fieldPath' => BUCKET_PATH }
            },
            'bucketFields' => new List<Object>{ bucketField }
        };
    }

    private static Map<String, Object> rule(String label, String fieldPath, String operator, Object value) {
        return new Map<String, Object>{
            'label' => label,
            'condition' => new Map<String, Object>{
                'logic' => 'AND',
                'conditions' => new List<Object>{
                    new Map<String, Object>{
                        'id' => 'c1',
                        'fieldPath' => fieldPath,
                        'operator' => operator,
                        'value' => value
                    }
                }
            }
        };
    }

    private static Map<String, Object> bucketsByName(List<BoardQueryService.TableRow> rows) {
        Map<String, Object> buckets = new Map<String, Object>();
        for (BoardQueryService.TableRow row : rows) {
            buckets.put((String) row.values.get('Name'), row.values.get(BUCKET_PATH));
        }
        return buckets;
    }

    private static Map<String, Object> expectError(Map<String, Object> request, String category) {
        try {
            BoardQueryService.queryTable(JSON.serialize(request));
        } catch (AuraHandledException error) {
            Map<String, Object> payload = (Map<String, Object>) JSON.deserializeUntyped(error.getMessage());
            Assert.areEqual(category, payload.get('category'), String.valueOf(payload));
            return payload;
        }
        Assert.fail('Expected ' + category + ' for ' + JSON.serialize(request));
        return null;
    }

    private static Opportunity opportunity(String name, Id accountId, Decimal amount) {
        return new Opportunity(
            Name = name,
            AccountId = accountId,
            Amount = amount,
            CloseDate = Date.today(),
            StageName = Opportunity.StageName.getDescribe().getPicklistValues()[0].getValue()
        );
    }
}
```

## Fields
### `BUCKET_PATH`

#### Signature
```apex
private static final BUCKET_PATH
```

#### Type
String

## Methods
### `setup()`

`TESTSETUP`

Bucket Row 1 (100, Web), 2 (200), 3 (350), 4 (no Amount).

#### Signature
```apex
private static void setup()
```

#### Return Type
**void**

---

### `eachRowShowsItsBucketLabelAndTheRuleFieldsAreNoColumn()`

`ISTEST`

#### Signature
```apex
private static void eachRowShowsItsBucketLabelAndTheRuleFieldsAreNoColumn()
```

#### Return Type
**void**

---

### `excludedFallbackLeavesTheCellBlank()`

`ISTEST`

#### Signature
```apex
private static void excludedFallbackLeavesTheCellBlank()
```

#### Return Type
**void**

---

### `laterPagesAndRowLimitedTablesAreLabelledToo()`

`ISTEST`

#### Signature
```apex
private static void laterPagesAndRowLimitedTablesAreLabelledToo()
```

#### Return Type
**void**

---

### `boardLevelBucketFieldAsColumn()`

`ISTEST`

#### Signature
```apex
private static void boardLevelBucketFieldAsColumn()
```

#### Return Type
**void**

---

### `rejectsSortingByABucketColumnAndAnUnknownBucketField()`

`ISTEST`

#### Signature
```apex
private static void rejectsSortingByABucketColumnAndAnUnknownBucketField()
```

#### Return Type
**void**

---

### `tableRequest(fallback)`

Columns Name and the `dealSize` Bucket field: Large (Amount &gt;&#x3D; 300), Medium (&gt;&#x3D; 150), Web (Lead source Web).

#### Signature
```apex
private static Map<String,Object> tableRequest(Map<String,Object> fallback)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| fallback | Map<String,Object> |  |

#### Return Type
**Map<String,Object>**

---

### `rule(label, fieldPath, operator, value)`

#### Signature
```apex
private static Map<String,Object> rule(String label, String fieldPath, String operator, Object value)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| label | String |  |
| fieldPath | String |  |
| operator | String |  |
| value | Object |  |

#### Return Type
**Map<String,Object>**

---

### `bucketsByName(rows)`

#### Signature
```apex
private static Map<String,Object> bucketsByName(List<BoardQueryService.TableRow> rows)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rows | List<BoardQueryService.TableRow> |  |

#### Return Type
**Map<String,Object>**

---

### `expectError(request, category)`

#### Signature
```apex
private static Map<String,Object> expectError(Map<String,Object> request, String category)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |
| category | String |  |

#### Return Type
**Map<String,Object>**

---

### `opportunity(name, accountId, amount)`

#### Signature
```apex
private static Opportunity opportunity(String name, Id accountId, Decimal amount)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| name | String |  |
| accountId | Id |  |
| amount | Decimal |  |

#### Return Type
**[Opportunity](../objects/Opportunity.md)**