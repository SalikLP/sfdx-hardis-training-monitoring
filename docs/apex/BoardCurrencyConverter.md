<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardCurrencyConverter Class

Converts currency amounts between ISO codes with the org&#x27;s static `CurrencyType` rates. 
 
- One step: `amount ÷ rate[from] × rate[to]` (the corporate currency has rate 1), kept at `CONVERSION_SCALE` 
decimal places (half-even) so per-row conversions can be summed without drifting. No `convertCurrency()` : it 
only targets the running user&#x27;s personal currency. 
- Rates are read once per request ( `forRequest` ) in User Mode. Dated exchange rates are not used. Inactive 
currencies keep converting (records can still carry them); an unknown ISO code fails with `QUERY_ERROR` . 
- Single-currency orgs: a no-op ( `isMultiCurrency() == false` ). `CurrencyType` and `CurrencyIsoCode` exist only 
in multi-currency orgs, so they are referenced dynamically. 
- Display currency: every query request carries `displayCurrency` (default: the viewer&#x27;s currency). Aggregates come 
back from SOQL (and from the cursor tier, via `toCorporate` ) in the corporate currency; the `toDisplay` overloads 
convert SUM/AVG/MIN/MAX of currency fields to the Display currency and stamp its ISO code on the result. Counts, 
percentages and other values never convert and carry no ISO code. Single-currency orgs: the org currency. 
- Table: currency columns carry the Display currency ( `stampTableColumns` ); each row&#x27;s currency cells are converted 
from the record&#x27;s own `CurrencyIsoCode` ( `rowToDisplay` ) and the whole-scope Total row from corporate. 
- Config currency: the request&#x27;s `configCurrency` (default: corporate), the currency Admin-entered amounts are 
written in. Base filter amounts on currency fields compile to ISO literals in it ( `configAmountBound` ); Metric 
thresholds ( `thresholdAmounts` ) come back converted to the Display currency ( `configToDisplay` ). 
- Amount range filters: end-user bounds on currency fields are typed in the Display currency and emitted as 
validated ISO literals ( `displayAmountBound` ), never as a currency `HAVING` .

## Class Diagram

```mermaid
graph LR
  BoardCurrencyConverter["BoardCurrencyConverter"]:::mainApexClass
  click BoardCurrencyConverter "../BoardCurrencyConverter/"
  BoardAveragePerRecord["BoardAveragePerRecord"]:::apexClass
  click BoardAveragePerRecord "../BoardAveragePerRecord/"
  BoardChartEngine["BoardChartEngine"]:::apexClass
  click BoardChartEngine "../BoardChartEngine/"
  BoardChartQuery["BoardChartQuery"]:::apexClass
  click BoardChartQuery "../BoardChartQuery/"
  BoardCondition["BoardCondition"]:::apexClass
  click BoardCondition "../BoardCondition/"
  BoardErrors["BoardErrors"]:::apexClass
  click BoardErrors "../BoardErrors/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"
  BoardFormulaMeasures["BoardFormulaMeasures"]:::apexClass
  click BoardFormulaMeasures "../BoardFormulaMeasures/"
  BoardQueryService["BoardQueryService"]:::apexClass
  click BoardQueryService "../BoardQueryService/"
  BoardTableEngine["BoardTableEngine"]:::apexClass
  click BoardTableEngine "../BoardTableEngine/"
  BoardChartPanelTotals["BoardChartPanelTotals"]:::apexClass
  click BoardChartPanelTotals "../BoardChartPanelTotals/"
  BoardConfigCurrencyTest["BoardConfigCurrencyTest"]:::apexTestClass
  click BoardConfigCurrencyTest "../BoardConfigCurrencyTest/"
  BoardCurrencyConverterTest["BoardCurrencyConverterTest"]:::apexTestClass
  click BoardCurrencyConverterTest "../BoardCurrencyConverterTest/"
  BoardCurrencyDisplayTest["BoardCurrencyDisplayTest"]:::apexTestClass
  click BoardCurrencyDisplayTest "../BoardCurrencyDisplayTest/"
  BoardCurrencyRangeFilterTest["BoardCurrencyRangeFilterTest"]:::apexTestClass
  click BoardCurrencyRangeFilterTest "../BoardCurrencyRangeFilterTest/"
  BoardCurrencyTableSummariesTest["BoardCurrencyTableSummariesTest"]:::apexTestClass
  click BoardCurrencyTableSummariesTest "../BoardCurrencyTableSummariesTest/"
  BoardCurrencyTableTest["BoardCurrencyTableTest"]:::apexTestClass
  click BoardCurrencyTableTest "../BoardCurrencyTableTest/"
  BoardDataProviderCurrencyTest["BoardDataProviderCurrencyTest"]:::apexTestClass
  click BoardDataProviderCurrencyTest "../BoardDataProviderCurrencyTest/"
  BoardDataProviderRequest["BoardDataProviderRequest"]:::apexClass
  click BoardDataProviderRequest "../BoardDataProviderRequest/"
  BoardDataProviders["BoardDataProviders"]:::apexClass
  click BoardDataProviders "../BoardDataProviders/"
  BoardFormulaCurrency["BoardFormulaCurrency"]:::apexClass
  click BoardFormulaCurrency "../BoardFormulaCurrency/"
  BoardFormulaCurrencyTest["BoardFormulaCurrencyTest"]:::apexTestClass
  click BoardFormulaCurrencyTest "../BoardFormulaCurrencyTest/"
  BoardMeasureCurrencyTest["BoardMeasureCurrencyTest"]:::apexTestClass
  click BoardMeasureCurrencyTest "../BoardMeasureCurrencyTest/"
  BoardMetricQuery["BoardMetricQuery"]:::apexClass
  click BoardMetricQuery "../BoardMetricQuery/"
  BoardQueryServiceCurrencyTest["BoardQueryServiceCurrencyTest"]:::apexTestClass
  click BoardQueryServiceCurrencyTest "../BoardQueryServiceCurrencyTest/"
  BoardTableAggregate["BoardTableAggregate"]:::apexClass
  click BoardTableAggregate "../BoardTableAggregate/"
  BoardTableAggregateCursor["BoardTableAggregateCursor"]:::apexClass
  click BoardTableAggregateCursor "../BoardTableAggregateCursor/"
  BoardTableBucketColumns["BoardTableBucketColumns"]:::apexClass
  click BoardTableBucketColumns "../BoardTableBucketColumns/"
  BoardTableBucketGroup["BoardTableBucketGroup"]:::apexClass
  click BoardTableBucketGroup "../BoardTableBucketGroup/"
  BoardTableCurrency["BoardTableCurrency"]:::apexClass
  click BoardTableCurrency "../BoardTableCurrency/"
  BoardTableQuery["BoardTableQuery"]:::apexClass
  click BoardTableQuery "../BoardTableQuery/"

  BoardCurrencyConverter --> BoardAveragePerRecord
  BoardCurrencyConverter --> BoardChartEngine
  BoardCurrencyConverter --> BoardChartQuery
  BoardCurrencyConverter --> BoardCondition
  BoardCurrencyConverter --> BoardErrors
  BoardCurrencyConverter --> BoardFormula
  BoardCurrencyConverter --> BoardFormulaMeasures
  BoardCurrencyConverter --> BoardQueryService
  BoardCurrencyConverter --> BoardTableEngine

  BoardChartPanelTotals --> BoardCurrencyConverter
  BoardChartQuery --> BoardCurrencyConverter
  BoardConfigCurrencyTest --> BoardCurrencyConverter
  BoardCurrencyConverterTest --> BoardCurrencyConverter
  BoardCurrencyDisplayTest --> BoardCurrencyConverter
  BoardCurrencyRangeFilterTest --> BoardCurrencyConverter
  BoardCurrencyTableSummariesTest --> BoardCurrencyConverter
  BoardCurrencyTableTest --> BoardCurrencyConverter
  BoardDataProviderCurrencyTest --> BoardCurrencyConverter
  BoardDataProviderRequest --> BoardCurrencyConverter
  BoardDataProviders --> BoardCurrencyConverter
  BoardFormulaCurrency --> BoardCurrencyConverter
  BoardFormulaCurrencyTest --> BoardCurrencyConverter
  BoardFormulaMeasures --> BoardCurrencyConverter
  BoardMeasureCurrencyTest --> BoardCurrencyConverter
  BoardMetricQuery --> BoardCurrencyConverter
  BoardQueryService --> BoardCurrencyConverter
  BoardQueryServiceCurrencyTest --> BoardCurrencyConverter
  BoardTableAggregate --> BoardCurrencyConverter
  BoardTableAggregateCursor --> BoardCurrencyConverter
  BoardTableBucketColumns --> BoardCurrencyConverter
  BoardTableBucketGroup --> BoardCurrencyConverter
  BoardTableCurrency --> BoardCurrencyConverter
  BoardTableQuery --> BoardCurrencyConverter

  %% Too many related classes, skipping transverse links


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2,3,4,5,6,7,8 stroke:#4C9F70,stroke-width:4px;
linkStyle 9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Converts currency amounts between ISO codes with the org's static `CurrencyType` rates.
 *
 * - One step: `amount ÷ rate[from] × rate[to]` (the corporate currency has rate 1), kept at `CONVERSION_SCALE`
 *   decimal places (half-even) so per-row conversions can be summed without drifting. No `convertCurrency()`: it
 *   only targets the running user's personal currency.
 * - Rates are read once per request (`forRequest`) in User Mode. Dated exchange rates are not used. Inactive
 *   currencies keep converting (records can still carry them); an unknown ISO code fails with `QUERY_ERROR`.
 * - Single-currency orgs: a no-op (`isMultiCurrency() == false`). `CurrencyType` and `CurrencyIsoCode` exist only
 *   in multi-currency orgs, so they are referenced dynamically.
 * - Display currency: every query request carries `displayCurrency` (default: the viewer's currency). Aggregates come
 *   back from SOQL (and from the cursor tier, via `toCorporate`) in the corporate currency; the `toDisplay` overloads
 *   convert SUM/AVG/MIN/MAX of currency fields to the Display currency and stamp its ISO code on the result. Counts,
 *   percentages and other values never convert and carry no ISO code. Single-currency orgs: the org currency.
 * - Table: currency columns carry the Display currency (`stampTableColumns`); each row's currency cells are converted
 *   from the record's own `CurrencyIsoCode` (`rowToDisplay`) and the whole-scope Total row from corporate.
 * - Config currency: the request's `configCurrency` (default: corporate), the currency Admin-entered amounts are
 *   written in. Base filter amounts on currency fields compile to ISO literals in it (`configAmountBound`); Metric
 *   thresholds (`thresholdAmounts`) come back converted to the Display currency (`configToDisplay`).
 * - Amount range filters: end-user bounds on currency fields are typed in the Display currency and emitted as
 *   validated ISO literals (`displayAmountBound`), never as a currency `HAVING`.
 */
public with sharing class BoardCurrencyConverter {
    @TestVisible
    private static final Integer CONVERSION_SCALE = 10;
    private static final String ISO_CODE_FIELD = 'CurrencyIsoCode';
    private static final String DISPLAY_CURRENCY_KEY = 'displayCurrency';
    private static final String CONFIG_CURRENCY_KEY = 'configCurrency';
    private static final String THRESHOLD_AMOUNTS_KEY = 'thresholdAmounts';
    private static final String GAUGE_AMOUNTS_KEY = 'gaugeAmounts';
    /** Shape of an ISO code that may be inlined into `SOQL` as a currency literal. */
    private static final Pattern ISO_CODE_PATTERN = Pattern.compile('^[A-Z]{3}$');
    /** Aggregates whose result is an amount in the value field's currency (a currency Formula measure: `CURRENCY`). */
    private static final Set<String> CONVERTED_AGGREGATES = new Set<String>{
        'SUM',
        'AVG',
        'MIN',
        'MAX',
        BoardAveragePerRecord.AGGREGATE_FUNCTION,
        BoardFormulaMeasures.FORMULA
    };
    @TestVisible
    private static BoardCurrencyConverter requestConverter;

    private final Boolean multiCurrency;
    private final String corporateIsoCode;
    /** Upper-case ISO code → conversion rate against the corporate currency. */
    private final Map<String, Decimal> ratesByIsoCode = new Map<String, Decimal>();
    /** Upper-case ISO codes of the active currencies. */
    private final Set<String> activeIsoCodes = new Set<String>();

    /** One `CurrencyType` rate: units of `isoCode` per one unit of the corporate currency. */
    public class Rate {
        public String isoCode;
        public Decimal conversionRate;
        public Boolean isCorporate;
        /** Only active currencies can be a Display currency in an ISO literal; inactive ones still convert. */
        public Boolean isActive = true;

        public Rate(String isoCode, Decimal conversionRate, Boolean isCorporate) {
            this.isoCode = isoCode;
            this.conversionRate = conversionRate;
            this.isCorporate = isCorporate == true;
        }

        public Rate(String isoCode, Decimal conversionRate, Boolean isCorporate, Boolean isActive) {
            this(isoCode, conversionRate, isCorporate);
            this.isActive = isActive != false;
        }
    }

    /**
     * An amount as a `SOQL` ISO currency literal (`EUR5000`): `SOQL` compares it with each record's amount in that
     * record's currency. Its ISO code is checked against the active currencies before it is built, so it can be inlined.
     * In memory (Bucket rules, Measure conditions) it compares as `corporateAmount`, so rows must hold corporate amounts.
     */
    public class IsoAmount implements BoardCondition.InMemoryOperand {
        public final String isoCode;
        public final Decimal amount;
        /** `amount` in the corporate currency. */
        public final Decimal corporateAmount;

        private IsoAmount(String isoCode, Decimal amount, Decimal corporateAmount) {
            this.isoCode = isoCode;
            this.amount = amount;
            this.corporateAmount = corporateAmount;
        }

        public Object inMemoryValue() {
            return corporateAmount;
        }

        public String toSoql() {
            return isoCode + amount.toPlainString();
        }
    }

    /** What a Config editor needs to offer currencies: hidden entirely in single-currency orgs. */
    public class CurrencyOptions {
        @AuraEnabled
        public Boolean multiCurrency = false;
        @AuraEnabled
        public String corporateIsoCode;
        /** Active ISO codes, sorted. */
        @AuraEnabled
        public List<String> isoCodes = new List<String>();
    }

    /** The org's currency setup for the Config currency setting (and its single-currency hiding). */
    @AuraEnabled(cacheable=true)
    public static CurrencyOptions getCurrencyOptions() {
        try {
            BoardCurrencyConverter converter = forRequest();
            CurrencyOptions options = new CurrencyOptions();
            options.multiCurrency = converter.isMultiCurrency();
            options.corporateIsoCode = converter.getCorporateIsoCode();
            if (options.multiCurrency) {
                for (
                    SObject row : Database.query(
                        'SELECT IsoCode FROM CurrencyType WHERE IsActive = true ORDER BY IsoCode',
                        AccessLevel.USER_MODE
                    )
                ) {
                    options.isoCodes.add((String) row.get('IsoCode'));
                }
            }
            return options;
        } catch (Exception error) {
            throw BoardErrors.toAuraException(error);
        }
    }

    private BoardCurrencyConverter(Boolean multiCurrency, List<Rate> rates) {
        this.multiCurrency = multiCurrency;
        String corporate;
        for (Rate rate : rates) {
            if (String.isBlank(rate.isoCode) || rate.conversionRate == null || rate.conversionRate == 0) {
                continue;
            }
            ratesByIsoCode.put(rate.isoCode.toUpperCase(), rate.conversionRate);
            if (rate.isActive) {
                activeIsoCodes.add(rate.isoCode.toUpperCase());
            }
            if (rate.isCorporate) {
                corporate = rate.isoCode.toUpperCase();
            }
        }
        this.corporateIsoCode = corporate;
    }

    /** The converter for this request: the org's `CurrencyType` rates, read once and cached for the transaction. */
    public static BoardCurrencyConverter forRequest() {
        if (requestConverter == null) {
            requestConverter = UserInfo.isMultiCurrencyOrganization() ? fromRates(loadOrgRates()) : singleCurrency();
        }
        return requestConverter;
    }

    /** A multi-currency converter over an in-memory rate table (one entry flagged corporate). */
    @TestVisible
    private static BoardCurrencyConverter fromRates(List<Rate> rates) {
        return new BoardCurrencyConverter(true, rates);
    }

    /** The no-op converter of a single-currency org. */
    @TestVisible
    private static BoardCurrencyConverter singleCurrency() {
        return new BoardCurrencyConverter(false, new List<Rate>());
    }

    private static List<Rate> loadOrgRates() {
        List<Rate> rates = new List<Rate>();
        for (
            SObject row : Database.query(
                'SELECT IsoCode, ConversionRate, IsCorporate, IsActive FROM CurrencyType',
                AccessLevel.USER_MODE
            )
        ) {
            rates.add(
                new Rate(
                    (String) row.get('IsoCode'),
                    (Decimal) row.get('ConversionRate'),
                    (Boolean) row.get('IsCorporate'),
                    (Boolean) row.get('IsActive')
                )
            );
        }
        return rates;
    }

    public Boolean isMultiCurrency() {
        return multiCurrency;
    }

    /** The org's corporate ISO code (null in single-currency orgs). */
    public String getCorporateIsoCode() {
        return corporateIsoCode;
    }

    /**
     * `CurrencyIsoCode` path of the record that owns a currency value at `valuePath` (`Amount` → `CurrencyIsoCode`,
     * `Account.AnnualRevenue` → `Account.CurrencyIsoCode`). Null when nothing converts: single-currency orgs, no value
     * field, or a non-currency value.
     */
    public String isoCodePath(String valuePath, Schema.DisplayType valueType) {
        if (!multiCurrency || String.isBlank(valuePath) || valueType != Schema.DisplayType.CURRENCY) {
            return null;
        }
        Integer lastDot = valuePath.lastIndexOf('.');
        return lastDot < 0 ? ISO_CODE_FIELD : valuePath.substring(0, lastDot + 1) + ISO_CODE_FIELD;
    }

    /** Converts a record amount in `recordIsoCode` to the corporate currency. */
    public Decimal toCorporate(Decimal amount, String recordIsoCode) {
        return convert(amount, recordIsoCode, corporateIsoCode);
    }

    /** Converts `amount` from one ISO code to another in one step: `amount ÷ rate[from] × rate[to]`. */
    public Decimal convert(Decimal amount, String fromIsoCode, String toIsoCode) {
        if (!multiCurrency || amount == null) {
            return amount;
        }
        Decimal fromRate = rateOf(fromIsoCode);
        Decimal toRate = rateOf(toIsoCode);
        if (fromIsoCode.equalsIgnoreCase(toIsoCode)) {
            return amount;
        }
        return (amount * toRate).divide(fromRate, CONVERSION_SCALE, System.RoundingMode.HALF_EVEN);
    }

    /**
     * The request's Display currency (`displayCurrency`, default: the viewer's currency), validated against the
     * org's currencies. Single-currency orgs: always the org currency.
     */
    public String displayIsoCode(Map<String, Object> request) {
        if (!multiCurrency) {
            return UserInfo.getDefaultCurrency();
        }
        Object requested = request == null ? null : request.get(DISPLAY_CURRENCY_KEY);
        String isoCode = requested == null || String.isBlank(String.valueOf(requested))
            ? UserInfo.getDefaultCurrency()
            : String.valueOf(requested).trim().toUpperCase();
        rateOf(isoCode);
        return isoCode;
    }

    /**
     * The request's Config currency (`configCurrency`, default: the corporate currency), validated against the org's
     * currencies. Single-currency orgs: null (amounts are plain numbers in the org currency).
     */
    public String configIsoCode(Map<String, Object> request) {
        if (!multiCurrency) {
            return null;
        }
        Object requested = request == null ? null : request.get(CONFIG_CURRENCY_KEY);
        String isoCode = requested == null || String.isBlank(String.valueOf(requested))
            ? corporateIsoCode
            : String.valueOf(requested).trim().toUpperCase();
        rateOf(isoCode);
        return isoCode;
    }

    /**
     * The Admin amounts under `key` in the request (written in its Config currency) converted to `displayIsoCode`, one
     * per entry; null entries (and non-numbers) stay null. A null `displayIsoCode` (the value they compare with is not
     * an amount) or a single-currency org returns them as entered. Null when the request has no such list.
     */
    public List<Decimal> configToDisplay(Map<String, Object> request, String key, String displayIsoCode) {
        Object raw = request == null ? null : request.get(key);
        if (!(raw instanceof List<Object>)) {
            return null;
        }
        Boolean converts = multiCurrency && displayIsoCode != null;
        String fromIsoCode = converts ? configIsoCode(request) : null;
        List<Decimal> amounts = new List<Decimal>();
        for (Object item : (List<Object>) raw) {
            Decimal amount = BoardQueryService.toDecimalOrNull(item);
            amounts.add(converts && amount != null ? convert(amount, fromIsoCode, displayIsoCode) : amount);
        }
        return amounts;
    }

    /**
     * Bound of an end-user amount range on a currency field, typed in the request's Display currency: an `IsoAmount`
     * (`EUR5000`) in multi-currency orgs, so `SOQL` converts it per record; the bare number in single-currency orgs.
     * The Display currency must be an active currency. Never used in `HAVING` (an ISO literal there throws, and a bare
     * number there is corporate).
     */
    public Object displayAmountBound(Decimal amount, Map<String, Object> request) {
        if (!multiCurrency || amount == null) {
            return amount;
        }
        return validatedIsoAmount(displayIsoCode(request), amount);
    }

    /**
     * Amount of a Base filter on a currency field, written in the request's Config currency: an `IsoAmount`
     * (`EUR5000`) in multi-currency orgs, so `SOQL` converts it per record; the bare number in single-currency orgs.
     * The Config currency must be an active currency. Never used in `HAVING`.
     */
    public Object configAmountBound(Decimal amount, Map<String, Object> request) {
        if (!multiCurrency || amount == null) {
            return amount;
        }
        return validatedIsoAmount(configIsoCode(request), amount);
    }

    private IsoAmount validatedIsoAmount(String isoCode, Decimal amount) {
        if (!activeIsoCodes.contains(isoCode) || !ISO_CODE_PATTERN.matcher(isoCode).matches()) {
            throw BoardErrors.error(BoardErrors.QUERY_ERROR, 'Inactive currency: ' + isoCode, null, null);
        }
        return new IsoAmount(isoCode, amount, convert(amount, isoCode, corporateIsoCode));
    }

    /**
     * ISO code of an aggregate's value: the request's Display currency for SUM/AVG/MIN/MAX of a currency field
     * (`valueType` is a `Schema.DisplayType` name); null for anything that is not an amount (counts, percentages).
     */
    public String isoCodeFor(String aggregateFunction, String valueType, Map<String, Object> request) {
        Boolean amount =
            valueType == Schema.DisplayType.CURRENCY.name() &&
            aggregateFunction != null &&
            CONVERTED_AGGREGATES.contains(aggregateFunction.trim().toUpperCase());
        return amount ? displayIsoCode(request) : null;
    }

    /** Converts a corporate amount to `displayIsoCode`; unchanged when the ISO code is null (not an amount). */
    public Object fromCorporate(Object amount, String displayIsoCode) {
        if (!multiCurrency || amount == null || displayIsoCode == null) {
            return amount;
        }
        return convert(Decimal.valueOf(String.valueOf(amount)), corporateIsoCode, displayIsoCode);
    }

    /**
     * Metric result: converts the value (or the first cursor chunk), stamps `currencyIsoCode`, and returns the request's
     * Admin amounts (Config currency) in the Display currency when the value is an amount (`configAmountsToDisplay`).
     */
    public BoardQueryService.MetricResult toDisplay(
        BoardQueryService.MetricResult result,
        Map<String, Object> request
    ) {
        result.currencyIsoCode = isoCodeFor(result.aggregateFunction, result.valueType, request);
        result.value = fromCorporate(result.value, result.currencyIsoCode);
        toDisplay(result.chunk, result.currencyIsoCode);
        return configAmountsToDisplay(result, request);
    }

    /**
     * The request's Metric Admin amounts, written in the Config currency, in the result's currency (`currencyIsoCode`;
     * as entered when null): `thresholdAmounts` (Thresholds, absolute Gauge bands) and `gaugeAmounts` (the Gauge's
     * static minimum and maximum).
     */
    public BoardQueryService.MetricResult configAmountsToDisplay(
        BoardQueryService.MetricResult result,
        Map<String, Object> request
    ) {
        result.thresholdAmounts = configToDisplay(request, THRESHOLD_AMOUNTS_KEY, result.currencyIsoCode);
        result.gaugeAmounts = configToDisplay(request, GAUGE_AMOUNTS_KEY, result.currencyIsoCode);
        return result;
    }

    /**
     * Cursor chunk: converts each bucket's `sum`, `min` and `max` to `displayIsoCode` (counts stay), so the client's
     * merged SUM, AVG (`sum ÷ count`), MIN and MAX are in the Display currency. Null ISO code: unchanged.
     */
    public BoardQueryService.AggregateChunk toDisplay(BoardQueryService.AggregateChunk chunk, String displayIsoCode) {
        if (chunk == null || chunk.buckets == null || displayIsoCode == null) {
            return chunk;
        }
        for (BoardChartEngine.Partial bucket : chunk.buckets) {
            bucket.sum = (Decimal) fromCorporate(bucket.sum, displayIsoCode);
            bucket.min = (Decimal) fromCorporate(bucket.min, displayIsoCode);
            bucket.max = (Decimal) fromCorporate(bucket.max, displayIsoCode);
        }
        return chunk;
    }

    /** Shaped chart: stamps `currencyIsoCodes` (one per Measure) and converts the points of currency Measures. */
    public BoardChartQuery.ChartResult toDisplay(BoardChartQuery.ChartResult result, Map<String, Object> request) {
        result.currencyIsoCodes = new List<String>();
        for (Integer i = 0; i < result.aggregateFunctions.size(); i++) {
            String valueType = i < result.valueTypes.size() ? result.valueTypes[i] : null;
            result.currencyIsoCodes.add(isoCodeFor(result.aggregateFunctions[i], valueType, request));
        }
        for (BoardChartEngine.ChartPoint point : result.points) {
            Integer index = point.measureIndex;
            String isoCode = index == null ||
                index >= result.currencyIsoCodes.size()
                ? null
                : result.currencyIsoCodes[index];
            point.value = (Decimal) fromCorporate(point.value, isoCode);
        }
        return result;
    }

    /** Table columns: stamps the request's Display currency on every currency column (`currencyIsoCode`). */
    public List<BoardQueryService.TableColumn> stampTableColumns(
        List<BoardQueryService.TableColumn> columns,
        Map<String, Object> request
    ) {
        for (BoardQueryService.TableColumn column : columns) {
            column.currencyIsoCode = column.dataType == Schema.DisplayType.CURRENCY.name()
                ? displayIsoCode(request)
                : null;
        }
        return columns;
    }

    /** `CurrencyIsoCode` path to select with a Table column so its cells can convert; null when nothing converts. */
    public String tableIsoCodePath(BoardQueryService.TableColumn column) {
        return column.dataType == Schema.DisplayType.CURRENCY.name()
            ? isoCodePath(column.fieldPath, Schema.DisplayType.CURRENCY)
            : null;
    }

    /**
     * Table row: converts every currency field of the queried `record` (and of its parent records) from that
     * record's own `CurrencyIsoCode` to `displayIsoCode`, in the row's flattened `values`. Only the lower-case
     * `paths` convert (null: every currency field). A record whose `CurrencyIsoCode` was not selected is left alone.
     * Single-currency orgs: unchanged.
     */
    public BoardQueryService.TableRow rowToDisplay(
        BoardQueryService.TableRow row,
        SObject record,
        String displayIsoCode,
        Set<String> paths
    ) {
        if (multiCurrency && displayIsoCode != null) {
            recordToDisplay(record, '', row.values, new CellTarget(displayIsoCode, paths));
        }
        return row;
    }

    /** Where `recordToDisplay` converts to, and which flattened paths it may convert (null: all). */
    private class CellTarget {
        public final String displayIsoCode;
        public final Set<String> paths;

        CellTarget(String displayIsoCode, Set<String> paths) {
            this.displayIsoCode = displayIsoCode;
            this.paths = paths;
        }
    }

    /**
     * Whole-scope Total row: SOQL summaries come back in the corporate currency; those of a currency column (one
     * with a `currencyIsoCode`) are converted to it.
     */
    public List<BoardTableEngine.ColumnTotal> totalsToDisplay(
        List<BoardTableEngine.ColumnTotal> totals,
        List<BoardQueryService.TableColumn> columns
    ) {
        if (totals == null) {
            return totals;
        }
        Map<String, String> isoCodeByColumnId = new Map<String, String>();
        for (BoardQueryService.TableColumn column : columns) {
            isoCodeByColumnId.put(column.id, column.currencyIsoCode);
        }
        for (BoardTableEngine.ColumnTotal total : totals) {
            String isoCode = isoCodeByColumnId.get(total.columnId);
            for (BoardTableEngine.SummaryValue summary : total.summaries) {
                summary.value = (Decimal) fromCorporate(summary.value, isoCode);
            }
        }
        return totals;
    }

    private void recordToDisplay(SObject record, String prefix, Map<String, Object> values, CellTarget target) {
        Map<String, Object> populated = record.getPopulatedFieldsAsMap();
        String recordIsoCode;
        for (String key : populated.keySet()) {
            if (key.equalsIgnoreCase(ISO_CODE_FIELD)) {
                recordIsoCode = (String) populated.get(key);
            }
        }
        for (String key : populated.keySet()) {
            Object value = populated.get(key);
            if (value instanceof SObject) {
                recordToDisplay((SObject) value, prefix + key + '.', values, target);
            } else if (
                recordIsoCode != null &&
                value instanceof Decimal &&
                (target.paths == null || target.paths.contains((prefix + key).toLowerCase())) &&
                isCurrencyField(record.getSObjectType(), key)
            ) {
                values.put(prefix + key, convert((Decimal) value, recordIsoCode, target.displayIsoCode));
            }
        }
    }

    /** Field type lookups, cached per request (`Object.field` lower case → is a currency field). */
    private final Map<String, Boolean> currencyFieldCache = new Map<String, Boolean>();

    private Boolean isCurrencyField(Schema.SObjectType objectType, String fieldName) {
        String cacheKey = (String.valueOf(objectType) + '.' + fieldName).toLowerCase();
        Boolean cached = currencyFieldCache.get(cacheKey);
        if (cached == null) {
            Schema.SObjectField field = objectType.getDescribe(SObjectDescribeOptions.DEFERRED)
                .fields.getMap()
                .get(fieldName);
            cached = field != null && field.getDescribe().getType() == Schema.DisplayType.CURRENCY;
            currencyFieldCache.put(cacheKey, cached);
        }
        return cached;
    }

    private Decimal rateOf(String isoCode) {
        Decimal rate = String.isBlank(isoCode) ? null : ratesByIsoCode.get(isoCode.toUpperCase());
        if (rate == null) {
            throw BoardErrors.error(
                BoardErrors.QUERY_ERROR,
                'Unknown currency: ' + (String.isBlank(isoCode) ? '(none)' : isoCode),
                null,
                null
            );
        }
        return rate;
    }
}
```

## Fields
### `CONVERSION_SCALE`

`TESTVISIBLE`

#### Signature
```apex
private static final CONVERSION_SCALE
```

#### Type
Integer

---

### `ISO_CODE_FIELD`

#### Signature
```apex
private static final ISO_CODE_FIELD
```

#### Type
String

---

### `DISPLAY_CURRENCY_KEY`

#### Signature
```apex
private static final DISPLAY_CURRENCY_KEY
```

#### Type
String

---

### `CONFIG_CURRENCY_KEY`

#### Signature
```apex
private static final CONFIG_CURRENCY_KEY
```

#### Type
String

---

### `THRESHOLD_AMOUNTS_KEY`

#### Signature
```apex
private static final THRESHOLD_AMOUNTS_KEY
```

#### Type
String

---

### `GAUGE_AMOUNTS_KEY`

#### Signature
```apex
private static final GAUGE_AMOUNTS_KEY
```

#### Type
String

---

### `ISO_CODE_PATTERN`

Shape of an ISO code that may be inlined into `SOQL` as a currency literal.

#### Signature
```apex
private static final ISO_CODE_PATTERN
```

#### Type
Pattern

---

### `CONVERTED_AGGREGATES`

Aggregates whose result is an amount in the value field&#x27;s currency (a currency Formula measure: `CURRENCY` ).

#### Signature
```apex
private static final CONVERTED_AGGREGATES
```

#### Type
Set<String>

---

### `requestConverter`

`TESTVISIBLE`

#### Signature
```apex
private static requestConverter
```

#### Type
[BoardCurrencyConverter](BoardCurrencyConverter.md)

---

### `multiCurrency`

#### Signature
```apex
private final multiCurrency
```

#### Type
Boolean

---

### `corporateIsoCode`

#### Signature
```apex
private final corporateIsoCode
```

#### Type
String

---

### `ratesByIsoCode`

Upper-case ISO code → conversion rate against the corporate currency.

#### Signature
```apex
private final ratesByIsoCode
```

#### Type
Map<String,Decimal>

---

### `activeIsoCodes`

Upper-case ISO codes of the active currencies.

#### Signature
```apex
private final activeIsoCodes
```

#### Type
Set<String>

---

### `currencyFieldCache`

Field type lookups, cached per request ( `Object.field` lower case → is a currency field).

#### Signature
```apex
private final currencyFieldCache
```

#### Type
Map<String,Boolean>

## Constructors
### `BoardCurrencyConverter(multiCurrency, rates)`

#### Signature
```apex
private BoardCurrencyConverter(Boolean multiCurrency, List<Rate> rates)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| multiCurrency | Boolean |  |
| rates | List<Rate> |  |

## Methods
### `getCurrencyOptions()`

`AURAENABLED`

The org&#x27;s currency setup for the Config currency setting (and its single-currency hiding).

#### Signature
```apex
public static CurrencyOptions getCurrencyOptions()
```

#### Return Type
**CurrencyOptions**

---

### `forRequest()`

The converter for this request: the org&#x27;s `CurrencyType` rates, read once and cached for the transaction.

#### Signature
```apex
public static BoardCurrencyConverter forRequest()
```

#### Return Type
**[BoardCurrencyConverter](BoardCurrencyConverter.md)**

---

### `fromRates(rates)`

`TESTVISIBLE`

A multi-currency converter over an in-memory rate table (one entry flagged corporate).

#### Signature
```apex
private static BoardCurrencyConverter fromRates(List<Rate> rates)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| rates | List<Rate> |  |

#### Return Type
**[BoardCurrencyConverter](BoardCurrencyConverter.md)**

---

### `singleCurrency()`

`TESTVISIBLE`

The no-op converter of a single-currency org.

#### Signature
```apex
private static BoardCurrencyConverter singleCurrency()
```

#### Return Type
**[BoardCurrencyConverter](BoardCurrencyConverter.md)**

---

### `loadOrgRates()`

#### Signature
```apex
private static List<Rate> loadOrgRates()
```

#### Return Type
**List<Rate>**

---

### `isMultiCurrency()`

#### Signature
```apex
public Boolean isMultiCurrency()
```

#### Return Type
**Boolean**

---

### `getCorporateIsoCode()`

The org&#x27;s corporate ISO code (null in single-currency orgs).

#### Signature
```apex
public String getCorporateIsoCode()
```

#### Return Type
**String**

---

### `isoCodePath(valuePath, valueType)`

`CurrencyIsoCode` path of the record that owns a currency value at `valuePath` ( `Amount` → `CurrencyIsoCode` , 
 `Account.AnnualRevenue` → `Account.CurrencyIsoCode` ). Null when nothing converts: single-currency orgs, no value 
field, or a non-currency value.

#### Signature
```apex
public String isoCodePath(String valuePath, Schema.DisplayType valueType)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| valuePath | String |  |
| valueType | Schema.DisplayType |  |

#### Return Type
**String**

---

### `toCorporate(amount, recordIsoCode)`

Converts a record amount in `recordIsoCode` to the corporate currency.

#### Signature
```apex
public Decimal toCorporate(Decimal amount, String recordIsoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| amount | Decimal |  |
| recordIsoCode | String |  |

#### Return Type
**Decimal**

---

### `convert(amount, fromIsoCode, toIsoCode)`

Converts `amount` from one ISO code to another in one step: `amount ÷ rate[from] × rate[to]` .

#### Signature
```apex
public Decimal convert(Decimal amount, String fromIsoCode, String toIsoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| amount | Decimal |  |
| fromIsoCode | String |  |
| toIsoCode | String |  |

#### Return Type
**Decimal**

---

### `displayIsoCode(request)`

The request&#x27;s Display currency ( `displayCurrency` , default: the viewer&#x27;s currency), validated against the 
org&#x27;s currencies. Single-currency orgs: always the org currency.

#### Signature
```apex
public String displayIsoCode(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**String**

---

### `configIsoCode(request)`

The request&#x27;s Config currency ( `configCurrency` , default: the corporate currency), validated against the org&#x27;s 
currencies. Single-currency orgs: null (amounts are plain numbers in the org currency).

#### Signature
```apex
public String configIsoCode(Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |

#### Return Type
**String**

---

### `configToDisplay(request, key, displayIsoCode)`

The Admin amounts under `key` in the request (written in its Config currency) converted to `displayIsoCode` , one 
per entry; null entries (and non-numbers) stay null. A null `displayIsoCode` (the value they compare with is not 
an amount) or a single-currency org returns them as entered. Null when the request has no such list.

#### Signature
```apex
public List<Decimal> configToDisplay(Map<String,Object> request, String key, String displayIsoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | Map<String,Object> |  |
| key | String |  |
| displayIsoCode | String |  |

#### Return Type
**List<Decimal>**

---

### `displayAmountBound(amount, request)`

Bound of an end-user amount range on a currency field, typed in the request&#x27;s Display currency: an `IsoAmount` 
( `EUR5000` ) in multi-currency orgs, so `SOQL` converts it per record; the bare number in single-currency orgs. 
The Display currency must be an active currency. Never used in `HAVING` (an ISO literal there throws, and a bare 
number there is corporate).

#### Signature
```apex
public Object displayAmountBound(Decimal amount, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| amount | Decimal |  |
| request | Map<String,Object> |  |

#### Return Type
**Object**

---

### `configAmountBound(amount, request)`

Amount of a Base filter on a currency field, written in the request&#x27;s Config currency: an `IsoAmount` 
( `EUR5000` ) in multi-currency orgs, so `SOQL` converts it per record; the bare number in single-currency orgs. 
The Config currency must be an active currency. Never used in `HAVING` .

#### Signature
```apex
public Object configAmountBound(Decimal amount, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| amount | Decimal |  |
| request | Map<String,Object> |  |

#### Return Type
**Object**

---

### `validatedIsoAmount(isoCode, amount)`

#### Signature
```apex
private IsoAmount validatedIsoAmount(String isoCode, Decimal amount)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| isoCode | String |  |
| amount | Decimal |  |

#### Return Type
**IsoAmount**

---

### `isoCodeFor(aggregateFunction, valueType, request)`

ISO code of an aggregate&#x27;s value: the request&#x27;s Display currency for SUM/AVG/MIN/MAX of a currency field 
( `valueType` is a `Schema.DisplayType` name); null for anything that is not an amount (counts, percentages).

#### Signature
```apex
public String isoCodeFor(String aggregateFunction, String valueType, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| aggregateFunction | String |  |
| valueType | String |  |
| request | Map<String,Object> |  |

#### Return Type
**String**

---

### `fromCorporate(amount, displayIsoCode)`

Converts a corporate amount to `displayIsoCode` ; unchanged when the ISO code is null (not an amount).

#### Signature
```apex
public Object fromCorporate(Object amount, String displayIsoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| amount | Object |  |
| displayIsoCode | String |  |

#### Return Type
**Object**

---

### `toDisplay(result, request)`

Metric result: converts the value (or the first cursor chunk), stamps `currencyIsoCode` , and returns the request&#x27;s 
Admin amounts (Config currency) in the Display currency when the value is an amount ( `configAmountsToDisplay` ).

#### Signature
```apex
public BoardQueryService.MetricResult toDisplay(BoardQueryService.MetricResult result, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| result | BoardQueryService.MetricResult |  |
| request | Map<String,Object> |  |

#### Return Type
**BoardQueryService.MetricResult**

---

### `configAmountsToDisplay(result, request)`

The request&#x27;s Metric Admin amounts, written in the Config currency, in the result&#x27;s currency ( `currencyIsoCode` ; 
as entered when null): `thresholdAmounts` (Thresholds, absolute Gauge bands) and `gaugeAmounts` (the Gauge&#x27;s 
static minimum and maximum).

#### Signature
```apex
public BoardQueryService.MetricResult configAmountsToDisplay(BoardQueryService.MetricResult result, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| result | BoardQueryService.MetricResult |  |
| request | Map<String,Object> |  |

#### Return Type
**BoardQueryService.MetricResult**

---

### `toDisplay(chunk, displayIsoCode)`

Cursor chunk: converts each bucket&#x27;s `sum` , `min` and `max` to `displayIsoCode` (counts stay), so the client&#x27;s 
merged SUM, AVG ( `sum ÷ count` ), MIN and MAX are in the Display currency. Null ISO code: unchanged.

#### Signature
```apex
public BoardQueryService.AggregateChunk toDisplay(BoardQueryService.AggregateChunk chunk, String displayIsoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| chunk | BoardQueryService.AggregateChunk |  |
| displayIsoCode | String |  |

#### Return Type
**BoardQueryService.AggregateChunk**

---

### `toDisplay(result, request)`

Shaped chart: stamps `currencyIsoCodes` (one per Measure) and converts the points of currency Measures.

#### Signature
```apex
public BoardChartQuery.ChartResult toDisplay(BoardChartQuery.ChartResult result, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| result | BoardChartQuery.ChartResult |  |
| request | Map<String,Object> |  |

#### Return Type
**BoardChartQuery.ChartResult**

---

### `stampTableColumns(columns, request)`

Table columns: stamps the request&#x27;s Display currency on every currency column ( `currencyIsoCode` ).

#### Signature
```apex
public List<BoardQueryService.TableColumn> stampTableColumns(List<BoardQueryService.TableColumn> columns, Map<String,Object> request)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| columns | List<BoardQueryService.TableColumn> |  |
| request | Map<String,Object> |  |

#### Return Type
**List<BoardQueryService.TableColumn>**

---

### `tableIsoCodePath(column)`

`CurrencyIsoCode` path to select with a Table column so its cells can convert; null when nothing converts.

#### Signature
```apex
public String tableIsoCodePath(BoardQueryService.TableColumn column)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| column | BoardQueryService.TableColumn |  |

#### Return Type
**String**

---

### `rowToDisplay(row, record, displayIsoCode, paths)`

Table row: converts every currency field of the queried `record` (and of its parent records) from that 
record&#x27;s own `CurrencyIsoCode` to `displayIsoCode` , in the row&#x27;s flattened `values` . Only the lower-case 
 `paths` convert (null: every currency field). A record whose `CurrencyIsoCode` was not selected is left alone. 
Single-currency orgs: unchanged.

#### Signature
```apex
public BoardQueryService.TableRow rowToDisplay(BoardQueryService.TableRow row, SObject record, String displayIsoCode, Set<String> paths)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| row | BoardQueryService.TableRow |  |
| record | SObject |  |
| displayIsoCode | String |  |
| paths | Set<String> |  |

#### Return Type
**BoardQueryService.TableRow**

---

### `totalsToDisplay(totals, columns)`

Whole-scope Total row: SOQL summaries come back in the corporate currency; those of a currency column (one 
with a `currencyIsoCode` ) are converted to it.

#### Signature
```apex
public List<BoardTableEngine.ColumnTotal> totalsToDisplay(List<BoardTableEngine.ColumnTotal> totals, List<BoardQueryService.TableColumn> columns)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| totals | List<BoardTableEngine.ColumnTotal> |  |
| columns | List<BoardQueryService.TableColumn> |  |

#### Return Type
**List<BoardTableEngine.ColumnTotal>**

---

### `recordToDisplay(record, prefix, values, target)`

#### Signature
```apex
private void recordToDisplay(SObject record, String prefix, Map<String,Object> values, CellTarget target)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| record | SObject |  |
| prefix | String |  |
| values | Map<String,Object> |  |
| target | CellTarget |  |

#### Return Type
**void**

---

### `isCurrencyField(objectType, fieldName)`

#### Signature
```apex
private Boolean isCurrencyField(Schema.SObjectType objectType, String fieldName)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| objectType | Schema.SObjectType |  |
| fieldName | String |  |

#### Return Type
**Boolean**

---

### `rateOf(isoCode)`

#### Signature
```apex
private Decimal rateOf(String isoCode)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| isoCode | String |  |

#### Return Type
**Decimal**

## Classes
### Rate Class

One `CurrencyType` rate: units of `isoCode` per one unit of the corporate currency.

#### Fields
##### `isoCode`

###### Signature
```apex
public isoCode
```

###### Type
String

---

##### `conversionRate`

###### Signature
```apex
public conversionRate
```

###### Type
Decimal

---

##### `isCorporate`

###### Signature
```apex
public isCorporate
```

###### Type
Boolean

---

##### `isActive`

Only active currencies can be a Display currency in an ISO literal; inactive ones still convert.

###### Signature
```apex
public isActive
```

###### Type
Boolean

#### Constructors
##### `Rate(isoCode, conversionRate, isCorporate)`

###### Signature
```apex
public Rate(String isoCode, Decimal conversionRate, Boolean isCorporate)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| isoCode | String |  |
| conversionRate | Decimal |  |
| isCorporate | Boolean |  |

---

##### `Rate(isoCode, conversionRate, isCorporate, isActive)`

###### Signature
```apex
public Rate(String isoCode, Decimal conversionRate, Boolean isCorporate, Boolean isActive)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| isoCode | String |  |
| conversionRate | Decimal |  |
| isCorporate | Boolean |  |
| isActive | Boolean |  |

### IsoAmount Class

An amount as a `SOQL` ISO currency literal ( `EUR5000` ): `SOQL` compares it with each record&#x27;s amount in that 
record&#x27;s currency. Its ISO code is checked against the active currencies before it is built, so it can be inlined. 
In memory (Bucket rules, Measure conditions) it compares as `corporateAmount` , so rows must hold corporate amounts.

**Implements**

BoardCondition.InMemoryOperand

#### Fields
##### `isoCode`

###### Signature
```apex
public final isoCode
```

###### Type
String

---

##### `amount`

###### Signature
```apex
public final amount
```

###### Type
Decimal

---

##### `corporateAmount`

`amount` in the corporate currency.

###### Signature
```apex
public final corporateAmount
```

###### Type
Decimal

#### Constructors
##### `IsoAmount(isoCode, amount, corporateAmount)`

###### Signature
```apex
private IsoAmount(String isoCode, Decimal amount, Decimal corporateAmount)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| isoCode | String |  |
| amount | Decimal |  |
| corporateAmount | Decimal |  |

#### Methods
##### `inMemoryValue()`

###### Signature
```apex
public Object inMemoryValue()
```

###### Return Type
**Object**

---

##### `toSoql()`

###### Signature
```apex
public String toSoql()
```

###### Return Type
**String**

### CurrencyOptions Class

What a Config editor needs to offer currencies: hidden entirely in single-currency orgs.

#### Fields
##### `multiCurrency`

`AURAENABLED`

###### Signature
```apex
public multiCurrency
```

###### Type
Boolean

---

##### `corporateIsoCode`

`AURAENABLED`

###### Signature
```apex
public corporateIsoCode
```

###### Type
String

---

##### `isoCodes`

`AURAENABLED`

Active ISO codes, sorted.

###### Signature
```apex
public isoCodes
```

###### Type
List<String>

### CellTarget Class

Where `recordToDisplay` converts to, and which flattened paths it may convert (null: all).

#### Fields
##### `displayIsoCode`

###### Signature
```apex
public final displayIsoCode
```

###### Type
String

---

##### `paths`

###### Signature
```apex
public final paths
```

###### Type
Set<String>

#### Constructors
##### `CellTarget(displayIsoCode, paths)`

###### Signature
```apex
private CellTarget(String displayIsoCode, Set<String> paths)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| displayIsoCode | String |  |
| paths | Set<String> |  |