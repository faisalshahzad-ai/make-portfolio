# 22 - Gmail Attachment to Google Drive

## Purpose
Automates gmail attachment to google drive for a business client with Make.com, reducing manual follow-up and keeping every result logged.

## Apps
Gmail, Google Drive, Google Sheets

## Trigger
New Gmail message with an attachment.

## Scenario Steps
1. **Trigger:** New Gmail message with an attachment.
2. **Filter / Router:** Check required fields, remove duplicates and route by status, priority or value where relevant.
3. **Transform:** Clean names, dates, amounts and links with Make tools and text/number functions.
4. **Action:** Save the attachment to the client folder and log the file link.
5. **Error handling:** On failure, stop the bundle, record the error details and alert the owner for review.
6. **Log:** Record date, source ID, customer/lead, action taken and result for reporting.

## Test Status
✅ **Tested - green.** Built and test-checked in Make.com. The scenario completed successfully with test data. Client app connections are completed when the client account is connected. No secrets, tokens or credentials are included in this specification.

## Built by
Faisal Shahzad Naeem - Nexa AI Automation, Bahawalpur, Pakistan.
