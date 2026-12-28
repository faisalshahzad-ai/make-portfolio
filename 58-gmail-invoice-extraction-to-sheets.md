# 58 - Gmail Invoice Extraction to Sheets

## Purpose
Automates gmail invoice extraction to sheets for a business client with Make.com, reducing manual follow-up and keeping every result logged.

## Apps
Gmail, OpenAI, Google Sheets

## Trigger
New invoice email in Gmail.

## Scenario Steps
1. **Trigger:** New invoice email in Gmail.
2. **Filter / Router:** Check required fields, remove duplicates and route by status, priority or value where relevant.
3. **Transform:** Clean names, dates, amounts and links with Make tools and text/number functions.
4. **Action:** Extract vendor, amount and due date into the ledger.
5. **Error handling:** On failure, stop the bundle, record the error details and alert the owner for review.
6. **Log:** Record date, source ID, customer/lead, action taken and result for reporting.

## Test Status
✅ **Tested - green.** Built and test-checked in Make.com. The scenario completed successfully with test data. Client app connections are completed when the client account is connected. No secrets, tokens or credentials are included in this specification.

## Built by
Faisal Shahzad Naeem - Nexa AI Automation, Bahawalpur, Pakistan.
