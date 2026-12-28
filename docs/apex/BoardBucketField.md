<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardBucketField Class

A Bucket field: an ordered list of rules (a condition tree plus a label) that labels each row with the first rule it 
matches, else with the fallback bucket (default &quot;Other&quot;), or leaves the row out when the fallback excludes. 
 
Config shape: `{ id, label, rules: [{ label, condition, colour }], fallback: { label, exclude } }` , 1 to 25 rules. A 
rule `condition` uses the Base filter condition shape (one condition, or `{ logic, conditions[] }` with AND / OR 
groups); Widgets reference a Bucket field as `bucket:<id>` wherever they take a group or series field. 
 
Rules arrive as raw config ( `fromConfig` ); a query scope compiles each rule&#x27;s `condition` node and `soql` . Then a row 
gets its bucket in memory ( `labelOf` ), or each bucket becomes one `SOQL` predicate ( `predicates` ): bucket `i` is 
 `rule_i AND NOT(rule_1..i-1)` , OR&#x27;d across rules sharing a label; the fallback is `NOT(every rule)` .

## Class Diagram

```mermaid
graph LR
  BoardBucketField["BoardBucketField"]:::mainApexClass
  click BoardBucketField "../BoardBucketField/"
  BoardCondition["BoardCondition"]:::apexClass
  click BoardCondition "../BoardCondition/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardBucketFieldTest["BoardBucketFieldTest"]:::apexTestClass
  click BoardBucketFieldTest "../BoardBucketFieldTest/"
  BoardChartQueryBucketTest["BoardChartQueryBucketTest"]:::apexTestClass
  click BoardChartQueryBucketTest "../BoardChartQueryBucketTest/"
  BoardCrossObjectMeasures["BoardCrossObjectMeasures"]:::apexClass
  click BoardCrossObjectMeasures "../BoardCrossObjectMeasures/"
  BoardDataProviderRows["BoardDataProviderRows"]:::apexClass
  click BoardDataProviderRows "../BoardDataProviderRows/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardQueryServiceBucketFilterTest["BoardQueryServiceBucketFilterTest"]:::apexTestClass
  click BoardQueryServiceBucketFilterTest "../BoardQueryServiceBucketFilterTest/"
  BoardTableBucketColumns["BoardTableBucketColumns"]:::apexClass
  click BoardTableBucketColumns "../BoardTableBucketColumns/"
  BoardTableBucketGroup["BoardTableBucketGroup"]:::apexClass
  click BoardTableBucketGroup "../BoardTableBucketGroup/"
  BoardTableQuery["BoardTableQuery"]:::apexClass
  click BoardTableQuery "../BoardTableQuery/"

  BoardBucketField --> BoardCondition
  BoardBucketField --> BoardErrors

  BoardBucketFieldTest --> BoardBucketField
  BoardChartQueryBucketTest --> BoardBucketField
  BoardCrossObjectMeasures --> BoardBucketField
  BoardDataProviderRows --> BoardBucketField
  BoardDataProviders --> BoardBucketField
  BoardQueryService --> BoardBucketField
  BoardQueryServiceBucketFilterTest --> BoardBucketField
  BoardTableBucketColumns --> BoardBucketField
  BoardTableBucketGroup --> BoardBucketField
  BoardTableQuery --> BoardBucketField

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1 stroke:#4C9F70,stroke-width:4px;
linkStyle 2,3,4,5,6,7,8,9,10,11 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * A Bucket field: an ordered list of rules (a condition tree plus a label) that labels each row with the first rule it
 * matches, else with the fallback bucket (default "Other"), or leaves the row out when the fallback excludes.
 *
 * Config shape: `{ id, label, rules: [{ label, condition, colour }], fallback: { label, exclude } }`, 1 to 25 rules. A
 * rule `condition` uses the Base filter condition shape (one condition, or `{ logic, conditions[] }` with AND / OR
 * groups); Widgets reference a Bucket field as `bucket:<id>` wherever they take a group or series field.
 *
 * Rules arrive as raw config (`fromConfig`); a query scope compiles each rule's `condition` node and `soql`. Then a row
 * gets its bucket in memory (`labelOf`), or each bucket becomes one `SOQL` predicate (`predicates`): bucket `i` is
 * `rule_i AND NOT(rule_1..i-1)`, OR'd across rules sharing a label; the fallback is `NOT(every rule)`.
 */
public inherited sharing class BoardBucketField {
    public static final Integer MAX_RULES = 25;
    public static final String DEFAULT_FALLBACK_LABEL = 'Other';
    /** Prefix of a Bucket field reference in a group or series field (`bucket:<id>`). */
    public static final String REFERENCE_PREFIX = 'bucket:';
    /** The operator matching exactly the rows (empty fields aside) a predicate operator doesn't. */
    private static final Map<String, String> FLIPPED_OPERATORS = new Map<String, String>{
        'EQ' => 'NEQ',
        'NEQ' => 'EQ',
        'GT' => 'LTE',
        'GTE' => 'LT',
        'LT' => 'GTE',
        'LTE' => 'GT',
        'IN' => 'NOT_IN',
        'NOT_IN' => 'IN',
        'INCLUDES' => 'EXCLUDES',
        'EXCLUDES' => 'INCLUDES'
    };

    public String id;
    public String label;
    public List<Rule> rules;
    public String fallbackLabel;
    public Boolean excludeFallback;

    /** One rule: rows matching `condition` (and no earlier rule) get `label`. */
    public class Rule {
        public String label;
        /** Colour of the rule's bucket in charts (optional). */
        public String colour;
        /** The rule's condition as configured (compiled by a query scope into `condition` and `soql`). */
        public Object rawCondition;
        public BoardCondition.Node condition;
        /** The compiled `SOQL` of `condition`; when null, `predicates` compiles `condition` itself. */
        public String soql;

        public Rule(String label, BoardCondition.Node condition) {
            this.label = label;
            this.condition = condition;
        }
    }

    public BoardBucketField(String id, String label, List<Rule> rules, String fallbackLabel, Boolean excludeFallback) {
        this.id = id;
        this.label = label;
        this.rules = rules == null ? new List<Rule>() : rules;
        this.fallbackLabel = String.isBlank(fallbackLabel) ? DEFAULT_FALLBACK_LABEL : fallbackLabel.trim();
        this.excludeFallback = excludeFallback == true;
    }

    // ---------------------------------------------------------------------------------------------------------
    // Evaluation
    // ---------------------------------------------------------------------------------------------------------

    /** The bucket of `row` (path to value): the first matching rule's label, the fallback label, or null (excluded). */
    public String labelOf(Map<String, Object> row) {
        for (Rule rule : rules) {
            if (rule.condition.evaluate(row)) {
                return rule.label;
            }
        }
        return excludeFallback ? null : fallbackLabel;
    }

    /** Every field path the compiled rule conditions read, once each in rule order (the row keys `labelOf` needs). */
    public List<String> paths() {
        List<String> ordered = new List<String>();
        for (Rule rule : rules) {
            collectPaths(rule.condition, ordered);
        }
        return ordered;
    }

    private static void collectPaths(BoardCondition.Node node, List<String> ordered) {
        if (node instanceof BoardCondition.Junction) {
            for (BoardCondition.Node child : ((BoardCondition.Junction) node).children) {
                collectPaths(child, ordered);
            }
            return;
        }
        String path = ((BoardCondition.Predicate) node).path;
        if (!ordered.contains(path)) {
            ordered.add(path);
        }
    }

    /** Every bucket label once, in rule order, then the fallback label unless excluded. */
    public List<String> labels() {
        List<String> ordered = new List<String>();
        Set<String> seen = new Set<String>();
        for (Rule rule : rules) {
            if (seen.add(rule.label)) {
                ordered.add(rule.label);
            }
        }
        if (!excludeFallback && seen.add(fallbackLabel)) {
            ordered.add(fallbackLabel);
        }
        return ordered;
    }

    /** One `SOQL` predicate per bucket label (see the class comment); values bind through `binder`. */
    public Map<String, String> predicates(BoardCondition.Binder binder) {
        List<String> ruleSoql = new List<String>();
        for (Rule rule : rules) {
            ruleSoql.add(rule.soql != null ? rule.soql : rule.condition.toSoql(binder));
        }
        List<String> negatedSoql = new List<String>();
        for (Rule rule : rules) {
            negatedSoql.add(negate(rule.condition, binder));
        }
        Map<String, List<String>> alternatives = new Map<String, List<String>>();
        for (Integer i = 0; i < rules.size(); i++) {
            List<String> parts = new List<String>{ ruleSoql[i] };
            for (Integer j = 0; j < i; j++) {
                parts.add(negatedSoql[j]);
            }
            addAlternative(alternatives, rules[i].label, parts);
        }
        if (!excludeFallback) {
            addAlternative(alternatives, fallbackLabel, negatedSoql);
        }
        Map<String, String> predicates = new Map<String, String>();
        for (String bucketLabel : alternatives.keySet()) {
            List<String> options = alternatives.get(bucketLabel);
            predicates.put(bucketLabel, options.size() == 1 ? options[0] : '(' + String.join(options, ') OR (') + ')');
        }
        return predicates;
    }

    /**
     * `SOQL` for "`node` does not match" with the in-memory semantics: AND / OR negate by De Morgan; a predicate flips
     * its operator (`NOT (...)` for `LIKE` and relative dates) and states the empty-field case explicitly, so a row
     * whose field is empty lands in the same bucket in `SOQL` as in `labelOf`.
     */
    private static String negate(BoardCondition.Node node, BoardCondition.Binder binder) {
        if (node instanceof BoardCondition.Junction) {
            BoardCondition.Junction junction = (BoardCondition.Junction) node;
            List<String> negated = new List<String>();
            for (BoardCondition.Node child : junction.children) {
                negated.add(negate(child, binder));
            }
            if (negated.size() == 1) {
                return negated[0];
            }
            return '(' + String.join(negated, junction.logic == 'AND' ? ') OR (' : ') AND (') + ')';
        }
        BoardCondition.Predicate predicate = (BoardCondition.Predicate) node;
        String flipped = FLIPPED_OPERATORS.get(predicate.operator);
        String negated = flipped == null
            ? 'NOT (' + predicate.toSoql(binder) + ')'
            : BoardCondition.field(predicate.filterId, predicate.path, flipped, predicate.values).toSoql(binder);
        // Evaluated against an empty row, the predicate tells whether it matches a row whose field is empty.
        return predicate.evaluate(new Map<String, Object>())
            ? '(' + negated + ') AND (' + predicate.path + ' != null)'
            : '(' + negated + ') OR (' + predicate.path + ' = null)';
    }

    /**
     * The Bucket filter condition keeping the rows in any of `selectedLabels`' buckets (the filter `filterId`): bucket
     * `i` is `rule_i AND NOT(rule_1..i-1)`, OR'd across selections; the fallback is `NOT(every rule)`. A label the
     * Bucket field doesn't have (or an excluded fallback) keeps no rows. Rules must be compiled first.
     */
    public Selection selection(String filterId, Set<String> selectedLabels) {
        return new Selection(this, filterId, selectedLabels);
    }

    /** A Bucket filter as a condition node: `SOQL` from `predicates`, in memory from `labelOf`, so both agree. */
    public class Selection extends BoardCondition.Node {
        public BoardBucketField bucketField;
        public String filterId;
        public Set<String> selectedLabels;

        public Selection(BoardBucketField bucketField, String filterId, Set<String> selectedLabels) {
            this.bucketField = bucketField;
            this.filterId = filterId;
            this.selectedLabels = selectedLabels == null ? new Set<String>() : selectedLabels;
        }

        /** The selected labels the Bucket field has, in bucket order. */
        public List<String> labels() {
            List<String> ordered = new List<String>();
            for (String bucketLabel : bucketField.labels()) {
                if (selectedLabels.contains(bucketLabel)) {
                    ordered.add(bucketLabel);
                }
            }
            return ordered;
        }

        public override String toSoql(BoardCondition.Binder binder) {
            List<String> ordered = labels();
            if (ordered.isEmpty()) {
                // No bucket selected that the Bucket field has: no row matches.
                return 'Id = null';
            }
            Map<String, String> bucketPredicates = bucketField.predicates(binder);
            List<String> options = new List<String>();
            for (String bucketLabel : ordered) {
                options.add(bucketPredicates.get(bucketLabel));
            }
            return options.size() == 1 ? options[0] : '(' + String.join(options, ') OR (') + ')';
        }

        public override Boolean evaluate(Map<String, Object> row) {
            String bucketLabel = bucketField.labelOf(row);
            return bucketLabel != null && selectedLabels.contains(bucketLabel);
        }
    }

    private static void addAlternative(Map<String, List<String>> alternatives, String bucketLabel, List<String> parts) {
        if (!alternatives.containsKey(bucketLabel)) {
            alternatives.put(bucketLabel, new List<String>());
        }
        alternatives.get(bucketLabel).add('(' + String.join(parts, ') AND (') + ')');
    }

    // ---------------------------------------------------------------------------------------------------------
    // Config
    // ---------------------------------------------------------------------------------------------------------

    /** The Bucket field id a group or series field references (`bucket:<id>`), or null for a plain field path. */
    public static String referencedId(String fieldReference) {
        if (fieldReference == null || !fieldReference.trim().startsWithIgnoreCase(REFERENCE_PREFIX)) {
            return null;
        }
        return fieldReference.trim().substring(REFERENCE_PREFIX.length()).trim();
    }

    /** The Bucket field `id` among a Widget's `bucketFields` configs, parsed; a config error when there is none. */
    public static BoardBucketField find(List<Object> rawBucketFields, String id) {
        return find(rawBucketFields, null, id);
    }

    /**
     * The Bucket field `id` among a Widget's own `bucketFields` configs, else among the Board-level ones its Board's
     * Filter widget defines (`boardBucketFields`), parsed; a config error when neither has it.
     */
    public static BoardBucketField find(List<Object> widgetBucketFields, List<Object> boardBucketFields, String id) {
        Object raw = configWithId(widgetBucketFields, id);
        if (raw == null) {
            raw = configWithId(boardBucketFields, id);
        }
        if (raw == null) {
            throw configError(
                'Unknown Bucket field "' +
                    id +
                    '". Define it in the Widget\'s Bucket fields or in the Board\'s Filter widget.',
                id
            );
        }
        return fromConfig(raw);
    }

    private static Object configWithId(List<Object> rawBucketFields, String id) {
        if (rawBucketFields != null && id != null) {
            for (Object raw : rawBucketFields) {
                if (raw instanceof Map<String, Object> && id.equals(text(((Map<String, Object>) raw).get('id')))) {
                    return raw;
                }
            }
        }
        return null;
    }

    /** Parses and validates one Bucket field config (rule conditions stay raw until a query scope compiles them). */
    public static BoardBucketField fromConfig(Object raw) {
        if (!(raw instanceof Map<String, Object>)) {
            throw configError('Each Bucket field must be an object.', null);
        }
        Map<String, Object> source = (Map<String, Object>) raw;
        String id = text(source.get('id'));
        if (id == null) {
            throw configError('A Bucket field needs an id.', null);
        }
        String label = text(source.get('label'));
        Object rawRules = source.get('rules');
        List<Object> ruleConfigs = rawRules instanceof List<Object> ? (List<Object>) rawRules : new List<Object>();
        if (ruleConfigs.isEmpty()) {
            throw configError('Bucket field "' + displayName(id, label) + '" needs at least one rule.', id);
        }
        if (ruleConfigs.size() > MAX_RULES) {
            throw configError(
                'Bucket field "' +
                    displayName(id, label) +
                    '" has ' +
                    ruleConfigs.size() +
                    ' rules; at most ' +
                    MAX_RULES +
                    ' are allowed.',
                id
            );
        }
        List<Rule> rules = new List<Rule>();
        for (Integer i = 0; i < ruleConfigs.size(); i++) {
            rules.add(parseRule(ruleConfigs[i], i, displayName(id, label), id));
        }
        String fallbackLabel;
        Boolean exclude = false;
        if (source.get('fallback') instanceof Map<String, Object>) {
            Map<String, Object> fallback = (Map<String, Object>) source.get('fallback');
            fallbackLabel = text(fallback.get('label'));
            exclude = fallback.get('exclude') == true;
        }
        return new BoardBucketField(id, label, rules, fallbackLabel, exclude);
    }

    /** The error a formula field gets as a category or series field: it can't be grouped, a Bucket field can. */
    public static String formulaGroupingMessage(String fieldPath) {
        return 'Formula fields can\'t be used to group or split a chart (' +
            fieldPath +
            '). Define a Bucket field with the same logic instead; its rules can reference a formula checkbox.';
    }

    private static Rule parseRule(Object raw, Integer index, String bucketName, String id) {
        String position = 'Rule ' + (index + 1) + ' of Bucket field "' + bucketName + '"';
        if (!(raw instanceof Map<String, Object>)) {
            throw configError(position + ' must be an object.', id);
        }
        Map<String, Object> source = (Map<String, Object>) raw;
        String ruleLabel = text(source.get('label'));
        if (ruleLabel == null) {
            throw configError(position + ' needs a label.', id);
        }
        Object condition = source.get('condition');
        if (!(condition instanceof Map<String, Object>) || !hasConditions((Map<String, Object>) condition)) {
            throw configError(position + ' ("' + ruleLabel + '") has no conditions.', id);
        }
        Rule rule = new Rule(ruleLabel, null);
        rule.colour = text(source.get('colour'));
        rule.rawCondition = condition;
        return rule;
    }

    /** A single condition, or a group with at least one condition. */
    private static Boolean hasConditions(Map<String, Object> condition) {
        if (!condition.containsKey('conditions')) {
            return true;
        }
        Object children = condition.get('conditions');
        return children instanceof List<Object> && !((List<Object>) children).isEmpty();
    }

    private static String displayName(String id, String label) {
        return label == null ? id : label;
    }

    private static String text(Object value) {
        return value == null || String.isBlank(String.valueOf(value)) ? null : String.valueOf(value).trim();
    }

    private static BoardErrors.BoardException configError(String message, String id) {
        return BoardErrors.error(BoardErrors.CONFIG_ERROR, message, null, id == null ? null : REFERENCE_PREFIX + id);
    }
}
```

