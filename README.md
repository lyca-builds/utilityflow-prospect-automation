# UtilityFlow – Automated Prospect Validation and Duplicate Detection

## Overview

A personal automation project developed using Make.com and Google Sheets within a simulated business environment.

## Problem Statement

Manual prospect collection across multiple research channels may result in duplicate records and incomplete contact information. Transferring these records to the sales team without validation may lead to redundant outreach, inefficient use of resources, and a negative customer experience. Prospects with missing contact information may also be unsuitable for immediate outreach.

## Project Objective

Develop an automated prospect validation and duplicate detection workflow using Make.com and Google Sheets. The solution aims to identify duplicate source records, verify the presence of at least one contact method, and transfer eligible prospects to the sales team while routing records with identified issues for human review.

## Business Requirements

| ID | Requirement | Business Rule |
| --- | --- | --- |
| BR-01 | Prevent duplicate prospects | Duplicate records are flagged for review and not transferred to Qualified Prospects |
| BR-02 | Allow distinct business opportunities | Allow multiple records from the same company when they represent distinct opportunities with different source links and researcher's approval |
| BR-03 | Process approved records only | Process prospects marked as Ready for Processing |
| BR-04 | Validate contact information | Require at least one contact method: email or phone number |
| BR-05 | Preserve original research data | Limit automated updates to the status and review reason in the Incoming Prospects |

## Project Scope

### In Scope

- Processing researcher-approved prospect records.
- Checking the presence of at least one contact method.
- Detecting duplicate source links.
- Transferring eligible records to Qualified Prospects.
- Automatically updating prospect statuses and review reasons.
- Reprocessing reviewed records marked as Ready for Processing.

### Out of Scope

- Automated lead discovery and collection.
- Automated customer outreach.
- Automatic salesperson assignment.
- Verification of email deliverability or phone number validity.

## Tools Used

- Make.com
- Google Sheets

## Technical Implementation

The workflow uses eight modules in Make.com, including six Google Sheets modules and two routers, to validate, process, and update prospect records.

### Workflow Overview

![Make automation workflow showing all eight modules](screenshots/make-workflow.png)

### Module Descriptions

| Module | Operation | Purpose |
| --- | --- | --- |
| 1 | Search Rows | Retrieves incoming prospects marked as Ready for Processing. |
| 2 | Router | Routes records based on the presence of at least one contact method. |
| 3 | Search Rows | Searches Qualified Prospects for an exact source link match.|
| 4 | Update a Row | Flags records missing both contact methods as Needs Review. |
| 6 | Router | Evaluates duplicate search results and routes records accordingly. |
| 7 | Add a Row | Transfers mapped prospect information, generates a timestamp, and sets the sales status to New. |
| 8 | Update a Row | Flags duplicate records as Needs Review with the reason Duplicate Source Link. |
| 9 | Update a Row | Marks successfully transferred records as Processed and clears previous review reasons. |

## Sample Data

The following files provide a sanitized dataset and destination table structure for reproducing the demonstration.

- [Incoming Prospects — Sample Dataset](sample-data/incoming-prospects.csv)
- [Qualified Prospects — Empty Template](sample-data/qualified-prospects-template.csv)

All records are simulated. Phone numbers have been replaced with fictional test placeholders. These placeholders are intended for contact presence validation only.

## Setup and Reproduction

### Requirements

- A Make.com account
- A Google Sheets account

### Setup Instructions

1. Create a new Google spreadsheet for testing.
2. Import the two CSV files into separate tabs named Incoming Prospects and Qualified Prospects.
3. Download the [sanitized Make blueprint](blueprint/utilityflow-prospect-automation.blueprint.json).
4. Import the blueprint into a new Make scenario.
5. Configure your own Google Sheets connection and select the appropriate spreadsheet and sheet in all six Google Sheets modules.
6. Verify the field mappings and filters before running the scenario.

The blueprint has been sanitized to remove account-specific identifiers. Its import was successfully tested, but execution after reconnection has not been independently verified.

CSV files provide the data and table structure only. Conditional formatting and dropdown menus must be configured separately if desired.

### Reproducing the Test Scenarios

1. Set the search limit in Module 1 to one record.
2. Run the scenario to process prospect 1001 first.
3. Restore the search limit to three and process the remaining Ready for Processing records through subsequent runs.
4. Manually review prospect 1005 and change its status to Ready for Processing.
5. Run the scenario again and compare the results with the documented test outcomes.

Keep scheduling disabled during testing and use simulated data only.

## Testing and Validation

The automation was tested using seven simulated prospect records representing different business scenarios. Expected outcomes were compared with the actual processing results.

| Prospect ID | Test Scenario | Expected Status | Actual Status | Transferred | Result |
| --- | --- | --- | --- | --- | --- |
| 1001 | Email only | Processed | Processed | Yes | Pass |
| 1002 | Phone only | Processed | Processed | Yes | Pass |
| 1003 | Missing both contact methods | Needs Review | Needs Review | No | Pass |
| 1004 | Duplicate source link | Needs Review | Needs Review | No | Pass |
| 1005 | Distinct opportunity, manually approved | Processed | Processed | Yes | Pass |
| 1006 | Draft record | Draft | Draft | No | Pass |
| 1007 | Both contact methods available | Processed | Processed | Yes | Pass | 

### Test Summary

- Total test cases: 7
- Passed: 7
- Failed: 0

All seven simulated records produced their expected outcomes. Results demonstrate the tested functionality within a controlled learning environment.

### Incoming Prospects — Processing Results

The final results show four processed records, two records requiring review, and one draft record excluded from processing.

![Incoming Prospects processing results](screenshots/incoming-prospects-results.png)

### Qualified Prospects — Final Output

Four eligible prospects were successfully transferred to the Qualified Prospects sheet and assigned the initial sales status of New.

![Qualified Prospects final output](screenshots/qualified-prospects-results.png)

*Phone numbers have been masked for public documentation.*

## Known Limitations

- Contact validation checks only for the presence of an email address or phone number.
- Duplicate detection relies on exact source link matching.
- Partial execution failures may result in inconsistent records between the two spreadsheets.
- Researchers must manually monitor prospect status changes.
- The workflow has not been tested under production-scale workloads or concurrent spreadsheet updates.

## Future Improvements

- Implement error handling and recovery procedures.
- Compare Prospect IDs to distinguish duplicate submissions from previously transferred records.
- Introduce source link normalization.
- Implement email and phone number format validation.
- Send automated notifications to researchers when prospect statuses change.
