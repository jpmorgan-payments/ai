# Reporting

The Reporting API is a modular interface used to configure, customize, and retrieve reports across the payment lifecycle.

For additional information, refer to the [Reporting API overview](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Foverview.md)

## When to Use

- Reconcile settlement, deposit, dispute, and fee activity against your own records
- Run JPM's preset reports, or build custom reports with your own fields, filters, and sort order
- Generate reports ad hoc or on a daily schedule, then download them as files

## Authentication

Authentication is handled by the merchant's auth module (set up via the `jpm-oauth` skill). Import `getAccessToken` (or your language's equivalent) from that module and use it as `Authorization: Bearer <token>` on every Reporting API call. Do **not** reimplement OAuth here — the auth module already caches tokens correctly per JPM guidance.

## Base URLs

| Env | URL | Env var |
|-----|-----|---------|
| CAT | `https://api.reports.test.jpmorgan.com` | `JPM_REPORTING_URL` |
| PROD | `https://api.reports.jpmorgan.com` | `JPM_REPORTING_URL` |

Reporting doesn't share the `api-ms` host root used by Online Payments, 3DS, and Account Updater, and its CAT and PROD hosts sit on different domains — never derive one from the other. `JPM_REPORTING_URL` holds the host only, because the paths don't share one prefix: everything is under `/api/v1/…` except reporting groups, which are under `/v1/…`. Keep both as written — normalizing to one prefix will 404. If the merchant's RM provides a different Reporting host, use that.

## How Reporting works

``` mermaid
flowchart LR
    subgraph Merchant["🏪 Merchant"]
    end

    subgraph JPM["J.P.Morgan\nCommerce Platform"]
        API["Reporting API"]
        NAPI["Notifications API"]
        API -.-> NAPI
    end

    Merchant -- "1 · Run report" --> API
    Merchant -. "2 · Poll status" .-> API
    NAPI -. "2 · Status notification" .-> Merchant
    Merchant -- "3 · Download file" --> API

    style Merchant fill:#fff,stroke:#1a7a8a,color:#000
    style JPM fill:#1a7a8a,stroke:#1a7a8a,color:#fff
    style API fill:#d4f0f0,stroke:#1a7a8a,color:#000
    style NAPI fill:#fff,stroke:#1a7a8a,color:#000
```

### Getting the report URL

Generating a report doesn't return a link to it. `POST /api/v1/reports` only starts the run. To get a URL for viewing the report, make a second call to the report details endpoint once the run finishes:

1. `POST /api/v1/reports` to generate the report, then keep the returned `reportId`.
2. Wait until the run completes: poll `GET /api/v1/reports/{reportId}` or wait for a `reportStatusNotification` (see `jpm-notifications`).
3. `GET /api/v1/reports/{reportId}`. The fields under **`reportDetails.url`** in the response hold the URL for viewing the report.

Tell the merchant about this second call when you build or explain a Reporting integration. Code that stops after the `POST` has no way to show the user their report. If the merchant wants the file contents rather than a link, use `GET /api/v1/report-files/{reportId}` instead (see [Retrieve report files](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Fretrieve-reports.md)).

## Relevant Documentation

##### Reporting

- [Reporting](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Foverview.md) Review the types of reports you can generate, how to build reports and how to update report configurations with the Reporting API developer documentation.
- [Report types](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Freport-types.md) Review the report types supported by our Reporting API on the J.P.Morgan Developer Portal. These report types include pre-funded, post-funded, value added service, and standard reports.
- [Reporting groups](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Freporting-groups.md) Group entities with reporting groups for streamlined reporting. Create, manage, and customize multi-level groups to generate comprehensive reports with our Reporting API.
- [Testing](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Ftesting.md) Use our downloadable sample reports to create test scenarios for different reports and set up how and when you want to receive your reports.
- [Attribute glossary](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fattribute-catalogue.md) A glossary of the valid values and definitions for various attributes associated with the 3000 series report types.
- [Pagination](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpagination.md) Retrieve long-running reports without exceeding time-out limits through our pagination capability with the Reporting API.

###### Integration options

- [Quick integration](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fintegration-options%2Fquick-integration.md) Allows you to quickly integrate the Reporting API using preset reports.
- [Custom integration](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fintegration-options%2Fcustom-integration.md) Customize your reports to retrieve only the information you require at the schedule of your choosing.

###### Preset reports