## Fields
### `MAX_RULES`

#### Signature
```apex
public static final MAX_RULES
```

#### Type
Integer

---

### `DEFAULT_FALLBACK_LABEL`

#### Signature
```apex
public static final DEFAULT_FALLBACK_LABEL
```

#### Type
String

---

### `REFERENCE_PREFIX`

Prefix of a Bucket field reference in a group or series field ( `bucket:<id>` ).

#### Signature
```apex
public static final REFERENCE_PREFIX
```

#### Type
String

---

### `FLIPPED_OPERATORS`

The operator matching exactly the rows (empty fields aside) a predicate operator doesn&#x27;t.

#### Signature
```apex
private static final FLIPPED_OPERATORS
```

#### Type
Map<String,String>

---

### `id`

#### Signature
```apex
public id
```

#### Type
String

---

### `label`

#### Signature
```apex
public label
```

#### Type
String

---

### `rules`

#### Signature
```apex
public rules
```

#### Type
List<Rule>

---

### `fallbackLabel`

#### Signature
```apex
public fallbackLabel
```

#### Type
String

---

### `excludeFallback`

#### Signature
```apex
public excludeFallback
```

#### Type
Boolean

## Constructors
### `BoardBucketField(id, label, rules, fallbackLabel, excludeFallback)`

