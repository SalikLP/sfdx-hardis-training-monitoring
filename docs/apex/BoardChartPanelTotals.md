<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardChartPanelTotals Class

Panel totals of Small multiples: each Panel&#x27;s value per Measure over every row of that Panel, whatever max 
categories cut. They feed the Panel headline (one hidden Measure shown in each Panel header, 
 `panelHeadlineMeasure` ) and per-panel Reference lines (drawn at the Panel&#x27;s value, not the Widget&#x27;s). 
 
Totals are asked for only with a Panel field and a Panel headline or a Reference line ( `isNeeded` ). The SOQL tier 
queries them grouped by the Panel field alone, one query per Measure condition group (exact for every aggregate, 
each Measure under its own Measure condition); the cursor tier merges them from the running partials per Panel 
( `fromRows` ). A Formula measure is evaluated on its inputs&#x27; Panel totals; a Share of total has no Panel total 
(null).

## Class Diagram

```mermaid
graph LR
  BoardChartPanelTotals["BoardChartPanelTotals"]:::mainApexClass
  click BoardChartPanelTotals "../BoardChartPanelTotals/"
  BoardChartEngine["BoardChartEngine"]:::apexClass
  click BoardChartEngine "../BoardChartEngine/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCurrencyConverter["BoardCurrencyConverter"]:::apexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"
  BoardFormulaMeasures["BoardFormulaMeasures"]:::apexClass
  click BoardFormulaMeasures "../BoardFormulaMeasures/"
  BoardChartQueryBucketPanelTest["BoardChartQueryBucketPanelTest"]:::apexTestClass
  click BoardChartQueryBucketPanelTest "../BoardChartQueryBucketPanelTest/"
  BoardChartQueryGroupCapTest["BoardChartQueryGroupCapTest"]:::apexTestClass
  click BoardChartQueryGroupCapTest "../BoardChartQueryGroupCapTest/"
  BoardChartQueryPanelTotalsTest["BoardChartQueryPanelTotalsTest"]:::apexTestClass
  click BoardChartQueryPanelTotalsTest "../BoardChartQueryPanelTotalsTest/"
  BoardCrossObjectMeasures["BoardCrossObjectMeasures"]:::apexClass
  click BoardCrossObjectMeasures "../BoardCrossObjectMeasures/"
  BoardCrossObjectMeasuresTest["BoardCrossObjectMeasuresTest"]:::apexTestClass
  click BoardCrossObjectMeasuresTest "../BoardCrossObjectMeasuresTest/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"

  BoardChartPanelTotals --> BoardChartEngine
  BoardChartPanelTotals --> BoardChartQuery
  BoardChartPanelTotals --> BoardCurrencyConverter
  BoardChartPanelTotals --> BoardFormula
  BoardChartPanelTotals --> BoardFormulaMeasures

  BoardChartQuery --> BoardChartPanelTotals
  BoardChartQueryBucketPanelTest --> BoardChartPanelTotals
  BoardChartQueryGroupCapTest --> BoardChartPanelTotals
  BoardChartQueryPanelTotalsTest --> BoardChartPanelTotals
  BoardCrossObjectMeasures --> BoardChartPanelTotals
  BoardCrossObjectMeasuresTest --> BoardChartPanelTotals
  BoardQueryService --> BoardChartPanelTotals

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3,4 stroke:#4C9F70,stroke-width:4px;
linkStyle 5,6,7,8,9,10,11 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Panel totals of Small multiples: each Panel's value per Measure over every row of that Panel, whatever max
 * categories cut. They feed the Panel headline (one hidden Measure shown in each Panel header,
 * `panelHeadlineMeasure`) and per-panel Reference lines (drawn at the Panel's value, not the Widget's).
 *
 * Totals are asked for only with a Panel field and a Panel headline or a Reference line (`isNeeded`). The SOQL tier
 * queries them grouped by the Panel field alone, one query per Measure condition group (exact for every aggregate,
 * each Measure under its own Measure condition); the cursor tier merges them from the running partials per Panel
 * (`fromRows`). A Formula measure is evaluated on its inputs' Panel totals; a Share of total has no Panel total
 * (null).
 */
public with sharing class BoardChartPanelTotals {
    /** Request key: index of the Measure shown as the Panel headline (a hidden Measure); absent without one. */
    public static final String HEADLINE_KEY = 'panelHeadlineMeasure';

    /** One Panel's total per Measure, in Measure order. */
    public class PanelTotal {
        @AuraEnabled
        public String panelKey;
        /** One per Measure, in the Display currency; null for a Share of total or a Panel without rows. */
        @AuraEnabled
        public List<Decimal> values = new List<Decimal>();
    }

    /** True when the request draws Small multiples with a Panel headline or a Reference line. */
    public static Boolean isNeeded(Map<String, Object> request) {
        if (!BoardChartQuery.hasPanelField(request)) {
            return false;
        }
        Object headline = request.get(HEADLINE_KEY);
        Boolean hasHeadline = headline != null && String.isNotBlank(String.valueOf(headline));
        return hasHeadline || BoardChartQuery.usesReferenceLines(request);
    }

    /**
     * Queried Measures' totals per Panel key, merged from grouped rows. Cursor partials merge exactly for every
     * aggregate; final SOQL values only for COUNT/SUM/MIN/MAX (else null). Without `includeBlank` the "(Blank)"
     * category and Panel stay out, as in the chart.
     */
    public static Map<String, List<Decimal>> fromRows(
        List<String> aggregateFunctions,
        List<BoardChartEngine.GroupedRow> rows,
        Boolean includeBlank
    ) {
        Map<String, List<BoardChartEngine.GroupedRow>> rowsByPanel = new Map<String, List<BoardChartEngine.GroupedRow>>();
        for (BoardChartEngine.GroupedRow row : rows) {
            if (row.panelValue == null && !includeBlank) {
                continue;
            }
            String key = keyOf(row.panelValue);
            if (!rowsByPanel.containsKey(key)) {
                rowsByPanel.put(key, new List<BoardChartEngine.GroupedRow>());
            }
            rowsByPanel.get(key).add(row);
        }
        Map<String, List<Decimal>> totals = new Map<String, List<Decimal>>();
        for (String key : rowsByPanel.keySet()) {
            totals.put(key, BoardChartEngine.overallValues(aggregateFunctions, rowsByPanel.get(key), includeBlank));
        }
        return totals;
    }

    /**
     * The Panel totals of the shaped `panels`, in Panel order: `queriedTotals` (queried Measures, corporate amounts)
     * widened to the Measures list with each Formula measure evaluated on them, then converted to each Measure's
     * Display currency (`currencyIsoCodes`). `isShare` per Measure: a Share of total gets null.
     */
    public static List<PanelTotal> forPanels(
        List<BoardChartEngine.ChartKey> panels,
        Map<String, List<Decimal>> queriedTotals,
        BoardFormulaMeasures.ChartPlan formulas,
        List<String> currencyIsoCodes,
        List<Boolean> isShare,
        BoardCurrencyConverter converter
    ) {
        List<PanelTotal> result = new List<PanelTotal>();
        for (BoardChartEngine.ChartKey panel : panels) {
            List<Decimal> queried = queriedTotals.get(panel.key);
            List<Decimal> values = formulas.widen(queried == null ? new List<Decimal>() : queried);
            PanelTotal total = new PanelTotal();
            total.panelKey = panel.key;
            for (Integer i = 0; i < values.size(); i++) {
                String isoCode = currencyIsoCodes != null && i < currencyIsoCodes.size() ? currencyIsoCodes[i] : null;
                Boolean share = isShare != null && i < isShare.size() && isShare[i];
                total.values.add(share ? null : (Decimal) converter.fromCorporate(values[i], isoCode));
            }
            result.add(total);
        }
        return result;
    }

    private static String keyOf(String value) {
        return value == null ? BoardChartEngine.BLANK_KEY : value;
    }
}
```

## Fields
### `HEADLINE_KEY`

Request key: index of the Measure shown as the Panel headline (a hidden Measure); absent without one.

#### Signature
```apex
public static final HEADLINE_KEY
```

#### Type
String

## Methods
### `isNeeded(request)`

True when the request draws Small multiples with a Panel headline or a Reference line.

#### Signature
```apex
public static Boolean isNeeded(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**Boolean**

---

### `fromRows(aggregateFunctions, rows, includeBlank)`

Queried Measures&#x27; totals per Panel key, merged from grouped rows. Cursor partials merge exactly for every 
aggregate; final SOQL values only for COUNT/SUM/MIN/MAX (else null). Without `includeBlank` the &quot;(Blank)&quot; 
category and Panel stay out, as in the chart.

#### Signature
```apex
public static Map<String,List<Decimal>> fromRows(List<String> aggregateFunctions, List<BoardChartEngine.GroupedRow> rows, Boolean includeBlank)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| aggregateFunctions | List<String> |  |
| rows | List<BoardChartEngine.GroupedRow> |  |
| includeBlank | Boolean |  |

#### Return Type
**Map<String,List<Decimal>>**

---

### `forPanels(panels, queriedTotals, formulas, currencyIsoCodes, isShare, converter)`

The Panel totals of the shaped `panels` , in Panel order: `queriedTotals` (queried Measures, corporate amounts) 
widened to the Measures list with each Formula measure evaluated on them, then converted to each Measure&#x27;s 
Display currency ( `currencyIsoCodes` ). `isShare` per Measure: a Share of total gets null.

#### Signature
```apex
public static List<PanelTotal> forPanels(List<BoardChartEngine.ChartKey> panels, Map<String,List<Decimal>> queriedTotals, BoardFormulaMeasures.ChartPlan formulas, List<String> currencyIsoCodes, List<Boolean> isShare, BoardCurrencyConverter converter)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| panels | List<BoardChartEngine.ChartKey> |  |
| queriedTotals | Map<String,List<Decimal>> |  |
| formulas | BoardFormulaMeasures.ChartPlan |  |
| currencyIsoCodes | List<String> |  |
| isShare | List<Boolean> |  |
| converter | [BoardCurrencyConverter](BoardCurrencyConverter.md) |  |

#### Return Type
**List<PanelTotal>**

---

### `keyOf(value)`

#### Signature
```apex
private static String keyOf(String value)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| value | String |  |

#### Return Type
**String**

## Classes
### PanelTotal Class

One Panel&#x27;s total per Measure, in Measure order.

#### Fields
##### `panelKey`

`AURAENABLED`

###### Signature
```apex
public panelKey
```

###### Type
String

---

##### `values`

`AURAENABLED`

One per Measure, in the Display currency; null for a Share of total or a Panel without rows.

###### Signature
```apex
public values
```

###### Type
List<Decimal>