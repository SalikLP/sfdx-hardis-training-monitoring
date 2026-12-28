<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# Case

## Schema

```mermaid
graph TD
Case["Case"]:::mainObject
click Case "../Case/"


classDef object fill:#D6E9FF,stroke:#0070D2,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef customObject fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef customObjectManaged fill:#FFD8B2,stroke:#CC5500,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainObject fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

```


<!-- Object description -->

## Fields

| Name | Label | Type | Description |
| :-------- | :---- | :--: | :---------- | 
| AccountId |  | Lookup | <!-- --> |
| AssetId |  | Lookup | <!-- --> |
| BusinessHoursId |  | Lookup | <!-- --> |
| ClosedDate |  |  | <!-- --> |
| Comments |  |  | <!-- --> |
| ContactEmail |  |  | <!-- --> |
| ContactFax |  |  | <!-- --> |
| ContactId |  | Lookup | <!-- --> |
| ContactMobile |  |  | <!-- --> |
| ContactPhone |  |  | <!-- --> |
| CurrencyIsoCode |  |  | <!-- --> |
| Description |  |  | <!-- --> |
| EngineeringReqNumber__c | Engineering Req Number | Text | <!-- --> |
| EntitlementId |  | Lookup | <!-- --> |
| IsClosedOnCreate |  |  | <!-- --> |
| IsEscalated |  |  | <!-- --> |
| IsStopped |  |  | <!-- --> |
| MilestoneStatus |  |  | <!-- --> |
| MilestoneStatusIcon |  |  | <!-- --> |
| Origin |  | Picklist | <!-- --> |
| OwnerId |  | Lookup | <!-- --> |
| ParentId |  | Lookup | <!-- --> |
| PotentialLiability__c | Potential Liability | Picklist | <!-- --> |
| Priority |  | Picklist | <!-- --> |
| Product__c | Product | Picklist | <!-- --> |
| ProductId |  | Lookup | <!-- --> |
| Reason |  | Picklist | <!-- --> |
| ServiceContractId |  | Lookup | <!-- --> |
| SlaExitDate |  |  | <!-- --> |
| SlaStartDate |  |  | <!-- --> |
| SLAViolation__c | SLA Violation | Picklist | <!-- --> |
| SourceId |  | Lookup | <!-- --> |
| Status |  | Picklist | <!-- --> |
| StopStartDate |  |  | <!-- --> |
| Subject |  |  | <!-- --> |
| SuppliedCompany |  |  | <!-- --> |
| SuppliedEmail |  |  | <!-- --> |
| SuppliedName |  |  | <!-- --> |
| SuppliedPhone |  |  | <!-- --> |
| Type |  | Picklist | <!-- --> |


## Related Flows

| Object | Name | Type | Description | Status |
| :----  | :-------- | :--: | :---------- | :----- |
| 💻 | [Service_Command_Board](../flows/Service_Command_Board.md) [🕒](../flows/Service_Command_Board-history.md) | Screen Flow | Reference Screen Flow Board: a footerless screen of 1-, 4-, and 2-column Flow Sections hosting the Board Filter Bar, Metric, Bar Chart, and Table Widgets on Board id serviceCommand. Optional recordId input scopes the Board to a record when the Flow is embedded on a Record Page. | Draft |








## Related Assignment Rules

| Assignment Rule | Is Active |
|     :----       |  :--: | 
| [Case.Standard](../assignmentRules/Case.Standard.md) | true |




## Related Escalation Rules

| Escalation Rule | Is Active |
|     :----       |  :--: | 
| [Case.Standard](../escalationRules/Case.Standard.md) | true |


## Related Apex Classes