- [Overview](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Foverview.md) Preset reports are enhanced standard reports that are pre-configured using the report types that is tailored to provide meaningful information on the payment lifecycle which can be used for research a
- [Account Updater report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Faccount-updated-report.md) Preset report type that provides a summary of account updater activities, detailing the volume and types of updates, as well as the methods used for all accounts processed during the reporting period.
- [Authorization Details report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fauthorization-report.md) Preset report type that provides a summary of the successful and unsuccessful authorizations and associated authorization details for each merchant order number.
- [Billing Schedule Activity report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fbilling-schedule-activity-report.md) Preset report type that provides both summary and detailed views at the billing cycle level and can be used to monitor and review all managed billing cycle activities offered by merchants.
- [Charge Summary report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fcharge-summary-report.md) Preset report that provides details of fees charged and associated tax for the selected reporting period.
- [Closed Batch Summary report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fclosed-batch-report.md) Preset report type that provides both summary and detailed views of closed batch (submission) activity.
- [Consumer Profile Overview report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fconsumer-profile-report.md) Provides a summary and detailed view on consumer profile information, such as the profile status, contact information, and the methods of payment.
- [Debit Authorization Aging report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fdebit-authorization-aging-report.md) Learn about how the Debit Authorization Aging report helps identify authorized debit transactions that were not completed as sales within three or more days.
- [Deposit Details report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fdeposit-details-report.md) Preset report that provides details of successful deposit transactions along with Interchange \& Assessment fees for the selected reporting period.
- [Deposit Activity Summary report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fdeposit-activity-summary-report.md) Summary of Sales and Refunds (Settled \& Conveyed), Fees and Adjustments, and Funds Transfer Activity for the selected reporting period.
- [Dispute Details report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fdispute-details-report.md) A detailed listing of chargebacks, ECP Returns and debit adjustments at each stage of the dispute lifecycle.
- [Exception Details report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Fexception-details-report.md) Summary of successful and unsuccessful transactions and details of unsuccessful transactions (Declined/Rejected/Cancelled/On-Hold).
- [Financial Activity Summary report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Ffinancial-activity-summary-report.md) Summary of conveyed and settled transactions, financially impacting chargebacks or disputes, interchange and assessment fees, processing fees, and other adjustments.
- [Funded Transaction Fee Details report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Ffunded-transaction-fee-details-report.md) Provides the transactions, details of associated transactional and non-transactional fees and the net financial activity for transactions processed during specified reporting period.
- [Interchange Qualification report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Finterchange-qualification-report.md) Provides a summary of transactions associated with various Interchange qualifications code and associated Interchange details for each merchant order number.
- [Recurring Program Next Billing report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Frecurring-program-billing-report.md) Preset report that provides both summary and detailed views at the recurring program level.
- [Token Provisioning \& Lifecycle report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Ftoken-lifecycle-report.md) Provides detailed insights into the process of tokenization, focusing on the provisioning of tokens and cryptograms for different methods of payment.
- [Transaction Fee Details report](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fpreset-reports%2Ftransaction-fee-details.md) Provides sale, refund, fee, and adjustments details for each merchant order number with emphasis on financial activity .

###### Report configurations

- [Scheduled and ad hoc](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Freport-configurations%2Fscheduled-and-adhoc.md) Configure scheduled and adhoc reports with the Reporting API. Define entity types, set report frequencies, and lean how to handle day light savings.
- [Advanced customizations](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Freport-configurations%2Fadvanced-customizations.md) Customize your report configurations by using advanced features such as aliases, aggregate operations and conditions, and additional calculations.

###### How To

- [Get report types](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Fget-report-types.md) Discover how the Reporting API enables you to view available report types and get details for a specific report type on the J.P.Morgan Developer Portal.
- [Manage report configurations](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Fmanage-report-configurations.md) Learn how to create, update, and get details of report configurations with the J.P. Morgan Developer Portal’s Reporting API.
- [Manage reporting groups](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Fmanage-reporting-groups.md) Learn how to create, retrieve, and update a reporting group with the J.P. Morgan Payments Developer Portal Reporting API.
- [Run reports](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Frun-reports.md) Learn how to run ad-hoc reports, check the status of report runs and more with the J.P.Morgan Developer Portal's Reporting API.
- [Retrieve report details](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Fretrieve-report-details.md) Discover how to retrieve report details for all reports or an individual report through our Reporting API on the J.P. Morgan Payments Developer Portal.
- [Retrieve report files](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Freporting%2Fhow-to%2Fretrieve-reports.md) Discover the J.P.Morgan Payments Developer Portal's multitude of ways to retrieve reports through our Reporting API via JSON payload or our Commerce Center user portal.

##### Reporting

- [Reporting](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Freporting%2Freporting-oas.md)
- [Reporting response codes](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Freporting%2Ferror-reason-codes---data-reports.md) Review our Reporting API response codes to determine what each success, denied, or error code means and potential causes for each response code type.
- [Reporting changelog](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Freporting%2Fchangelog.md) Stay updated with the latest versions and enhancements to the Reporting API. Review the changelog for spec and documentation updates in one place.

