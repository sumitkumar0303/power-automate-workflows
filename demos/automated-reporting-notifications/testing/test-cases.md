
# Test Cases – Automated Reporting & Notifications

## Testing Overview

This document defines planned functional test cases for the Automated Reporting & Notifications workflow using fictional business records.

## Test Environment

- Microsoft Power Automate Cloud
- Microsoft Excel Online (Business)
- Microsoft SharePoint Online
- Office 365 Outlook
- Sample business records

## Functional Test Cases

| Test ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| TC-01 | Scheduled workflow trigger | Workflow starts at the configured time | Not Executed |
| TC-02 | Retrieve Excel records | Records are retrieved from the configured Excel table | Not Executed |
| TC-03 | Filter records by reporting date | Only records matching the reporting date are processed | Not Executed |
| TC-04 | Calculate total records | Correct record count is generated | Not Executed |
| TC-05 | Calculate status metrics | Completed, pending and cancelled records are counted correctly | Not Executed |
| TC-06 | Calculate completed amount | Only completed record amounts are included | Not Executed |
| TC-07 | Calculate completion percentage | Correct percentage is calculated | Not Executed |
| TC-08 | Generate HTML report | A formatted report is generated | Not Executed |
| TC-09 | Send email notification | Report is sent to the configured recipient | Not Executed |
| TC-10 | Create SharePoint log | Reporting activity is recorded | Not Executed |
| TC-11 | No matching records | No-data notification is generated without division errors | Not Executed |
| TC-12 | Invalid numeric value | Invalid data is detected and handled | Not Executed |
| TC-13 | Excel connection failure | Failure is captured through planned error handling | Not Executed |
| TC-14 | Email delivery failure | Failed delivery is recorded when logging is available | Not Executed |
| TC-15 | SharePoint connection failure | Logging failure is identifiable in run history | Not Executed |
| TC-16 | Weekend reporting coverage | Scheduling limitations are identified and reviewed | Not Executed |

## Expected Sample Results

The following values are reference expectations from the workflow configuration and must be verified against the sample CSV before execution.

| Metric | 2027-01-11 | 2027-01-12 |
|---|---:|---:|
| Total Records | 10 | 5 |
| Completed | 7 | 3 |
| Pending | 2 | 1 |
| Cancelled | 1 | 1 |
| Completed Amount (USD) | 4850.00 | 2600.00 |
| Completion Percentage | 70% | 60% |

## Acceptance Criteria

- Scheduled execution follows the configured recurrence.
- Reporting date calculations are accurate.
- Summary metrics match the source records.
- HTML reports are readable and correctly formatted.
- Notifications reach authorized recipients.
- Reporting activity is recorded in SharePoint.
- Empty datasets are handled without calculation errors.
- Workflow failures are identifiable.
- No confidential information or credentials are exposed.

## Test Execution Summary

| Metric | Count |
|---|---:|
| Total Planned Test Cases | 16 |
| Executed | 0 |
| Passed | 0 |
| Failed | 0 |
| Pending Execution | 16 |

## Testing Status

Test cases documented. Actual workflow execution and validation are pending.

## Disclaimer

This project is a personal technical portfolio demonstration. The test cases describe expected workflow behavior and do not represent verified production results or completed client projects.