| Apex Class | Type |
| :----      | :--: | 
| [BoardAveragePerRecord](../apex/BoardAveragePerRecord.md) | Class |
| [BoardAveragePerRecordTest](../apex/BoardAveragePerRecordTest.md) | Test |
| [BoardBucketField](../apex/BoardBucketField.md) | Class |
| [BoardBucketFieldTest](../apex/BoardBucketFieldTest.md) | Test |
| [BoardChartEngine](../apex/BoardChartEngine.md) | Lightning Controller |
| [BoardChartEngineTest](../apex/BoardChartEngineTest.md) | Test |
| [BoardChartPanels](../apex/BoardChartPanels.md) | Class |
| [BoardChartQuery](../apex/BoardChartQuery.md) | Lightning Controller |
| [BoardChartQueryBucketTest](../apex/BoardChartQueryBucketTest.md) | Test |
| [BoardCondition](../apex/BoardCondition.md) | Class |
| [BoardConditionTest](../apex/BoardConditionTest.md) | Test |
| [BoardCrossObjectMeasures](../apex/BoardCrossObjectMeasures.md) | Lightning Controller |
| [BoardCurrencyConverter](../apex/BoardCurrencyConverter.md) | Lightning Controller |
| [BoardCurrencyConverterTest](../apex/BoardCurrencyConverterTest.md) | Test |
| [BoardDataProviderRows](../apex/BoardDataProviderRows.md) | Class |
| [BoardDataProviders](../apex/BoardDataProviders.md) | Class |
| [BoardDescribe](../apex/BoardDescribe.md) | Class |
| [BoardErrors](../apex/BoardErrors.md) | Lightning Controller |
| [BoardForecastingQuota](../apex/BoardForecastingQuota.md) | Class |
| [BoardForecastingQuotaTest](../apex/BoardForecastingQuotaTest.md) | Test |
| [BoardFormula](../apex/BoardFormula.md) | Class |
| [BoardFormulaMeasures](../apex/BoardFormulaMeasures.md) | Lightning Controller |
| [BoardFormulaMeasuresTest](../apex/BoardFormulaMeasuresTest.md) | Test |
| [BoardFormulaTest](../apex/BoardFormulaTest.md) | Test |
| [BoardQueryService](../apex/BoardQueryService.md) | Lightning Controller |
| [BoardQueryServiceChildRowsTest](../apex/BoardQueryServiceChildRowsTest.md) | Test |
| [BoardQueryServiceEmptyFilledTest](../apex/BoardQueryServiceEmptyFilledTest.md) | Test |
| [BoardQueryServiceRowActionsTest](../apex/BoardQueryServiceRowActionsTest.md) | Test |
| [BoardQueryServiceSearchTest](../apex/BoardQueryServiceSearchTest.md) | Test |
| [BoardQueryServiceTableGroupingTest](../apex/BoardQueryServiceTableGroupingTest.md) | Test |
| [BoardQueryServiceTableTest](../apex/BoardQueryServiceTableTest.md) | Test |
| [BoardQueryServiceTeamTest](../apex/BoardQueryServiceTeamTest.md) | Test |
| [BoardQueryServiceTest](../apex/BoardQueryServiceTest.md) | Test |
| [BoardQuotaProvider](../apex/BoardQuotaProvider.md) | Class |
| [BoardSchemaService](../apex/BoardSchemaService.md) | Lightning Controller |
| [BoardSchemaServiceTest](../apex/BoardSchemaServiceTest.md) | Test |
| [BoardTableAggregate](../apex/BoardTableAggregate.md) | Lightning Controller |
| [BoardTableAggregateCursor](../apex/BoardTableAggregateCursor.md) | Lightning Controller |
| [BoardTableAggregateEngine](../apex/BoardTableAggregateEngine.md) | Class |
| [BoardTableAggregateEngineTest](../apex/BoardTableAggregateEngineTest.md) | Test |
| [BoardTableBucketColumns](../apex/BoardTableBucketColumns.md) | Class |
| [BoardTableBucketGroup](../apex/BoardTableBucketGroup.md) | Class |
| [BoardTableEngine](../apex/BoardTableEngine.md) | Lightning Controller |
| [BoardTableGrouping](../apex/BoardTableGrouping.md) | Lightning Controller |
| [BoardTableGroupLevel](../apex/BoardTableGroupLevel.md) | Class |
| [BoardTableQuery](../apex/BoardTableQuery.md) | Lightning Controller |
| [ProtoTableQueryService](../apex/ProtoTableQueryService.md) | Lightning Controller |


## Related Lightning Web Components

