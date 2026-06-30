---
name: katzkin-cvr
description: CVR (Conversion Rate) definition and calculation for Katzkin. MUST be loaded whenever CVR is mentioned. CVR = number of Salesforce leads (dbwebleadid__c <> '') submitted via katzkin.com divided by total GA4 active users for the same period. Use when analyzing, reporting, or querying CVR metrics.
---

# Katzkin CVR — Conversion Rate

## Definition

**CVR** = (SF Leads from katzkin.com) ÷ (GA4 Active Users) × 100%

- **Numerator**: Salesforce leads where `dbwebleadid__c <> ''` (filled via katzkin.com web form)
- **Denominator**: Total **active users** reported by GA4 for the same time period
- CVR measures the retail consumer funnel only; it does not count wholesale dealer orders from OLOE/MainShell.

## Timezone — CRITICAL

- **GA4 property timezone**: UTC-5 (America/New_York)
- **All date ranges must use UTC-5** in both GA4 and Salesforce queries
- SF stores timestamps in UTC — subtract 5 hours when filtering by date, or use `convertTimezone()` in SOQL

## Counting Leads on Salesforce

**Mandatory filters** — every CVR lead query MUST include ALL of these:
1. `dbwebleadid__c != ''` — web-originated leads only
2. Date range using effective date (see priority below) in **UTC-5**
3. Must include **deleted leads** — use `ALL ROWS` in SOQL (or query `deleted = true`)

**Date field priority**:
1. `OriginCreatedDate__c` — preferred (true submission date)
2. `CreatedDate` — fallback when `OriginCreatedDate__c` is NULL

### SOQL pattern

```soql
SELECT Id, dbwebleadid__c, OriginCreatedDate__c, CreatedDate, IsDeleted
FROM   Lead
WHERE  dbwebleadid__c != ''
  AND  (
    (OriginCreatedDate__c >= :startDateUTC5 AND OriginCreatedDate__c <= :endDateUTC5)
    OR
    (OriginCreatedDate__c = NULL AND CreatedDate >= :startDateUTC5 AND CreatedDate <= :endDateUTC5)
  )
ALL ROWS
```

> **UTC-5 conversion**: if user says "March 2026", query `2026-03-01T05:00:00Z` → `2026-04-01T04:59:59Z` in UTC.
> `ALL ROWS` includes soft-deleted (IsDeleted=true) leads — required for accurate CVR.

## Counting Active Users on GA4

- Metric: `activeUsers`
- Property: katzkin.com (ID 312077057)
- Timezone: UTC-5 (America/New_York) — already applied by GA4 property setting
- Granularity: match the same date range used for SF leads

## CVR Formula Example

```
Period: March 2026 (UTC-5)
GA4 Active Users         = 45,000
SF Leads (dbwebleadid__c != '', incl. deleted) = 900

CVR = 900 / 45,000 × 100% = 2.0%
```

## Notes

- Apply the `OriginCreatedDate__c → CreatedDate` fallback at **row level**, not aggregate.
- CVR can be segmented by traffic source, device, or geography (GA4 dimensions + SF fields).
- Never omit `dbwebleadid__c != ''` — it is what distinguishes web leads from other sources.
- Never omit `ALL ROWS` — deleted leads still count toward CVR denominator.
- Retail lead reporting is usually the first sign that the consumer side of the business is working; wholesale performance needs separate order-volume analysis.
