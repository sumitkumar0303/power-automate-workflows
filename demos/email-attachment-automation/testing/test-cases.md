
# Workflow Test Cases

## Email Attachment Automation

This document defines the planned testing approach for the automated email attachment processing workflow.

**Test Environment:** Microsoft Power Automate Cloud  
**Test Type:** Functional and integration testing  
**Execution Status:** Not executed

## Testing Objectives

- Verify automated email trigger execution.
- Validate supported file type filtering.
- Verify multiple attachment processing.
- Confirm SharePoint document storage.
- Validate unique filename generation.
- Verify processing logs and summary notifications.
- Identify potential workflow failures.

## Prerequisites

- Authorized Microsoft 365 test environment
- Configured Power Automate cloud flow
- Active Outlook and SharePoint connections
- Configured Email Attachments document library
- Configured Attachment Processing Log list
- Non-confidential sample documents
- Authorized test mailbox

## Functional Test Cases

| Test ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- |
| TC-001 | Email with PDF attachment | PDF saved to SharePoint | Not Run |
| TC-002 | Email with DOCX attachment | Document saved successfully | Not Run |
| TC-003 | Email with XLSX attachment | Spreadsheet saved successfully | Not Run |
| TC-004 | Email with CSV attachment | CSV file saved successfully | Not Run |
| TC-005 | Email with multiple attachments | Supported files processed individually | Not Run |
| TC-006 | Email without attachments | No document processing occurs | Not Run |
| TC-007 | Unsupported ZIP attachment | Attachment skipped and logged | Not Run |
| TC-008 | Inline email signature image | Inline attachment skipped | Not Run |
| TC-009 | Repeated attachment filename | Unique stored filename generated | Not Run |
| TC-010 | Uppercase file extension | Supported extension recognized | Not Run |
| TC-011 | Successful file creation | Processing record created | Not Run |
| TC-012 | Attachment processing completed | Summary notification generated | Not Run |
| TC-013 | Mixed supported and unsupported files | Correct saved and skipped counts | Not Run |

## Failure and Edge Case Testing

The following scenarios require the proposed error handling to be configured before execution.

| Test ID | Test Scenario | Expected Observation | Status |
| --- | --- | --- | --- |
| TC-014 | Attachment retrieval failure | Failure identified in run history | Not Run |
| TC-015 | Invalid SharePoint filename | File creation rejected or validation triggered | Not Run |
| TC-016 | SharePoint connection unavailable | Connector failure identified | Not Run |
| TC-017 | Insufficient library permissions | File creation action fails | Not Run |
| TC-018 | Processing log creation failure | Logging failure identified | Not Run |
| TC-019 | Outlook notification failure | Notification action fails | Not Run |
| TC-020 | One attachment fails in a batch | Remaining attachments continue where configured | Not Run |

## Test Execution Procedure

1. Configure the workflow in an authorized test environment.
2. Prepare sample documents using fictional data.
3. Send test emails to the configured mailbox.
4. Review the Power Automate run history.
5. Verify attachment filtering and processing.
6. Check generated filenames in SharePoint.
7. Confirm processing log records.
8. Verify summary notification contents.
9. Record actual results for each test case.
10. Repeat applicable failure and edge case scenarios.

## Acceptance Criteria

The demo will be considered functionally validated when:

- Supported attachments are stored successfully.
- Unsupported and inline attachments are excluded.
- Multiple attachments are processed individually.
- Repeated filenames do not overwrite existing documents.
- Processing logs reflect actual outcomes.
- Summary notification counts match processing results.
- Configured error handling behaves as expected.

## Supporting Files

- [Project documentation](../README.md)
- [Sample attachment metadata](../sample-data/email-attachments.csv)
- [Workflow configuration reference](../configuration/workflow-config.json)

The sample CSV contains fictional attachment metadata. Actual test emails and sample document files must be prepared separately.

## Test Results

No execution results have been recorded yet.

Actual results, implementation screenshots, and workflow run details will be documented after the workflow is implemented and tested.

## Notes

This document represents a planned testing approach for a technical portfolio demonstration. It does not claim successful execution, production validation, or client implementation.