| Component | Description | Exposed | Targets |
| :-------- | :---------- | :-----: | :------------- |
| [boardBarWidget](../lwc/boardBarWidget.md) | Unified vertical and horizontal bar chart widget for Board component library | ✅ | lightning__FlowScreen, lightning__AppPage, lightning__HomePage, lightning__RecordPage |
| [boardChartColours](../lwc/boardChartColours.md) | Board Chart Colours | ❌ |  |
| [boardChartPanels](../lwc/boardChartPanels.md) | <!-- --> | ❌ |  |
| [boardChartSetupSteps](../lwc/boardChartSetupSteps.md) | Board Chart Setup Steps | ❌ |  |
| [boardConditionRow](../lwc/boardConditionRow.md) | Board Condition Row | ❌ |  |
| [boardConfigCurrency](../lwc/boardConfigCurrency.md) | Board CPE Config Currency | ❌ |  |
| [boardConfigUtils](../lwc/boardConfigUtils.md) | Board Config Utils | ❌ |  |
| [boardContextStore](../lwc/boardContextStore.md) | Board Context Store | ❌ |  |
| [boardCpeCrossObjectMeasure](../lwc/boardCpeCrossObjectMeasure.md) | Board CPE Cross-object Measure | ❌ |  |
| [boardCpeObjectFieldPicker](../lwc/boardCpeObjectFieldPicker.md) | Board CPE searchable object picker, capability-filtered field picker, and relationship path builder | ❌ |  |
| [boardCpeTotalRow](../lwc/boardCpeTotalRow.md) | Board CPE Total Row | ❌ |  |
| [boardCpeUtils](../lwc/boardCpeUtils.md) | Board CPE Utils | ❌ |  |
| [boardCrossObjectMeasure](../lwc/boardCrossObjectMeasure.md) | <!-- --> | ❌ |  |
| [boardFilterDialog](../lwc/boardFilterDialog.md) | Board Filter Definitions Config Dialog | ❌ |  |
| [boardFilterSetupSteps](../lwc/boardFilterSetupSteps.md) | Board Filter Setup Steps | ❌ |  |
| [boardFilterWidget](../lwc/boardFilterWidget.md) | Declarative filter bar widget for Board component library | ✅ | lightning__FlowScreen, lightning__AppPage, lightning__HomePage, lightning__RecordPage |
| [boardFixedColourEditor](../lwc/boardFixedColourEditor.md) | Board Fixed Colour Editor | ❌ |  |
| [boardMetricWidget](../lwc/boardMetricWidget.md) | Declarative KPI metric widget for Board component library | ✅ | lightning__FlowScreen, lightning__AppPage, lightning__HomePage, lightning__RecordPage |
| [boardSetupFilterDefinitions](../lwc/boardSetupFilterDefinitions.md) | Board Setup Filter Definitions | ❌ |  |
| [boardSetupSteps](../lwc/boardSetupSteps.md) | <!-- --> | ❌ |  |
| [boardTableWidget](../lwc/boardTableWidget.md) | Declarative table widget with child row expansion for Board component library | ✅ | lightning__FlowScreen, lightning__AppPage, lightning__HomePage, lightning__RecordPage |






## Related Lightning Pages

| Lightning Page | Type |
| :----      | :--: | 
| [Service_Command_Board](../pages/Service_Command_Board.md) | App Page |


## Related Profiles

