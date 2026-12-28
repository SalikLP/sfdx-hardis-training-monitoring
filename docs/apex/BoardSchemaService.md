<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardSchemaService Class

User Mode org schema describe and lookup service for Board Flow CPEs and runtime Filter widgets. 
 
Every entrypoint enforces the running user&#x27;s object (CRUD) and field (FLS) visibility via describe checks, 
 `AccessLevel.USER_MODE` queries, and `Security.stripInaccessible(AccessType.READABLE, ...)` . Every failure is thrown 
as an `AuraHandledException` whose message is a serialized `BoardErrorPayload` 
( `{ category, message, filterId, fieldPath, retryable }` , see `BoardErrors` ). 
 
Every method accepts a trailing `refreshToken` that is ignored by the implementation; callers pass the Board&#x27;s 
current token so a Board Refresh varies the `cacheable=true` cache key.

## Class Diagram

```mermaid
graph TD
  BoardSchemaService["BoardSchemaService"]:::mainApexClass
  click BoardSchemaService "../BoardSchemaService/"
  BoardDescribe["BoardDescribe"]:::apexClass
  click BoardDescribe "../BoardDescribe/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardTeamResolver["BoardTeamResolver"]:::apexClass
  click BoardTeamResolver "../BoardTeamResolver/"
  BoardQueryServiceTeamTest["BoardQueryServiceTeamTest"]:::apexTestClass
  click BoardQueryServiceTeamTest "../BoardQueryServiceTeamTest/"
  BoardSchemaServiceTest["BoardSchemaServiceTest"]:::apexTestClass
  click BoardSchemaServiceTest "../BoardSchemaServiceTest/"

  BoardSchemaService --> BoardDescribe
  BoardSchemaService --> BoardErrors
  BoardSchemaService --> BoardTeamResolver

  BoardQueryServiceTeamTest --> BoardSchemaService
  BoardSchemaServiceTest --> BoardSchemaService

  BoardDescribe --> BoardErrors
  BoardQueryServiceTeamTest --> BoardErrors

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4 stroke:#FF8C00,stroke-width:2px;
linkStyle 5,6 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * User Mode org schema describe and lookup service for Board Flow CPEs and runtime Filter widgets.
 *
 * Every entrypoint enforces the running user's object (CRUD) and field (FLS) visibility via describe checks,
 * `AccessLevel.USER_MODE` queries, and `Security.stripInaccessible(AccessType.READABLE, ...)`. Every failure is thrown
 * as an `AuraHandledException` whose message is a serialized `BoardErrorPayload`
 * (`{ category, message, filterId, fieldPath, retryable }`, see `BoardErrors`).
 *
 * Every method accepts a trailing `refreshToken` that is ignored by the implementation; callers pass the Board's
 * current token so a Board Refresh varies the `cacheable=true` cache key.
 */
public with sharing class BoardSchemaService {
    @TestVisible
    private static final Integer MAX_SEARCH_RESULTS = 20;
    /** Max distinct object types `resolveRecordLabels` queries (one SOQL each). */
    @TestVisible
    private static final Integer MAX_LABEL_OBJECT_TYPES = 20;
    /** Max picked users `findUsersWithoutRole` checks per call. */
    @TestVisible
    private static final Integer MAX_TEAM_NOTICE_USERS = 200;
    private static final String ENTITY_TYPE_USER = 'User';
    private static final String ENTITY_TYPE_QUEUE = 'Queue';
    private static final Set<Schema.DisplayType> PICKLIST_TYPES = new Set<Schema.DisplayType>{
        Schema.DisplayType.PICKLIST,
        Schema.DisplayType.MULTIPICKLIST
    };

    // Transaction-scoped name field cache (keys are lower-cased API names).
    private static final Map<String, String> NAME_FIELD_CACHE = new Map<String, String>();

    /**
     * Lists every object the running user can read and query (including non-UI-API objects such as `CaseComment`
     * and `FeedItem`), sorted by label. Uses deferred describes only (no field maps), so it stays cheap in orgs with
     * thousands of objects; name fields come from `getObjectFields` (`isNameField`).
     */
    @AuraEnabled(cacheable=true)
    public static List<ObjectInfo> getQueryableObjects(Integer refreshToken) {
        try {
            List<ObjectInfo> objects = new List<ObjectInfo>();
            for (Schema.SObjectType objectType : BoardDescribe.getGlobalDescribe().values()) {
                Schema.DescribeSObjectResult objectDescribe = BoardDescribe.describeObject(objectType);
                if (!BoardDescribe.isReadableObject(objectDescribe) || objectDescribe.isDeprecatedAndHidden()) {
                    continue;
                }
                objects.add(new ObjectInfo(objectDescribe));
            }
            objects.sort();
            return objects;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * Lists the fields of `objectApiName` readable by the running user, with capability flags for the CPE field
     * picker. Parent hops are traversed by calling this method again with a field's `referenceTo` object.
     */
    @AuraEnabled(cacheable=true)
    public static List<FieldInfo> getObjectFields(String objectApiName, Integer refreshToken) {
        try {
            Schema.DescribeSObjectResult objectDescribe = BoardDescribe.requireReadableObject(objectApiName);
            List<FieldInfo> fields = new List<FieldInfo>();
            for (Schema.SObjectField field : objectDescribe.fields.getMap().values()) {
                Schema.DescribeFieldResult fieldDescribe = field.getDescribe();
                if (fieldDescribe.isAccessible()) {
                    fields.add(new FieldInfo(fieldDescribe, getReferenceTo(fieldDescribe)));
                }
            }
            fields.sort();
            return fields;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * Lists child relationships of `objectApiName` whose child object is readable and queryable and whose foreign
     * key field is readable and filterable by the running user. `relationshipName` is null for relationships that
     * cannot be used as SOQL subqueries (e.g. `Case` -> `FeedItem.ParentId`); those remain usable through
     * `childObjectApiName` + `foreignKeyField` (sub-row fetches and `Child(FK).Field` semi-joins).
     */
    @AuraEnabled(cacheable=true)
    public static List<ChildRelationshipInfo> getChildRelationships(String objectApiName, Integer refreshToken) {
        try {
            Schema.DescribeSObjectResult objectDescribe = BoardDescribe.requireReadableObject(objectApiName);
            List<ChildRelationshipInfo> relationships = new List<ChildRelationshipInfo>();
            for (Schema.ChildRelationship relationship : objectDescribe.getChildRelationships()) {
                if (relationship.getField() == null) {
                    continue;
                }
                Schema.DescribeSObjectResult childDescribe = BoardDescribe.describeObject(
                    relationship.getChildSObject()
                );
                if (!BoardDescribe.isReadableObject(childDescribe)) {
                    continue;
                }
                Schema.DescribeFieldResult foreignKeyDescribe = relationship.getField().getDescribe();
                if (!foreignKeyDescribe.isAccessible() || !foreignKeyDescribe.isFilterable()) {
                    continue;
                }
                relationships.add(new ChildRelationshipInfo(relationship, childDescribe, foreignKeyDescribe));
            }
            relationships.sort();
            return relationships;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * Returns the active, user-locale-translated entries of a `Picklist` or `MultiPicklist` field, failing closed
     * with `ACCESS_ERROR` when the object or field is not readable by the running user.
     */
    @AuraEnabled(cacheable=true)
    public static List<PicklistOption> getPicklistOptions(
        String objectApiName,
        String fieldApiName,
        Integer refreshToken
    ) {
        try {
            Schema.DescribeSObjectResult objectDescribe = BoardDescribe.requireReadableObject(objectApiName);
            Schema.SObjectField field = String.isBlank(fieldApiName)
                ? null
                : objectDescribe.fields.getMap().get(fieldApiName.trim());
            String fieldPath = objectApiName + '.' + fieldApiName;
            if (field == null) {
                throw BoardErrors.error(BoardErrors.CONFIG_ERROR, 'Unknown field: ' + fieldPath, null, fieldPath);
            }
            Schema.DescribeFieldResult fieldDescribe = BoardDescribe.requireReadableField(
                objectDescribe.getName(),
                field.getDescribe(),
                null,
                fieldPath
            );
            if (!PICKLIST_TYPES.contains(fieldDescribe.getType())) {
                throw BoardErrors.error(
                    BoardErrors.CONFIG_ERROR,
                    'Field is not a picklist: ' + fieldPath,
                    null,
                    fieldPath
                );
            }
            List<PicklistOption> options = new List<PicklistOption>();
            for (Schema.PicklistEntry entry : fieldDescribe.getPicklistValues()) {
                if (entry.isActive()) {
                    options.add(new PicklistOption(entry.getLabel(), entry.getValue()));
                }
            }
            return options;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * Resolves 15/18-character record IDs (across any mix of objects) to their primary name field value. Records,
     * objects, and name fields not readable in User Mode are omitted, as are malformed IDs, objects without a name
     * field, objects whose query fails (e.g. objects requiring a mandatory filter), and object types beyond the first
     * `MAX_LABEL_OBJECT_TYPES`. Result keys echo the IDs exactly as supplied.
     */
    @AuraEnabled(cacheable=true)
    public static Map<String, String> resolveRecordLabels(List<String> recordIds, Integer refreshToken) {
        try {
            Map<String, String> labels = new Map<String, String>();
            if (recordIds == null || recordIds.isEmpty()) {
                return labels;
            }
            Map<Schema.SObjectType, Map<Id, List<String>>> idsByType = groupIdsByType(recordIds);
            Integer queriedTypes = 0;
            for (Schema.SObjectType objectType : idsByType.keySet()) {
                if (queriedTypes >= MAX_LABEL_OBJECT_TYPES) {
                    break;
                }
                Schema.DescribeSObjectResult objectDescribe = BoardDescribe.describeObject(objectType);
                if (!BoardDescribe.isReadableObject(objectDescribe)) {
                    continue;
                }
                String nameField = getNameField(objectDescribe);
                if (nameField == null || !objectDescribe.fields.getMap().get(nameField).getDescribe().isAccessible()) {
                    continue;
                }
                queriedTypes++;
                Map<Id, List<String>> requestedIds = idsByType.get(objectType);
                Set<Id> ids = requestedIds.keySet();
                List<SObject> records;
                try {
                    records = Database.queryWithBinds(
                        'SELECT Id, ' + nameField + ' FROM ' + objectDescribe.getName() + ' WHERE Id IN :ids',
                        new Map<String, Object>{ 'ids' => ids },
                        AccessLevel.USER_MODE
                    );
                } catch (QueryException unqueryable) {
                    continue;
                }
                for (SObject record : Security.stripInaccessible(AccessType.READABLE, records).getRecords()) {
                    if (!record.isSet(nameField) || record.get(nameField) == null) {
                        continue;
                    }
                    String label = String.valueOf(record.get(nameField));
                    for (String requestedId : requestedIds.get(record.Id)) {
                        labels.put(requestedId, label);
                    }
                }
            }
            return labels;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * Lists the org's active Screen Flows the running user can see, sorted by label, for the Table Row action
     * editor's flow picker. Autolaunched and other non-screen flow types are left out: a Row action opens its flow
     * on screen.
     */
    @AuraEnabled(cacheable=true)
    public static List<FlowInfo> getScreenFlows(Integer refreshToken) {
        try {
            List<FlowInfo> flows = new List<FlowInfo>();
            for (FlowDefinitionView flow : [
                SELECT ApiName, Label
                FROM FlowDefinitionView
                WHERE ProcessType = 'Flow' AND IsActive = TRUE
                WITH USER_MODE
                ORDER BY Label, ApiName
                LIMIT 2000
            ]) {
                flows.add(new FlowInfo(flow.ApiName, flow.Label));
            }
            return flows;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * Searches active Users (and optionally Queues) by name in User Mode. A blank term returns the first
     * alphabetical matches. Results are sorted by label.
     */
    @AuraEnabled(cacheable=true)
    public static List<UserQueueOption> searchUsersAndQueues(
        String searchTerm,
        Boolean includeQueues,
        Integer refreshToken
    ) {
        try {
            String term = searchTerm == null ? '' : searchTerm.trim();
            Map<String, Object> binds = new Map<String, Object>{
                'namePattern' => '%' +
                BoardDescribe.escapeLike(term) +
                '%'
            };
            List<UserQueueOption> options = new List<UserQueueOption>();
            String userQuery =
                'SELECT Id, Name FROM User WHERE IsActive = true AND Name LIKE :namePattern ORDER BY Name LIMIT ' +
                MAX_SEARCH_RESULTS;
            addOptions(options, Database.queryWithBinds(userQuery, binds, AccessLevel.USER_MODE), ENTITY_TYPE_USER);
            if (includeQueues == true) {
                String queueQuery =
                    'SELECT Id, Name FROM Group WHERE Type = \'Queue\' AND Name LIKE :namePattern ORDER BY Name LIMIT ' +
                    MAX_SEARCH_RESULTS;
                addOptions(
                    options,
                    Database.queryWithBinds(queueQuery, binds, AccessLevel.USER_MODE),
                    ENTITY_TYPE_QUEUE
                );
            }
            options.sort();
            return options;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    /**
     * The picked users of a User filter in Team match mode (`usersAndTeam`) who have no role, so their Team is only
     * themselves; the Filter widget names each in an inline notice. Returns those Ids exactly as supplied, in input
     * order; users with a role, queues, malformed Ids, and users the viewer can't see are left out. At most
     * `MAX_TEAM_NOTICE_USERS` Ids per call. Roles are read by `BoardTeamResolver` in system mode and never returned.
     */
    @AuraEnabled(cacheable=true)
    public static List<String> findUsersWithoutRole(List<String> userIds, Integer refreshToken) {
        try {
            List<String> withoutRole = new List<String>();
            if (userIds == null || userIds.isEmpty()) {
                return withoutRole;
            }
            if (userIds.size() > MAX_TEAM_NOTICE_USERS) {
                throw BoardErrors.error(
                    BoardErrors.CONFIG_ERROR,
                    'Too many users picked: at most ' + MAX_TEAM_NOTICE_USERS + '.',
                    null,
                    null
                );
            }
            Set<Id> pickedUserIds = new Set<Id>();
            for (String rawId : userIds) {
                Id userId = BoardDescribe.toId(rawId);
                if (userId != null && userId.getSObjectType() == User.SObjectType) {
                    pickedUserIds.add(userId);
                }
            }
            Set<Id> roleless = BoardTeamResolver.usersWithoutRole(pickedUserIds);
            // Only users the viewer can see: the notice must not reveal that hidden users exist.
            roleless = new Map<Id, User>([SELECT Id FROM User WHERE Id IN :roleless WITH USER_MODE]).keySet();
            for (String rawId : userIds) {
                Id userId = BoardDescribe.toId(rawId);
                if (userId != null && roleless.contains(userId)) {
                    withoutRole.add(rawId);
                }
            }
            return withoutRole;
        } catch (Exception failure) {
            throw BoardErrors.toAuraException(failure);
        }
    }

    // ---------------------------------------------------------------------------------------------------------
    // Describe helpers
    // ---------------------------------------------------------------------------------------------------------

    /** Returns the namespace-safe API name of the object's primary name field, or null when it has none. */
    private static String getNameField(Schema.DescribeSObjectResult objectDescribe) {
        String cacheKey = objectDescribe.getName().toLowerCase();
        if (NAME_FIELD_CACHE.containsKey(cacheKey)) {
            return NAME_FIELD_CACHE.get(cacheKey);
        }
        Map<String, Schema.SObjectField> fieldMap = objectDescribe.fields.getMap();
        String nameField = null;
        Schema.SObjectField conventionalNameField = fieldMap.get('Name');
        if (conventionalNameField != null && conventionalNameField.getDescribe().isNameField()) {
            nameField = conventionalNameField.getDescribe().getName();
        } else {
            for (Schema.SObjectField field : fieldMap.values()) {
                Schema.DescribeFieldResult fieldDescribe = field.getDescribe();
                if (fieldDescribe.isNameField()) {
                    nameField = fieldDescribe.getName();
                    break;
                }
            }
        }
        NAME_FIELD_CACHE.put(cacheKey, nameField);
        return nameField;
    }

    private static List<String> getReferenceTo(Schema.DescribeFieldResult fieldDescribe) {
        List<String> referenceTo = new List<String>();
        for (Schema.SObjectType targetType : fieldDescribe.getReferenceTo()) {
            referenceTo.add(BoardDescribe.describeObject(targetType).getName());
        }
        return referenceTo;
    }

    // ---------------------------------------------------------------------------------------------------------
    // Lookup helpers
    // ---------------------------------------------------------------------------------------------------------

    /** Groups valid IDs by object type, keeping every supplied spelling (15 or 18 chars) of each record ID. */
    private static Map<Schema.SObjectType, Map<Id, List<String>>> groupIdsByType(List<String> recordIds) {
        Map<Schema.SObjectType, Map<Id, List<String>>> idsByType = new Map<Schema.SObjectType, Map<Id, List<String>>>();
        for (String rawId : recordIds) {
            Id recordId = BoardDescribe.toId(rawId);
            Schema.SObjectType objectType = recordId == null ? null : recordId.getSObjectType();
            if (objectType == null) {
                continue;
            }
            if (!idsByType.containsKey(objectType)) {
                idsByType.put(objectType, new Map<Id, List<String>>());
            }
            Map<Id, List<String>> requestedIds = idsByType.get(objectType);
            if (!requestedIds.containsKey(recordId)) {
                requestedIds.put(recordId, new List<String>());
            }
            requestedIds.get(recordId).add(rawId);
        }
        return idsByType;
    }

    private static void addOptions(List<UserQueueOption> options, List<SObject> records, String entityType) {
        for (SObject record : Security.stripInaccessible(AccessType.READABLE, records).getRecords()) {
            options.add(new UserQueueOption(String.valueOf(record.Id), (String) record.get('Name'), entityType));
        }
    }

    // ---------------------------------------------------------------------------------------------------------
    // DTOs
    // ---------------------------------------------------------------------------------------------------------

    public class FlowInfo {
        @AuraEnabled
        public String apiName;
        @AuraEnabled
        public String label;

        FlowInfo(String apiName, String label) {
            this.apiName = apiName;
            this.label = String.isBlank(label) ? apiName : label;
        }
    }

    public class ObjectInfo implements Comparable {
        @AuraEnabled
        public String apiName;
        @AuraEnabled
        public String label;
        @AuraEnabled
        public String pluralLabel;
        @AuraEnabled
        public Boolean isCustom;

        ObjectInfo(Schema.DescribeSObjectResult objectDescribe) {
            this.apiName = objectDescribe.getName();
            this.label = objectDescribe.getLabel();
            this.pluralLabel = objectDescribe.getLabelPlural();
            this.isCustom = objectDescribe.isCustom();
        }

        public Integer compareTo(Object other) {
            ObjectInfo that = (ObjectInfo) other;
            return compareByLabel(label, apiName, that.label, that.apiName);
        }
    }

    public class FieldInfo implements Comparable {
        @AuraEnabled
        public String apiName;
        @AuraEnabled
        public String label;
        @AuraEnabled
        public String dataType;
        @AuraEnabled
        public Boolean isFilterable;
        @AuraEnabled
        public Boolean isGroupable;
        @AuraEnabled
        public Boolean isSortable;
        @AuraEnabled
        public Boolean isNumeric;
        @AuraEnabled
        public Boolean isNameField;
        @AuraEnabled
        public List<String> referenceTo;
        @AuraEnabled
        public String relationshipName;

        FieldInfo(Schema.DescribeFieldResult fieldDescribe, List<String> referenceTo) {
            this.apiName = fieldDescribe.getName();
            this.label = fieldDescribe.getLabel();
            this.dataType = fieldDescribe.getType().name();
            this.isFilterable = fieldDescribe.isFilterable();
            this.isGroupable = fieldDescribe.isGroupable();
            this.isSortable = fieldDescribe.isSortable();
            this.isNumeric = BoardDescribe.NUMERIC_TYPES.contains(fieldDescribe.getType());
            this.isNameField = fieldDescribe.isNameField();
            this.referenceTo = referenceTo;
            this.relationshipName = fieldDescribe.getRelationshipName();
        }

        public Integer compareTo(Object other) {
            FieldInfo that = (FieldInfo) other;
            return compareByLabel(label, apiName, that.label, that.apiName);
        }
    }

    public class ChildRelationshipInfo implements Comparable {
        @AuraEnabled
        public String relationshipName;
        @AuraEnabled
        public String childObjectApiName;
        @AuraEnabled
        public String childObjectLabel;
        @AuraEnabled
        public String foreignKeyField;

        ChildRelationshipInfo(
            Schema.ChildRelationship relationship,
            Schema.DescribeSObjectResult childDescribe,
            Schema.DescribeFieldResult foreignKeyDescribe
        ) {
            this.relationshipName = relationship.getRelationshipName();
            this.childObjectApiName = childDescribe.getName();
            this.childObjectLabel = childDescribe.getLabel();
            this.foreignKeyField = foreignKeyDescribe.getName();
        }

        public Integer compareTo(Object other) {
            ChildRelationshipInfo that = (ChildRelationshipInfo) other;
            return compareByLabel(
                childObjectLabel,
                childObjectApiName + '.' + foreignKeyField,
                that.childObjectLabel,
                that.childObjectApiName + '.' + that.foreignKeyField
            );
        }
    }

    public class PicklistOption {
        @AuraEnabled
        public String label;
        @AuraEnabled
        public String value;

        PicklistOption(String label, String value) {
            this.label = label;
            this.value = value;
        }
    }

    public class UserQueueOption implements Comparable {
        @AuraEnabled
        public String id;
        @AuraEnabled
        public String label;
        @AuraEnabled
        public String entityType;

        UserQueueOption(String recordId, String label, String entityType) {
            this.id = recordId;
            this.label = label;
            this.entityType = entityType;
        }

        public Integer compareTo(Object other) {
            UserQueueOption that = (UserQueueOption) other;
            return compareByLabel(label, id, that.label, that.id);
        }
    }

    private static Integer compareByLabel(String label, String tieBreaker, String otherLabel, String otherTieBreaker) {
        Integer byLabel = (label == null ? '' : label.toLowerCase())
            .compareTo(otherLabel == null ? '' : otherLabel.toLowerCase());
        return byLabel != 0 ? byLabel : tieBreaker.compareTo(otherTieBreaker);
    }
}
```