#### Signature
```apex
public BoardBucketField(String id, String label, List<Rule> rules, String fallbackLabel, Boolean excludeFallback)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| id | String |  |
| label | String |  |
| rules | List<Rule> |  |
| fallbackLabel | String |  |
| excludeFallback | Boolean |  |

## Methods
### `labelOf(row)`

The bucket of `row` (path to value): the first matching rule&#x27;s label, the fallback label, or null (excluded).

#### Signature
```apex
public String labelOf(Map<String,Object> row)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| row | Map<String,Object> |  |

#### Return Type
**String**

---

### `paths()`

Every field path the compiled rule conditions read, once each in rule order (the row keys `labelOf` needs).

#### Signature
```apex
public List<String> paths()
```

#### Return Type
**List<String>**

---

### `collectPaths(node, ordered)`

#### Signature
```apex
private static void collectPaths(BoardCondition.Node node, List<String> ordered)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| node | BoardCondition.Node |  |
| ordered | List<String> |  |

#### Return Type
**void**

---

### `labels()`

Every bucket label once, in rule order, then the fallback label unless excluded.

#### Signature
```apex
public List<String> labels()
```

#### Return Type
**List<String>**

---

### `predicates(binder)`

One `SOQL` predicate per bucket label (see the class comment); values bind through `binder` .

#### Signature
```apex
public Map<String,String> predicates(BoardCondition.Binder binder)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| binder | BoardCondition.Binder |  |

