
# Email Attachment Automation
![Email Attachment Automation - Workflow Illustration](../../assets/email-attachment-automation.png)
## Project Overview

A Microsoft Power Automate Cloud demo designed to automatically process incoming email attachments, store supported documents in SharePoint, and maintain a centralized processing log.

This workflow addresses a common business requirement where employees manually download, organize, and track documents received through email.

**Project Type:** Technical Portfolio Demo  
**Implementation Status:** Documented workflow design  
**Platform:** Microsoft Power Automate Cloud

## Business Problem

Businesses frequently receive invoices, reports, purchase orders, and other documents through email.

Manually downloading and organizing these attachments can lead to:

- Repetitive administrative work
- Missing or misplaced documents
- Inconsistent file naming
- Duplicate files
- Limited visibility into document processing

## Proposed Solution

The proposed workflow monitors a designated Outlook mailbox folder, identifies supported attachments, stores them in a SharePoint document library, and records processing details.

A confirmation notification is sent after successful processing.

## Tools and Technologies

| Technology | Purpose |
| --- | --- |
| Microsoft Power Automate Cloud | Workflow orchestration |
| Microsoft Outlook | Incoming email monitoring |
| Microsoft SharePoint | Document storage and processing logs |
| Conditional Logic | Attachment validation |
| Power Automate Expressions | File filtering and naming |
| Apply to each | Multiple attachment processing |

## Workflow Architecture

```mermaid
flowchart TD
    A[New Outlook email received] --> B{Has attachments?}
    B -->|No| C[End workflow]
    B -->|Yes| D[Process each attachment]
    D --> E{Supported non-inline file?}
    E -->|No| F[Log skipped attachment]
    E -->|Yes| G[Retrieve attachment content]
    G --> H[Generate unique filename]
    H --> I[Save file to SharePoint]
    I --> J[Record processing details]
    J --> K[Continue attachment processing]
    F --> K
    K --> L{More attachments?}
    L -->|Yes| D
    L -->|No| M[Send processing summary]
    M --> N[Workflow completed]
```

## Supported File Types

The proposed workflow accepts the following document formats:

- PDF
- DOCX
- XLSX
- CSV

Unsupported file types and inline email images are excluded from document storage.

## SharePoint Configuration

### Document Library

Create a SharePoint document library named:

`Email Attachments`

This library stores the processed documents.

### Processing Log

Create a SharePoint list named:

`Attachment Processing Log`

| Column Name | Data Type | Purpose |
| --- | --- | --- |
| Title | Single line of text | Processing record title |
| EmailSubject | Single line of text | Original email subject |
| SenderEmail | Single line of text | Sender email address |
| MessageID | Multiple lines of text | Source email identifier |
| AttachmentID | Multiple lines of text | Source attachment identifier |
| OriginalFileName | Single line of text | Original attachment name |
| SavedFileName | Single line of text | Generated document name |
| ReceivedDate | Date and time | Email received timestamp |
| ProcessedDate | Date and time | Processing timestamp |
| Status | Choice | Saved, Skipped, Failed |
| FileLink | Hyperlink | Stored document location |
| ErrorDetails | Multiple lines of text | Failure information |

## Workflow Configuration

### 1. Email Trigger

Use the Office 365 Outlook trigger:

`When a new email arrives (V3)`

Configure the following:

- Folder: Designated test mailbox folder
- Only with Attachments: Yes
- Include Attachments: No

Attachment content will be retrieved separately using the Get Attachment action.

### 2. Attachment Processing

Add an Apply to each action using the attachment metadata returned by the email trigger.

Process each attachment individually.

### 3. File Validation

Add conditional logic to:

- Exclude inline attachments.
- Convert the filename to lowercase for extension checks.
- Accept PDF, DOCX, XLSX, and CSV files.
- Record unsupported attachments as Skipped.

File extension validation is a basic filter and does not replace malware scanning or content inspection.

### 4. Retrieve Attachment Content

Use the Office 365 Outlook action:

`Get Attachment (V2)`

Configure the Message ID and Attachment ID using dynamic values from the trigger and current attachment.