## Fields
### `MAX_SEARCH_RESULTS`

`TESTVISIBLE`

#### Signature
```apex
private static final MAX_SEARCH_RESULTS
```

#### Type
Integer

---

### `MAX_LABEL_OBJECT_TYPES`

`TESTVISIBLE`

Max distinct object types `resolveRecordLabels` queries (one SOQL each).

#### Signature
```apex
private static final MAX_LABEL_OBJECT_TYPES
```

#### Type
Integer

---

### `MAX_TEAM_NOTICE_USERS`

`TESTVISIBLE`

Max picked users `findUsersWithoutRole` checks per call.

#### Signature
```apex
private static final MAX_TEAM_NOTICE_USERS
```

#### Type
Integer

---

### `ENTITY_TYPE_USER`

#### Signature
```apex
private static final ENTITY_TYPE_USER
```

#### Type
String

---

### `ENTITY_TYPE_QUEUE`

#### Signature
```apex
private static final ENTITY_TYPE_QUEUE
```

#### Type
String

---

### `PICKLIST_TYPES`

#### Signature
```apex
private static final PICKLIST_TYPES
```

#### Type
Set<Schema.DisplayType>

---

### `NAME_FIELD_CACHE`

#### Signature
```apex
private static final NAME_FIELD_CACHE
```