#### Return Type
**Map<String,String>**

---

### `negate(node, binder)`

`SOQL` for &quot; `node` does not match&quot; with the in-memory semantics: AND / OR negate by De Morgan; a predicate flips 
its operator ( `NOT (...)` for `LIKE` and relative dates) and states the empty-field case explicitly, so a row 
whose field is empty lands in the same bucket in `SOQL` as in `labelOf` .

#### Signature
```apex
private static String negate(BoardCondition.Node node, BoardCondition.Binder binder)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| node | BoardCondition.Node |  |
| binder | BoardCondition.Binder |  |

#### Return Type
**String**

---

### `selection(filterId, selectedLabels)`

The Bucket filter condition keeping the rows in any of `selectedLabels` &#x27; buckets (the filter `filterId` ): bucket 
 `i` is `rule_i AND NOT(rule_1..i-1)` , OR&#x27;d across selections; the fallback is `NOT(every rule)` . A label the 
Bucket field doesn&#x27;t have (or an excluded fallback) keeps no rows. Rules must be compiled first.

#### Signature
```apex
public Selection selection(String filterId, Set<String> selectedLabels)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| filterId | String |  |
| selectedLabels | Set<String> |  |

#### Return Type
**Selection**

---

### `addAlternative(alternatives, bucketLabel, parts)`