| Profile | User License |
| :----      | :--: | 
| [Admin](../profiles/Admin.md) | Salesforce |
| [Analytics Cloud Integration User](../profiles/Analytics%20Cloud%20Integration%20User.md) | Analytics Cloud Integration User |
| [Analytics Cloud Security User](../profiles/Analytics%20Cloud%20Security%20User.md) | Analytics Cloud Integration User |
| [Anypoint Integration](../profiles/Anypoint%20Integration.md) | Identity |
| [Authenticated Website](../profiles/Authenticated%20Website.md) | Authenticated Website |
| [B2B Reordering Portal Buyer Profile](../profiles/B2B%20Reordering%20Portal%20Buyer%20Profile.md) | External Apps Login |
| [Chatter External User](../profiles/Chatter%20External%20User.md) | Chatter External |
| [Chatter Free User](../profiles/Chatter%20Free%20User.md) | Chatter Free |
| [Chatter Moderator User](../profiles/Chatter%20Moderator%20User.md) | Chatter Free |
| [ContractManager](../profiles/ContractManager.md) | Salesforce |
| [Cross Org Data Proxy User](../profiles/Cross%20Org%20Data%20Proxy%20User.md) | XOrg Proxy User |
| [Custom%3A Marketing Profile](../profiles/Custom%253A%20Marketing%20Profile.md) | Salesforce |
| [Custom%3A Sales Profile](../profiles/Custom%253A%20Sales%20Profile.md) | Salesforce |
| [Custom%3A Support Profile](../profiles/Custom%253A%20Support%20Profile.md) | Salesforce |
| [Customer Community Login User](../profiles/Customer%20Community%20Login%20User.md) | Customer Community Login |
| [Customer Community Plus Login User](../profiles/Customer%20Community%20Plus%20Login%20User.md) | Customer Community Plus Login |
| [Customer Community Plus User](../profiles/Customer%20Community%20Plus%20User.md) | Customer Community Plus |
| [Customer Community User](../profiles/Customer%20Community%20User.md) | Customer Community |
| [Customer Portal Manager Custom](../profiles/Customer%20Portal%20Manager%20Custom.md) | Customer Portal Manager Custom |
| [Customer Portal Manager Standard](../profiles/Customer%20Portal%20Manager%20Standard.md) | Customer Portal Manager Standard |
| [Einstein Agent User](../profiles/Einstein%20Agent%20User.md) | Einstein Agent |
| [External Apps Login User](../profiles/External%20Apps%20Login%20User.md) | External Apps Login |
| [External Einstein Agent User](../profiles/External%20Einstein%20Agent%20User.md) | External Einstein Agent |
| [External Identity User](../profiles/External%20Identity%20User.md) | External Identity |
| [Force%2Ecom - App Subscription User](../profiles/Force%252Ecom%20-%20App%20Subscription%20User.md) | Force.com - App Subscription |
| [Force%2Ecom - Free User](../profiles/Force%252Ecom%20-%20Free%20User.md) | Force.com - Free |
| [Gold Partner User](../profiles/Gold%20Partner%20User.md) | Gold Partner |
| [Helios Crew](../profiles/Helios%20Crew.md) | Salesforce |
| [High Volume Customer Portal User](../profiles/High%20Volume%20Customer%20Portal%20User.md) | High Volume Customer Portal |
| [HighVolumePortal](../profiles/HighVolumePortal.md) | High Volume Customer Portal |
| [Identity User](../profiles/Identity%20User.md) | Identity |
| [MarketingProfile](../profiles/MarketingProfile.md) | Salesforce |
| [Minimum Access - API Only Integrations](../profiles/Minimum%20Access%20-%20API%20Only%20Integrations.md) | Salesforce Integration |
| [Minimum Access - Salesforce](../profiles/Minimum%20Access%20-%20Salesforce.md) | Salesforce |
| [Partner App Subscription User](../profiles/Partner%20App%20Subscription%20User.md) | Partner App Subscription |
| [Partner Community Login User](../profiles/Partner%20Community%20Login%20User.md) | Partner Community Login |
| [Partner Community User](../profiles/Partner%20Community%20User.md) | Partner Community |
| [PlatformPortal](../profiles/PlatformPortal.md) | Authenticated Website |
| [Read Only](../profiles/Read%20Only.md) | Salesforce |
| [Salesforce API Only System Integrations](../profiles/Salesforce%20API%20Only%20System%20Integrations.md) | Salesforce Integration |
| [Silver Partner User](../profiles/Silver%20Partner%20User.md) | Silver Partner |
| [SolutionManager](../profiles/SolutionManager.md) | Salesforce |
| [Standard](../profiles/Standard.md) | Salesforce |
| [StandardAul](../profiles/StandardAul.md) | Salesforce Platform |
| [Work%2Ecom Only User](../profiles/Work%252Ecom%20Only%20User.md) | Work.com Only |


## Related Permission Sets

| Permission Set | User License |
| :----      | :--: | 
| [sfdcInternalInt__sfdc_scrt2](../permissionsets/sfdcInternalInt__sfdc_scrt2.md) | None |


[![SFDX-Hardis is provided by Cloudity](https://raw.githubusercontent.com/hardisgroupcom/sfdx-hardis/refs/heads/main/docs/assets/images/cloudity-banner.png)](https://cloudity.com?ref=sfdxhardis)

_Documentation generated with [sfdx-hardis](https://sfdx-hardis.cloudity.com), by [Cloudity](https://www.cloudity.com/) & [friends](https://github.com/hardisgroupcom/sfdx-hardis/graphs/contributors)_
