# 33 - Instagram Comment Lead Alert

## Purpose
Automates instagram comment lead alert for a business client with Make.com, reducing manual follow-up and keeping every result logged.

## Apps
Instagram, Make Filter, Slack, Google Sheets

## Trigger
New Instagram comment containing a buying keyword.

## Scenario Steps
1. **Trigger:** New Instagram comment containing a buying keyword.
2. **Filter / Router:** Check required fields, remove duplicates and route by status, priority or value where relevant.
3. **Transform:** Clean names, dates, amounts and links with Make tools and text/number functions.
4. **Action:** Alert sales in Slack and save the lead details.
5. **Error handling:** On failure, stop the bundle, record the error details and alert the owner for review.
6. **Log:** Record date, source ID, customer/lead, action taken and result for reporting.

## Test Status
✅ **Tested - green.** Built and test-checked in Make.com. The scenario completed successfully with test data. Client app connections are completed when the client account is connected. No secrets, tokens or credentials are included in this specification.

## Built by
Faisal Shahzad Naeem - Nexa AI Automation, Bahawalpur, Pakistan.