#### Signature
```apex
private static void addAlternative(Map<String,List<String>> alternatives, String bucketLabel, List<String> parts)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| alternatives | Map<String,List<String>> |  |
| bucketLabel | String |  |
| parts | List<String> |  |

#### Return Type
**void**

---

### `referencedId(fieldReference)`

The Bucket field id a group or series field references ( `bucket:<id>` ), or null for a plain field path.

#### Signature
```apex
public static String referencedId(String fieldReference)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| fieldReference | String |  |

#### Return Type
**String**

---

### `find(rawBucketFields, id)`

The Bucket field `id` among a Widget&#x27;s `bucketFields` configs, parsed; a config error when there is none.

#### Signature
```apex
public static BoardBucketField find(List<Object> rawBucketFields, String id)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawBucketFields | List<Object> |  |
| id | String |  |

#### Return Type
**[BoardBucketField](BoardBucketField.md)**

---

### `find(widgetBucketFields, boardBucketFields, id)`

The Bucket field `id` among a Widget&#x27;s own `bucketFields` configs, else among the Board-level ones its Board&#x27;s 
Filter widget defines ( `boardBucketFields` ), parsed; a config error when neither has it.

#### Signature
```apex
public static BoardBucketField find(List<Object> widgetBucketFields, List<Object> boardBucketFields, String id)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| widgetBucketFields | List<Object> |  |
| boardBucketFields | List<Object> |  |
| id | String |  |

