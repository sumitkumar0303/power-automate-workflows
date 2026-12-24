
# Employee Leave Request Approval
![Employee Leave Request Approval - Workflow Illustration](../../assets/employee-leave-approval.png)
## Project Overview

A Microsoft Power Automate Cloud demo designed to automate employee leave requests, manager approvals, status updates, and email notifications.

The workflow demonstrates how an internal HR approval process can be simplified using Microsoft Power Platform and Microsoft 365 services.

**Project Type:** Technical Portfolio Demo  
**Implementation Status:** Documented workflow design  
**Platform:** Microsoft Power Automate Cloud

## Business Problem

Manual leave approval processes often involve multiple emails, delayed responses, inconsistent record keeping, and limited visibility into request status.

This workflow is designed to centralize leave requests and automate communication between employees and managers.

## Proposed Solution

- Employees submit leave requests through a SharePoint list.
- Power Automate triggers when a new request is created.
- An approval request is sent to the assigned manager.
- The manager approves or rejects the request.
- The SharePoint record is updated with the decision.
- The employee receives an email notification.

## Tools and Technologies

| Technology | Purpose |
| --- | --- |
| Microsoft Power Automate Cloud | Workflow orchestration |
| Microsoft SharePoint | Leave request storage |
| Microsoft Approvals | Manager approval process |
| Microsoft Outlook | Email notifications |
| Conditional Logic | Approval and rejection handling |

## Workflow Architecture

```mermaid
flowchart TD
    A[Employee submits leave request] --> B[SharePoint item created]
    B --> C[Power Automate trigger]
    C --> D[Start and wait for an approval]
    D --> E{Approval outcome}
    E -->|Approve| F[Update status to Approved]
    E -->|Reject| G[Update status to Rejected]
    F --> H[Send approval email]
    G --> I[Send rejection email]
    H --> J[Workflow completed]
    I --> J
```

## SharePoint List Configuration

Create a SharePoint list named `Employee Leave Requests`.

| Column Name | Data Type | Purpose |
| --- | --- | --- |
| Title | Single line of text | Request title |
| EmployeeName | Single line of text | Employee name |
| EmployeeEmail | Single line of text | Employee email address |
| ManagerEmail | Single line of text | Assigned approver |
| LeaveType | Choice | Annual, Sick, Personal |
| StartDate | Date and time | Leave start date |
| EndDate | Date and time | Leave end date |
| Reason | Multiple lines of text | Leave request reason |
| Status | Choice | Pending, Approved, Rejected |
| ManagerComments | Multiple lines of text | Approval response comments |

Set the default value of the Status column to `Pending`.

## Workflow Configuration

### 1. Trigger

Use the SharePoint trigger:

`When an item is created`

Configure the SharePoint site address and select the Employee Leave Requests list.

### 2. Approval Request

Add the Microsoft Approvals action:

`Start and wait for an approval`

Configure the following:

- Approval type: Approve/Reject - First to respond
- Title: Employee Leave Request
- Assigned to: ManagerEmail
- Details: Employee name, leave type, dates, and reason
- Item link: Link to the SharePoint item

### 3. Conditional Logic

Add a Condition action to evaluate the approval outcome.

- Left value: Outcome
- Operator: is equal to
- Right value: Approve

### 4. Approved Branch

If the approval outcome is Approve:

- Update the original SharePoint item using its ID.
- Set Status to Approved.
- Store the manager's response comments.
- Send an approval notification to EmployeeEmail.

### 5. Rejected Branch

If the approval outcome is Reject:

- Update the original SharePoint item using its ID.
- Set Status to Rejected.
- Store the manager's response comments.
- Send a rejection notification to EmployeeEmail.

Preserve existing required SharePoint field values when updating the item.

## Sample Test Data

The following values are fictional and intended for demonstration.

| Field | Sample Value |
| --- | --- |
| Employee Name | Alex Morgan |
| Employee Email | employee@example.com |
| Manager Email | manager@example.com |
| Leave Type | Annual |
| Start Date | 2027-01-11 |
| End Date | 2027-01-12 |
| Reason | Personal commitment |
| Initial Status | Pending |

Replace the example email addresses with authorized test accounts before running the workflow.

## Planned Test Cases

| Test Scenario | Expected Result |
| --- | --- |
| New leave request | Manager receives approval request |
| Manager approves request | Status changes to Approved |
| Manager rejects request | Status changes to Rejected |
| Approval completed | Employee receives notification |
| Invalid manager email | Failure is identified in flow run history |
| Manager has not responded | Request remains Pending |

These are planned test cases, not verified execution results.

## Setup Instructions

1. Access a Microsoft 365 environment with the required services and permissions.
2. Create the SharePoint list and configure the required columns.
3. Open Microsoft Power Automate.
4. Create an automated cloud flow.
5. Configure the SharePoint trigger.
6. Add the approval action and conditional branches.
7. Configure SharePoint updates and Outlook notifications.
8. Establish the required connector connections.
9. Save the workflow and submit a sample leave request.
10. Test both approval and rejection scenarios.

## Expected Business Benefits

- Reduced manual approval follow-ups
- Centralized leave request tracking
- Consistent approval and rejection notifications
- Improved visibility into request status
- Reduced repetitive administrative work

## Future Enhancements

- Leave date validation
- Approval timeout and escalation
- Multiple approval levels
- Microsoft Teams notifications
- Automated leave balance validation
- Structured error handling and logging
- HR reporting dashboard

## Security and Privacy

- Use fictional or non-confidential employee information.
- Restrict SharePoint access to authorized users.
- Use authenticated Microsoft 365 connections.
- Do not publish credentials, access tokens, or confidential employee records.

## Project Status

The workflow architecture, configuration guide, and test scenarios are documented.

Implementation screenshots, verified test results, and workflow export files will be added when the demo is implemented and tested.

## Disclaimer

This project is a technical portfolio demonstration designed around a realistic business use case. It is not a live client implementation.
