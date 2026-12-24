
# Automated Reporting & Notifications
![Automated Reporting and Notifications - Workflow Illustration](../../assets/automated-reporting-notifications.png)
## Project Overview

A Microsoft Power Automate Cloud demo designed to automate scheduled business reporting, process Excel records, calculate summary metrics, and deliver formatted email reports to designated recipients.

This workflow addresses a common business requirement where employees manually collect data, prepare daily reports, and distribute updates to management.

**Project Type:** Technical Portfolio Demo  
**Implementation Status:** Documented workflow design  
**Platform:** Microsoft Power Automate Cloud

## Business Problem

Many businesses rely on spreadsheets to track sales, operational activities, and business performance.

Manual reporting can lead to:

- Repetitive data collection and calculations
- Delayed management updates
- Inconsistent reporting formats
- Human errors in calculations
- Limited visibility into business performance

## Proposed Solution

The proposed workflow runs on a predefined schedule, retrieves business records from an Excel workbook stored in SharePoint, filters relevant data, calculates summary metrics, and generates a formatted HTML email report.

Processing details are recorded in a SharePoint list for monitoring and traceability.

## Tools and Technologies

| Technology | Purpose |
| --- | --- |
| Microsoft Power Automate Cloud | Workflow orchestration |
| Excel Online (Business) | Business data retrieval |
| Microsoft SharePoint | Workbook storage and reporting logs |
| Microsoft Outlook | Automated report delivery |
| Power Automate Expressions | Data filtering and calculations |
| HTML | Formatted email reporting |
| Scheduled Cloud Flow | Recurring workflow execution |

## Workflow Architecture

```mermaid
flowchart TD
    A[Scheduled recurrence trigger] --> B[Retrieve Excel table records]
    B --> C[Filter records by reporting date]
    C --> D{Records available?}
    D -->|Yes| E[Calculate summary metrics]
    E --> F[Generate HTML report]
    F --> G[Send Outlook email report]
    D -->|No| H[Generate no-data notification]
    H --> G
    G --> I[Record reporting details]
    I --> J[Workflow completed]
    B -.-> K[Failure handling]
    G -.-> K
    K --> L[Record error when available]
```

## Reporting Schedule

The proposed workflow runs every business day.

Example schedule:

- Frequency: Weekly
- Interval: 1 week
- Days: Monday to Friday
- Execution Time: 9:00 AM
- Time Zone: Configurable business time zone
- Reporting Period: Previous calendar day

The schedule and reporting period can be adjusted according to business requirements.

## Excel Data Configuration

Create an Excel workbook named:

`business-records.xlsx`

Store the workbook in an authorized SharePoint document library.

Create an Excel table named:

`BusinessRecords`

| Column Name | Data Type | Purpose |
| --- | --- | --- |
| RecordID | Text | Unique record identifier |
| RecordDate | Text | Reporting date in YYYY-MM-DD format |
| Department | Text | Business department |
| Category | Text | Record classification |
| Description | Text | Business activity description |
| Amount | Number | Transaction or activity value |
| Status | Text | Completed, Pending, or Cancelled |

All sample records should contain fictional business information.

## Reporting Metrics

The proposed report includes:

- Total records
- Completed records
- Pending records
- Cancelled records
- Total completed transaction amount
- Completion percentage

Only completed records contribute to the completed transaction amount.

Completion percentage is calculated using:

Completed Records / Total Records x 100

When no records are available, the completion percentage is reported as zero.

## SharePoint Configuration

Create a SharePoint list named:

`Automated Reporting Log`

| Column Name | Data Type | Purpose |
| --- | --- | --- |
| Title | Single line of text | Report identifier |
| ReportDate | Date and time | Reporting period |
| ExecutionDate | Date and time | Workflow execution timestamp |
| TotalRecords | Number | Number of matching records |
| CompletedRecords | Number | Completed record count |
| PendingRecords | Number | Pending record count |
| CancelledRecords | Number | Cancelled record count |
| TotalAmount | Number | Completed transaction amount |
| Recipient | Single line of text | Authorized report recipient |
| Status | Choice | Sent, No Data, Failed |
| ErrorDetails | Multiple lines of text | Processing failure information |

## Workflow Configuration

### 1. Scheduled Trigger

Create a scheduled cloud flow using the Recurrence trigger.

Configure the frequency, execution time, business days, and time zone.

### 2. Determine Reporting Date

Use a Compose action to calculate the previous calendar day.

Example expression for a UTC-based reporting period:

```text
formatDateTime(addDays(utcNow(),-1),'yyyy-MM-dd')
```

For local business reporting, convert the current timestamp to the configured business time zone before calculating the reporting date.

### 3. Retrieve Business Records