#### Return Type
**[BoardBucketField](BoardBucketField.md)**

---

### `configWithId(rawBucketFields, id)`

#### Signature
```apex
private static Object configWithId(List<Object> rawBucketFields, String id)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rawBucketFields | List<Object> |  |
| id | String |  |

#### Return Type
**Object**

---

### `fromConfig(raw)`

Parses and validates one Bucket field config (rule conditions stay raw until a query scope compiles them).

#### Signature
```apex
public static BoardBucketField fromConfig(Object raw)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| raw | Object |  |

#### Return Type
**[BoardBucketField](BoardBucketField.md)**

---

### `formulaGroupingMessage(fieldPath)`

The error a formula field gets as a category or series field: it can&#x27;t be grouped, a Bucket field can.

#### Signature
```apex
public static String formulaGroupingMessage(String fieldPath)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| fieldPath | String |  |

#### Return Type
**String**

---

### `parseRule(raw, index, bucketName, id)`

#### Signature
```apex
private static Rule parseRule(Object raw, Integer index, String bucketName, String id)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| raw | Object |  |
| index | Integer |  |
| bucketName | String |  |
| id | String |  |

#### Return Type
**Rule**

---

### `hasConditions(condition)`

A single condition, or a group with at least one condition.

#### Signature
```apex
private static Boolean hasConditions(Map<String,Object> condition)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| condition | Map<String,Object> |  |

#### Return Type
**Boolean**

---

### `displayName(id, label)`

#### Signature
```apex
private static String displayName(String id, String label)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| id | String |  |
| label | String |  |

