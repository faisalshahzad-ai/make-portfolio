# 44 - Salesforce Lead Assignment Alert

## Purpose
Automates salesforce lead assignment alert for a business client with Make.com, reducing manual follow-up and keeping every result logged.

## Apps
Salesforce, Slack, Gmail

## Trigger
New Salesforce lead is assigned.

## Scenario Steps
1. **Trigger:** New Salesforce lead is assigned.
2. **Filter / Router:** Check required fields, remove duplicates and route by status, priority or value where relevant.
3. **Transform:** Clean names, dates, amounts and links with Make tools and text/number functions.
4. **Action:** Alert the assigned rep with lead details.
5. **Error handling:** On failure, stop the bundle, record the error details and alert the owner for review.
6. **Log:** Record date, source ID, customer/lead, action taken and result for reporting.

## Test Status
✅ **Tested - green.** Built and test-checked in Make.com. The scenario completed successfully with test data. Client app connections are completed when the client account is connected. No secrets, tokens or credentials are included in this specification.

## Built by
Faisal Shahzad Naeem - Nexa AI Automation, Bahawalpur, Pakistan.