#### Type
Map<String,String>

## Methods
### `getQueryableObjects(refreshToken)`

`AURAENABLED`

Lists every object the running user can read and query (including non-UI-API objects such as `CaseComment` 
and `FeedItem` ), sorted by label. Uses deferred describes only (no field maps), so it stays cheap in orgs with 
thousands of objects; name fields come from `getObjectFields` ( `isNameField` ).

#### Signature
```apex
public static List<ObjectInfo> getQueryableObjects(Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| refreshToken | Integer |  |

#### Return Type
**List<ObjectInfo>**

---

### `getObjectFields(objectApiName, refreshToken)`

`AURAENABLED`

Lists the fields of `objectApiName` readable by the running user, with capability flags for the CPE field 
picker. Parent hops are traversed by calling this method again with a field&#x27;s `referenceTo` object.

#### Signature
```apex
public static List<FieldInfo> getObjectFields(String objectApiName, Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| objectApiName | String |  |
| refreshToken | Integer |  |

#### Return Type
**List<FieldInfo>**

---

### `getChildRelationships(objectApiName, refreshToken)`

`AURAENABLED`

Lists child relationships of `objectApiName` whose child object is readable and queryable and whose foreign 
key field is readable and filterable by the running user. `relationshipName` is null for relationships that 
cannot be used as SOQL subqueries (e.g. `Case` -&gt; `FeedItem.ParentId` ); those remain usable through 
 `childObjectApiName` + `foreignKeyField` (sub-row fetches and `Child(FK).Field` semi-joins).

#### Signature
```apex
public static List<ChildRelationshipInfo> getChildRelationships(String objectApiName, Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| objectApiName | String |  |
| refreshToken | Integer |  |

#### Return Type
**List<ChildRelationshipInfo>**

---

### `getPicklistOptions(objectApiName, fieldApiName, refreshToken)`

`AURAENABLED`

Returns the active, user-locale-translated entries of a `Picklist` or `MultiPicklist` field, failing closed 
with `ACCESS_ERROR` when the object or field is not readable by the running user.

#### Signature
```apex
public static List<PicklistOption> getPicklistOptions(String objectApiName, String fieldApiName, Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| objectApiName | String |  |
| fieldApiName | String |  |
| refreshToken | Integer |  |

#### Return Type
**List<PicklistOption>**

---

### `resolveRecordLabels(recordIds, refreshToken)`

`AURAENABLED`

Resolves 15/18-character record IDs (across any mix of objects) to their primary name field value. Records, 
objects, and name fields not readable in User Mode are omitted, as are malformed IDs, objects without a name 
field, objects whose query fails (e.g. objects requiring a mandatory filter), and object types beyond the first 
 `MAX_LABEL_OBJECT_TYPES` . Result keys echo the IDs exactly as supplied.

#### Signature
```apex
public static Map<String,String> resolveRecordLabels(List<String> recordIds, Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| recordIds | List<String> |  |
| refreshToken | Integer |  |

#### Return Type
**Map<String,String>**

---

### `getScreenFlows(refreshToken)`

`AURAENABLED`

Lists the org&#x27;s active Screen Flows the running user can see, sorted by label, for the Table Row action 
editor&#x27;s flow picker. Autolaunched and other non-screen flow types are left out: a Row action opens its flow 
on screen.

#### Signature
```apex
public static List<FlowInfo> getScreenFlows(Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| refreshToken | Integer |  |

#### Return Type
**List<FlowInfo>**

---

### `searchUsersAndQueues(searchTerm, includeQueues, refreshToken)`

`AURAENABLED`

Searches active Users (and optionally Queues) by name in User Mode. A blank term returns the first 
alphabetical matches. Results are sorted by label.

#### Signature
```apex
public static List<UserQueueOption> searchUsersAndQueues(String searchTerm, Boolean includeQueues, Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| searchTerm | String |  |
| includeQueues | Boolean |  |
| refreshToken | Integer |  |

#### Return Type
**List<UserQueueOption>**

---

### `findUsersWithoutRole(userIds, refreshToken)`

`AURAENABLED`

The picked users of a User filter in Team match mode ( `usersAndTeam` ) who have no role, so their Team is only 
themselves; the Filter widget names each in an inline notice. Returns those Ids exactly as supplied, in input 
order; users with a role, queues, malformed Ids, and users the viewer can&#x27;t see are left out. At most 
 `MAX_TEAM_NOTICE_USERS` Ids per call. Roles are read by `BoardTeamResolver` in system mode and never returned.

#### Signature
```apex
public static List<String> findUsersWithoutRole(List<String> userIds, Integer refreshToken)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| userIds | List<String> |  |
| refreshToken | Integer |  |

#### Return Type
**List<String>**

---

### `getNameField(objectDescribe)`

Returns the namespace-safe API name of the object&#x27;s primary name field, or null when it has none.

#### Signature
```apex
private static String getNameField(Schema.DescribeSObjectResult objectDescribe)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| objectDescribe | Schema.DescribeSObjectResult |  |

#### Return Type
**String**

---

### `getReferenceTo(fieldDescribe)`

#### Signature
```apex
private static List<String> getReferenceTo(Schema.DescribeFieldResult fieldDescribe)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| fieldDescribe | Schema.DescribeFieldResult |  |

#### Return Type
**List<String>**

---

### `groupIdsByType(recordIds)`

Groups valid IDs by object type, keeping every supplied spelling (15 or 18 chars) of each record ID.

#### Signature
```apex
private static Map<Schema.SObjectType,Map<Id,List<String>>> groupIdsByType(List<String> recordIds)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| recordIds | List<String> |  |

#### Return Type
**Map<Schema.SObjectType,Map<Id,List<String>>>**

---

### `addOptions(options, records, entityType)`

#### Signature
```apex
private static void addOptions(List<UserQueueOption> options, List<SObject> records, String entityType)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| options | List<UserQueueOption> |  |
| records | List<SObject> |  |
| entityType | String |  |

#### Return Type
**void**

---

### `compareByLabel(label, tieBreaker, otherLabel, otherTieBreaker)`

#### Signature
```apex
private static Integer compareByLabel(String label, String tieBreaker, String otherLabel, String otherTieBreaker)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| label | String |  |
| tieBreaker | String |  |
| otherLabel | String |  |
| otherTieBreaker | String |  |

#### Return Type
**Integer**

## Classes
### FlowInfo Class

#### Fields
##### `apiName`

`AURAENABLED`

###### Signature
```apex
public apiName
```

###### Type
String

---

##### `label`

`AURAENABLED`

###### Signature
```apex
public label
```

###### Type
String

#### Constructors
##### `FlowInfo(apiName, label)`

###### Signature
```apex
private FlowInfo(String apiName, String label)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| apiName | String |  |
| label | String |  |

### ObjectInfo Class

**Implements**

Comparable

#### Fields
##### `apiName`

`AURAENABLED`

###### Signature
```apex
public apiName
```

###### Type
String

---

##### `label`

`AURAENABLED`

###### Signature
```apex
public label
```

###### Type
String

---

##### `pluralLabel`

`AURAENABLED`

###### Signature
```apex
public pluralLabel
```

###### Type
String

---

##### `isCustom`

`AURAENABLED`

###### Signature
```apex
public isCustom
```

###### Type
Boolean

#### Constructors
##### `ObjectInfo(objectDescribe)`

###### Signature
```apex
private ObjectInfo(Schema.DescribeSObjectResult objectDescribe)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| objectDescribe | Schema.DescribeSObjectResult |  |

#### Methods
##### `compareTo(other)`

###### Signature
```apex
public Integer compareTo(Object other)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| other | Object |  |

###### Return Type
**Integer**

### FieldInfo Class

**Implements**

Comparable

#### Fields
##### `apiName`

`AURAENABLED`

###### Signature
```apex
public apiName
```

###### Type
String

---

##### `label`

`AURAENABLED`

###### Signature
```apex
public label
```

###### Type
String

---

##### `dataType`

`AURAENABLED`

###### Signature
```apex
public dataType
```

###### Type
String

---

##### `isFilterable`

`AURAENABLED`

###### Signature
```apex
public isFilterable
```

###### Type
Boolean

---

##### `isGroupable`

`AURAENABLED`

###### Signature
```apex
public isGroupable
```

###### Type
Boolean

---

##### `isSortable`

`AURAENABLED`

###### Signature
```apex
public isSortable
```

###### Type
Boolean

---

##### `isNumeric`

`AURAENABLED`

###### Signature
```apex
public isNumeric
```

###### Type
Boolean

---

##### `isNameField`

`AURAENABLED`

###### Signature
```apex
public isNameField
```

###### Type
Boolean

---

##### `referenceTo`

`AURAENABLED`

###### Signature
```apex
public referenceTo
```

###### Type
List<String>

---

##### `relationshipName`

`AURAENABLED`

###### Signature
```apex
public relationshipName
```

###### Type
String

#### Constructors
##### `FieldInfo(fieldDescribe, referenceTo)`

###### Signature
```apex
private FieldInfo(Schema.DescribeFieldResult fieldDescribe, List<String> referenceTo)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| fieldDescribe | Schema.DescribeFieldResult |  |
| referenceTo | List<String> |  |

#### Methods
##### `compareTo(other)`

###### Signature
```apex
public Integer compareTo(Object other)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| other | Object |  |

###### Return Type
**Integer**

### ChildRelationshipInfo Class

**Implements**

Comparable

#### Fields
##### `relationshipName`

`AURAENABLED`

###### Signature
```apex
public relationshipName
```

###### Type
String

---

##### `childObjectApiName`

`AURAENABLED`

###### Signature
```apex
public childObjectApiName
```

###### Type
String

---

##### `childObjectLabel`

`AURAENABLED`

###### Signature
```apex
public childObjectLabel
```

###### Type
String

---

##### `foreignKeyField`

`AURAENABLED`

###### Signature
```apex
public foreignKeyField
```

###### Type
String

#### Constructors
##### `ChildRelationshipInfo(relationship, childDescribe, foreignKeyDescribe)`

###### Signature
```apex
private ChildRelationshipInfo(Schema.ChildRelationship relationship, Schema.DescribeSObjectResult childDescribe, Schema.DescribeFieldResult foreignKeyDescribe)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| relationship | Schema.ChildRelationship |  |
| childDescribe | Schema.DescribeSObjectResult |  |
| foreignKeyDescribe | Schema.DescribeFieldResult |  |

#### Methods
##### `compareTo(other)`

###### Signature
```apex
public Integer compareTo(Object other)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| other | Object |  |

###### Return Type
**Integer**

### PicklistOption Class

#### Fields
##### `label`

`AURAENABLED`

###### Signature
```apex
public label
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
String

#### Constructors
##### `PicklistOption(label, value)`

###### Signature
```apex
private PicklistOption(String label, String value)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| label | String |  |
| value | String |  |

### UserQueueOption Class

**Implements**

Comparable

#### Fields
##### `id`

`AURAENABLED`

###### Signature
```apex
public id
```

###### Type
String

---

##### `label`

`AURAENABLED`

###### Signature
```apex
public label
```

###### Type
String

---

##### `entityType`

`AURAENABLED`

###### Signature
```apex
public entityType
```

###### Type
String

#### Constructors
##### `UserQueueOption(recordId, label, entityType)`

###### Signature
```apex
private UserQueueOption(String recordId, String label, String entityType)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| recordId | String |  |
| label | String |  |
| entityType | String |  |

#### Methods
##### `compareTo(other)`

###### Signature
```apex
public Integer compareTo(Object other)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| other | Object |  |

###### Return Type
**Integer**