##### Notifications

- [Notifications](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Foverview.md) Integrate with the Notifications API to receive report status updates.

---

## Sample Requests

Use these sample requests to understand how to interact with the Reporting API and implement the quick and custom integration options. When generating code use these examples as a reference. Open a request to see its full payload.

### [Reporting / Report Types](https://github.com/jpmorgan-payments/api-collections/tree/refs/heads/main/merchant-services/Reporting/Report%20Types)

| Request | Method | Endpoint |
| --- | --- | --- |
| [Get a list of available report types](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Report%20Types/Get%20a%20list%20of%20available%20report%20types.bru) | GET | `{{reporting_url}}/v1/report-types` |
| [Get details for a specific report type](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Report%20Types/Get%20details%20for%20a%20specific%20report%20type.bru) | GET | `{{reporting_url}}/v1/report-types/3002` |

### [Reporting / Report Configurations](https://github.com/jpmorgan-payments/api-collections/tree/refs/heads/main/merchant-services/Reporting/Report%20Configurations)

| Request | Method | Endpoint |
| --- | --- | --- |
| [Get a list of available report configurations](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Report%20Configurations/Get%20a%20list%20of%20available%20report%20configurations.bru) | GET | `{{reporting_url}}/v1/report-configs` |
| [Get details for a specific report configuration](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Report%20Configurations/Get%20details%20for%20a%20specific%20report%20configuration.bru) | GET | `{{reporting_url}}/v1/report-configs/{{reportConfigId}}` |
| [Update an existing report configuration](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Report%20Configurations/Update%20an%20existing%20report%20configuration.bru) | PUT | `{{reporting_url}}/v1/report-configs/{{reportConfigId}}` |

### [Reporting / Reports](https://github.com/jpmorgan-payments/api-collections/tree/refs/heads/main/merchant-services/Reporting/Reports)

| Request | Method | Endpoint |
| --- | --- | --- |
| [Generate a report (Authorization Details report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Authorization%20Details%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Charge Summary report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Charge%20Summary%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Deposit Activity Summary report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Deposit%20Activity%20Summary%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Deposit Details report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Deposit%20Details%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Dispute Details report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Dispute%20Details%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Exception Details report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Exception%20Details%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Financial Activity Summary report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Financial%20Activity%20Summary%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Funded Transaction Fee Details report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Funded%20Transaction%20Fee%20Details%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Interchange Qualification report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Interchange%20Qualification%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (Transaction Fee Details report)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28Transaction%20Fee%20Details%20report%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (adhoc)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28adhoc%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Generate a report (daily)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Generate%20a%20report%20%28daily%29.bru) | POST | `{{reporting_url}}/v2/reports` |
| [Get a list of available reports](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Get%20a%20list%20of%20available%20reports.bru) | GET | `{{reporting_url}}/v2/reports` |
| [Get details for a specific report](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reports/Get%20details%20for%20a%20specific%20report.bru) | GET | `{{reporting_url}}/v2/reports/{{reportId}}` |

### [Reporting / Reporting Groups](https://github.com/jpmorgan-payments/api-collections/tree/refs/heads/main/merchant-services/Reporting/Reporting%20Groups)

| Request | Method | Endpoint |
| --- | --- | --- |
| [Create new reporting group](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reporting%20Groups/Create%20new%20reporting%20group.bru) | POST | `{{reportinggroups_url}}/reporting-groups` |
| [Get a list of available report reporting groups](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reporting%20Groups/Get%20a%20list%20of%20available%20report%20reporting%20groups.bru) | GET | `{{reportinggroups_url}}/reporting-groups` |
| [Get reporting group by id and type](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reporting%20Groups/Get%20reporting%20group%20by%20id%20and%20type.bru) | GET | `{{reportinggroups_url}}/reporting-groups?groupId={{reportingGroupId}}&groupType={{reportingGroupType}}` |
| [Get reporting group by id](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reporting%20Groups/Get%20reporting%20group%20by%20id.bru) | GET | `{{reportinggroups_url}}/reporting-groups?groupId={{reportingGroupId}}` |
| [Get reporting groups by type](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reporting%20Groups/Get%20reporting%20groups%20by%20type.bru) | GET | `{{reportinggroups_url}}/reporting-groups?groupType={{reportingGroupType}}` |
| [Modify reporting group](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Reporting/Reporting%20Groups/Modify%20reporting%20group.bru) | PATCH | `{{reportinggroups_url}}/reporting-groups/{{reportingGroupId}}` |