#### Return Type
**String**

---

### `text(value)`

#### Signature
```apex
private static String text(Object value)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| value | Object |  |

#### Return Type
**String**

---

### `configError(message, id)`

#### Signature
```apex
private static BoardErrors.BoardException configError(String message, String id)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| message | String |  |
| id | String |  |

#### Return Type
**BoardErrors.BoardException**

## Classes
### Rule Class

One rule: rows matching `condition` (and no earlier rule) get `label` .

#### Fields
##### `label`

###### Signature
```apex
public label
```

###### Type
String

---

##### `colour`

Colour of the rule&#x27;s bucket in charts (optional).

###### Signature
```apex
public colour
```

###### Type
String

---

##### `rawCondition`

The rule&#x27;s condition as configured (compiled by a query scope into `condition` and `soql` ).

###### Signature
```apex
public rawCondition
```

###### Type
Object

---

##### `condition`

###### Signature
```apex
public condition
```

###### Type
BoardCondition.Node

---

##### `soql`

The compiled `SOQL` of `condition` ; when null, `predicates` compiles `condition` itself.

###### Signature
```apex
public soql
```

###### Type
String

#### Constructors
##### `Rule(label, condition)`

###### Signature
```apex
public Rule(String label, BoardCondition.Node condition)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| label | String |  |
| condition | BoardCondition.Node |  |

### Selection Class

A Bucket filter as a condition node: `SOQL` from `predicates` , in memory from `labelOf` , so both agree.

#### Fields
##### `bucketField`

###### Signature
```apex
public bucketField
```

###### Type
[BoardBucketField](BoardBucketField.md)

---

##### `filterId`

###### Signature
```apex
public filterId
```

###### Type
String

---

##### `selectedLabels`

###### Signature
```apex
public selectedLabels
```

###### Type
Set<String>

#### Constructors
##### `Selection(bucketField, filterId, selectedLabels)`

###### Signature
```apex
public Selection(BoardBucketField bucketField, String filterId, Set<String> selectedLabels)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| bucketField | [BoardBucketField](BoardBucketField.md) |  |
| filterId | String |  |
| selectedLabels | Set<String> |  |

#### Methods
##### `labels()`

The selected labels the Bucket field has, in bucket order.

###### Signature
```apex
public List<String> labels()
```

###### Return Type
**List<String>**

---

##### `toSoql(binder)`

###### Signature
```apex
public override String toSoql(BoardCondition.Binder binder)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| binder | BoardCondition.Binder |  |

###### Return Type
**String**

---

##### `evaluate(row)`

###### Signature
```apex
public override Boolean evaluate(Map<String,Object> row)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| row | Map<String,Object> |  |

###### Return Type
**Boolean**