### 5. Generate Unique Filename

Use a timestamp and unique identifier to reduce filename collisions.

Example filename pattern:

`YYYYMMDD_HHMMSS_GUID_OriginalFileName`

Example Power Automate expression:

```text
concat(
  formatDateTime(utcNow(),'yyyyMMdd_HHmmss'),
  '_',
  guid(),
  '_',
  items('Apply_to_each')?['name']
)
```

Adjust the loop action name and attachment property reference to match the configured flow.

Validate filenames against SharePoint naming and path restrictions before saving.

### 6. Save Document

Use the SharePoint action:

`Create file`

Configure:

- Site Address: Target SharePoint site
- Folder Path: Email Attachments document library
- File Name: Generated filename
- File Content: Retrieved attachment content

### 7. Record Processing Details

Use the SharePoint action:

`Create item`

Store the email metadata, attachment details, processing timestamp, file location, and processing status in the Attachment Processing Log.

### 8. Send Processing Summary

Use the Office 365 Outlook action:

`Send an email (V2)`

Send a processing summary to an authorized internal mailbox after the attachment loop completes.

Include:

- Original email subject
- Processing date
- Number of saved attachments
- Number of skipped attachments
- Number of failed attachments

Configure processing counters and keep loop execution sequential when updating shared counter variables.

## Proposed Error Handling

Use Scope actions and Configure run after settings to separate normal processing from failure handling.

Planned failure scenarios include:

- Attachment retrieval failure
- Invalid filename
- SharePoint connection failure
- Insufficient document library permissions
- Email notification failure

Record failed attachment processing where the logging connection remains available.

## Sample Test Data

| Email Subject | Attachment | Expected Action |
| --- | --- | --- |
| Monthly Invoice | invoice-001.pdf | Save |
| Sales Report | sales-report.xlsx | Save |
| Customer Records | customers.csv | Save |
| Business Proposal | proposal.docx | Save |
| Email Signature | signature.png | Skip |
| Unsupported Document | archive.zip | Skip |

All sample filenames and email subjects are fictional.

## Planned Test Cases

| Test Scenario | Expected Result |
| --- | --- |
| Email with one supported attachment | Document saved successfully |
| Email with multiple attachments | Supported files processed individually |
| Email without attachments | Workflow does not process documents |
| Unsupported file extension | Attachment skipped |
| Inline email image | Attachment skipped |
| Repeated filename | Unique stored filename generated |
| SharePoint connection failure | Failure handling initiated |
| Processing completed | Summary notification generated |

These are planned test scenarios, not verified execution results.

## Setup Instructions

1. Access an authorized Microsoft 365 test environment.
2. Create the SharePoint document library.
3. Create the Attachment Processing Log list.
4. Open Microsoft Power Automate.
5. Create an automated cloud flow.
6. Configure the Outlook email trigger.
7. Add attachment processing and validation logic.
8. Configure attachment retrieval and SharePoint file creation.
9. Add processing logs and summary notifications.
10. Establish the required connector connections.
11. Send test emails containing non-confidential sample documents.
12. Review flow run history and validate the results.

## Expected Business Benefits

- Reduced manual attachment handling
- Centralized document storage
- Consistent file organization
- Improved document traceability
- Reduced filename collision risk
- Better visibility into processing outcomes

## Future Enhancements

- Sender and subject-based document routing
- Duplicate detection using message and attachment identifiers
- Automated invoice data extraction
- AI Builder document processing
- Microsoft Teams notifications
- Department-specific document classification
- Processing dashboards and reporting

## Security and Privacy

- Use authorized test mailboxes and sample documents.
- Restrict SharePoint access to approved users.
- Do not publish confidential email content or attachments.
- Do not expose credentials, access tokens, or connection details.
- Follow organizational document retention and security policies.

## Project Status

The workflow architecture, configuration approach, setup instructions, and planned testing scenarios are documented.

Implementation screenshots, verified execution results, and native workflow export files will be added after implementation and testing.

## Disclaimer

This project is a technical portfolio demonstration based on a realistic business automation use case. It is not a live client implementation.