Use the Excel Online (Business) action:

`List rows present in a table`

Configure:

- Location: SharePoint site
- Document Library: Authorized document library
- File: business-records.xlsx
- Table: BusinessRecords

Enable pagination when the expected number of records exceeds the default retrieval limit.

### 4. Filter Reporting Records

Use a Filter array action to select records matching the calculated reporting date.

Compare RecordDate with the reporting date in YYYY-MM-DD format.

### 5. Calculate Summary Metrics

Initialize numeric variables for:

- Total records
- Completed records
- Pending records
- Cancelled records
- Total completed transaction amount

Use Apply to each and conditional logic to process filtered records.

Validate numeric values before performing calculations.

Keep loop execution sequential when updating shared variables.

### 6. Calculate Completion Percentage

Use a condition to verify that the total record count is greater than zero.

Calculate the completion percentage only when records are available.

Otherwise, assign a value of zero to prevent division-by-zero errors.

### 7. Generate HTML Report

Use Compose and Create HTML table actions to prepare a formatted report.

The report should include:

- Report title
- Reporting date
- Summary metrics
- Business record details
- Workflow generation timestamp

Encode or sanitize untrusted text before inserting it into custom HTML.

### 8. Send Email Report

Use the Office 365 Outlook action:

`Send an email (V2)`

Configure:

- To: Authorized internal recipients
- Subject: Daily Business Performance Report
- Body: Generated HTML report

If no matching records are available, send a no-data notification instead.

### 9. Record Reporting Details

Use the SharePoint action:

`Create item`

Store the reporting date, execution timestamp, calculated metrics, recipient, and processing status in the Automated Reporting Log.

## Illustrative Report Output

| Metric | Example Value |
| --- | --- |
| Total Records | 10 |
| Completed Records | 7 |
| Pending Records | 2 |
| Cancelled Records | 1 |
| Completed Transaction Amount | $4,850.00 |
| Completion Percentage | 70% |

These values are fictional examples of the intended report format, not actual workflow execution results.

## Proposed Error Handling

Use Scope actions and Configure run after settings to separate normal processing from failure handling.

Planned failure scenarios include:

- Excel workbook unavailable
- Invalid Excel table configuration
- Missing or invalid numeric values
- SharePoint connection failure
- Insufficient access permissions
- Outlook email delivery failure

Record error details when the logging connection remains available.

Review Power Automate run history when processing or logging fails.

## Planned Test Cases

| Test Scenario | Expected Result |
| --- | --- |
| Scheduled execution | Workflow starts at the configured time |
| Valid Excel records | Business data retrieved successfully |
| Reporting date filter | Only matching records are included |
| Completed transactions | Correct completed amount calculated |
| Mixed record statuses | Accurate status counts generated |
| Empty reporting period | No-data notification generated |
| Invalid numeric value | Validation or failure handling initiated |
| Successful report generation | Formatted email report sent |
| SharePoint logging | Reporting details recorded |
| Connector failure | Failure handling initiated |

These scenarios represent planned testing, not verified execution results.

## Setup Instructions

1. Access an authorized Microsoft 365 test environment.
2. Create the Excel workbook and BusinessRecords table.
3. Populate the table with fictional business records.
4. Upload the workbook to SharePoint.
5. Create the Automated Reporting Log list.
6. Open Microsoft Power Automate.
7. Create a scheduled cloud flow.
8. Configure the recurrence trigger and reporting date.
9. Add Excel retrieval and filtering actions.
10. Configure summary calculations.
11. Generate the HTML report.
12. Configure Outlook email delivery.
13. Add SharePoint reporting logs.
14. Configure error handling.
15. Execute the workflow in a test environment.
16. Review run history and validate calculated results.

## Expected Business Benefits

- Reduced manual reporting effort
- Consistent report formatting
- Timely business performance updates
- Reduced manual calculation errors
- Improved reporting traceability
- Centralized execution records

## Future Enhancements

- Weekly and monthly performance reports
- Department-specific reporting
- Microsoft Teams notifications
- Power BI integration
- KPI threshold alerts
- Automated management dashboards
- AI-generated report summaries
- Duplicate report prevention

## Security and Privacy

- Use fictional or authorized business data.
- Restrict workbook and SharePoint access.
- Send reports only to authorized recipients.
- Do not expose confidential business records.
- Do not publish credentials or access tokens.
- Follow organizational data retention policies.

## Project Status

The workflow architecture, reporting logic, configuration approach, setup instructions, and planned testing scenarios are documented.

Implementation screenshots, verified execution results, and native workflow export files will be added after implementation and testing.

## Disclaimer

This project is a technical portfolio demonstration based on a realistic business automation use case. It is not a live client implementation.
