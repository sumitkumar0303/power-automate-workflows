
# Workflow Test Cases

## Employee Leave Request Approval

This document defines the planned testing approach for the employee leave approval workflow.

**Test Environment:** Microsoft Power Automate Cloud  
**Test Type:** Functional and integration testing  
**Execution Status:** Not executed

## Testing Objectives

- Verify automated workflow triggering.
- Validate manager approval and rejection handling.
- Confirm SharePoint record updates.
- Verify employee email notifications.
- Identify potential workflow failures.

## Prerequisites

- Configured SharePoint list
- Microsoft Power Automate cloud flow
- Authorized Microsoft 365 test accounts
- Active SharePoint, Approvals, and Outlook connections
- Fictional employee leave request data

## Functional Test Cases

| Test ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- |
| TC-001 | Create a new leave request | Workflow triggers automatically | Not Run |
| TC-002 | Submit a valid manager email | Manager receives approval request | Not Run |
| TC-003 | Manager approves request | SharePoint status becomes Approved | Not Run |
| TC-004 | Manager rejects request | SharePoint status becomes Rejected | Not Run |
| TC-005 | Manager provides comments | Comments are stored in SharePoint | Not Run |
| TC-006 | Approval branch completes | Employee receives approval email | Not Run |
| TC-007 | Rejection branch completes | Employee receives rejection email | Not Run |
| TC-008 | Manager has not responded | Request remains Pending while approval is active | Not Run |

## Failure and Edge Case Testing

| Test ID | Test Scenario | Expected Observation | Status |
| --- | --- | --- | --- |
| TC-009 | Invalid manager email | Approval action may fail | Not Run |
| TC-010 | SharePoint connection unavailable | Connector error is recorded | Not Run |
| TC-011 | Outlook connection unavailable | Notification action fails | Not Run |
| TC-012 | Insufficient SharePoint permissions | Update action fails | Not Run |
| TC-013 | Approval timeout | Approval action reaches its configured timeout | Not Run |

## Test Execution Procedure

1. Configure the workflow in a test environment.
2. Create a leave request using fictional employee data.
3. Review the Power Automate run history.
4. Complete the approval or rejection action.
5. Verify the SharePoint record.
6. Confirm the employee notification.
7. Record the actual outcome.
8. Repeat for each applicable test scenario.

## Acceptance Criteria

The demo will be considered functionally validated when:

- Valid requests trigger the workflow successfully.
- Approval and rejection branches execute correctly.
- SharePoint records reflect the manager's decision.
- Employee notifications are delivered to authorized test accounts.
- Manager comments are recorded when provided.

## Supporting Files

- [Project documentation](../README.md)
- [Sample leave requests](../sample-data/leave-requests.csv)
- [Workflow configuration reference](../configuration/workflow-config.json)

## Test Results

No execution results have been recorded yet.

Actual results, screenshots, and workflow run details will be documented after implementation and testing.

## Notes

This document represents a planned testing approach for a technical portfolio demonstration. It does not claim successful execution or production validation.
