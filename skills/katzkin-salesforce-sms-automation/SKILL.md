---
name: katzkin-salesforce-sms-automation
description: "Salesforce 5-Month Promotion SMS batch — re-engages stale Leads/Opportunities via personalized promo SMS through the 360 SMS package. Use when asked about SixMonthPromotionSMSBatch, promo SMS automation, Scheduled SMS, SMS sender number mapping, Automation_Log__c, or why a lead/opportunity did or didn't receive a promo text."
metadata:
  version: "1.0.0"
  languages: "apex"
---

# Salesforce Personal Promo SMS Automation

## Overview
`SixMonthPromotionSMSBatch` re-engages stale Leads and Opportunities with a personalized promo SMS, queued via the 360 SMS package (`tdc_tsw__Scheduled_Sms__c`). Scheduled daily by `SixMonthPromotionSMSScheduler` (cron `0 0 9 * * ?`, job name **"Daily 5-Month Promotion SMS"**) which runs both a Lead batch and an Opportunity batch, batch size 200.

⚠️ Naming mismatch (verified in code): the job/scheduler name says "5-Month", the `Scheduler` default constructor uses `monthsOld = 5`, but the `Batch` class's own hardcoded default constant `MONTHS_OLD = 6`. Whichever constructor actually runs in production wins — check the scheduled job's params (`SixMonthPromotionSMSScheduler.getScheduledJobDetails()`) to know the real threshold in use, don't assume from the name.

## Eligibility Criteria
- Age threshold: `monthsOld` since creation (Lead: `CreatedDate`; Opportunity: `Round_Robin_Date__c`, fallback `CreatedDate` if null).
- `lastActivityDays` (default 14) — record must be inactive at least this many days.
- `Loss_Reason__c == 'DO NOT CONTACT'` → always skipped (both objects).
- Opportunity only: `OP_Stage__c` must NOT be `Paid - Ready for OP`, `Closed Won`, or `Pending Material`.
- Opportunity only: skipped if the same phone number + Year/Make/Model already exists on a Closed Won / Paid / Pending Material opportunity (dup key = normalized phone + lowercased year/make/model).

## Required Fields to Queue an SMS
**Lead** (`validateLeadRequiredFields`): `Phone` or `MobilePhone`, `FirstName`, `Model_Proper__c`, `Owner.Phone`, `Coupon_Code__c`, `TodayPlus5__c` — missing any → skipped with reason logged.
**Opportunity**: same pattern using `Contact_Phone__c`, `Account.FirstName`, `Model_Proper__c`, `Owner.Phone`, `Coupon_Code__c`, `Today_Plus5__c` (note: Opp field is `Today_Plus5__c`, Lead field is `TodayPlus5__c` — different names).

## Sender Number Resolution (`getSenderNumber`)
1. Load active sender rows: `tdc_tsw__SMS_APP_Number__c` WHERE `RecordType.DeveloperName = 'UserConfig'` AND `tdc_tsw__Number__c != null` AND `tdc_tsw__STATUS__c = 'Active'`, ordered by `tdc_tsw__Default_Sender_Number__c DESC`.
2. Map keyed by `tdc_tsw__User_Id__c`. A row with `tdc_tsw__User_Id__c = 'All User'` is kept as a special shared fallback key.
3. At send time: look up by the record's `OwnerId`. If no direct mapping exists, fall back to the `'All User'` mapping. If neither exists, `getSenderNumber` returns null and the record is skipped — **it never substitutes another active rep's number.**

## Template Lookup
- Looks up `tdc_tsw__Message_Template__c` by exact `Name` (`Automation - Personal Promo - Leads` / `Automation - Personal Promo - Opps`), requiring `tdc_tsw__Status__c = 'Active'`.
- If lookup by name fails, falls back to hardcoded sandbox template IDs (`LEAD_SMS_TEMPLATE_ID_FALLBACK`, `OPP_SMS_TEMPLATE_ID_FALLBACK`). If neither resolves, the whole chunk errors out (all records in scope counted as errors, not processed).

## Duplicate-Send Prevention (governor-limit fix)
- Originally loaded ALL prior-sent history at `start()` — hit `Too many query rows: 50001` once SMS history exceeded ~50k rows.
- Fixed: `loadAlreadySentForChunk(scope)` now runs inside `execute()` per batch chunk, scoping the "already sent" lookup to just the record IDs in that chunk instead of the whole org history.

## Logging
- `AutomationLogger` writes `Automation_Log__c` rows for both successes and skips (fields: `Automation_Name__c`, `Related_Record_Id__c`, `Object_Type__c`, `Record_Name__c`, `Status__c`, `Reason__c`, `Processed_Date__c`, `Batch_Id__c`).
- Dry run mode (`dryRun = true`) forces logging on, logs every record, but does NOT insert `tdc_tsw__Scheduled_Sms__c` rows — use it to preview what a run would do.
- Scheduled SMS send time is always `now + 2 minutes` (`scheduledSmsTime`).

## Key Objects
| Object | Role |
|---|---|
| `Lead` | Promo source — key fields: `CreatedDate`, `LastActivityDate`, `Loss_Reason__c`, `Phone`, `MobilePhone`, `Model_Proper__c`, `Coupon_Code__c`, `TodayPlus5__c`, `Owner.Phone`, `Year__c`/`Make__c`/`Model__c` |
| `Opportunity` | Promo source — key fields: `Round_Robin_Date__c`, `CreatedDate`, `LastActivityDate`, `Loss_Reason__c`, `OP_Stage__c`, `Contact_Phone__c`, `Account.FirstName`, `Model_Proper__c`, `Coupon_Code__c`, `Today_Plus5__c`, `Owner.Phone`, `Year__c`/`Make__c`/`Model__c` |
| `tdc_tsw__SMS_APP_Number__c` | Sender number mapping — `tdc_tsw__User_Id__c`, `tdc_tsw__Number__c`, `tdc_tsw__STATUS__c`, `tdc_tsw__Default_Sender_Number__c` |
| `tdc_tsw__Message_Template__c` | SMS template lookup by `Name`, gated by `tdc_tsw__Status__c = 'Active'` |
| `tdc_tsw__Scheduled_Sms__c` | Queued SMS row for 360 SMS package to send |
| `tdc_tsw__Message__c` | Sent SMS history — used for the "already sent" duplicate check |
| `Automation_Log__c` | Audit trail written by `AutomationLogger` |

## Common Support Questions
- **"Why didn't this lead/opp get a promo text?"** → Check in order: age threshold met? `Loss_Reason__c = DO NOT CONTACT`? Opp stage excluded? Required fields present (esp. `Model_Proper__c`, `TodayPlus5__c`/`Today_Plus5__c`, `Coupon_Code__c`)? Owner has an active sender mapping or is `All User` covered? Already sent this template before? Check `Automation_Log__c` filtered by `Automation_Name__c LIKE '5-Month Promotion SMS%'` for the exact skip reason.
- **"It sent from the wrong number"** → should not happen by design (no cross-rep fallback); check if the record's owner recently changed and the new owner lacks a sender mapping, forcing the `'All User'` shared number instead of the rep's own.
- **"Batch failed with too many query rows"** → this was the pre-fix full-history scan; if seen again, confirm `loadAlreadySentForChunk` is actually being called per-chunk and not reverted to a start()-time query.

## Related Skills
- `katzkin-integrations-map` — Salesforce ↔ MainShell architecture, Salesforce Order Bridge, pre-OP email automation
- `katzkin-data-model` — general Katzkin schema conventions
