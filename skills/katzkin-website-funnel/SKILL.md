---
name: katzkin-website-funnel
description: "katzkin.com retail consumer website and /choose-your-design purchase funnel. Use when asking about katzkin.com, retail website, consumer funnel, choose your design, lead capture, WordPress site, landing page, klarna, affirmV2, A/B testing, trang web, website bán lẻ, funnel mua hàng, consumer lead, design page, configurator."
metadata:
  version: "1.0.0"
  languages: "php, javascript, html"
---

# katzkin.com — Retail Website & Design Funnel

## Overview
katzkin.com is the consumer-facing (B2C) website. It serves two purposes: (1) marketing landing pages (WordPress) and (2) the `/choose-your-design` funnel where consumers configure a leather interior and submit a lead to Salesforce. It feeds the retail channel only; wholesale dealer orders still go through OLOE/MainShell. Located at `/source/KatzkinSiteB/katzkin.com`.

## Architecture

### WordPress Layer (Landing)
- Standard WordPress installation
- Marketing content, brand pages, gallery
- SEO-optimized landing pages

### PHP Funnel (`/choose-your-design`)
- Plain PHP application (NOT WordPress)
- Multi-step configurator for consumers
- Captures lead info → creates Salesforce lead
- Has A/B testing capability
- Integrates with Klarna (financing) and AffirmV2 (buy-now-pay-later)

## Consumer Flow
```
1. Consumer finds katzkin.com (SEO/ads/referral)
2. Browses marketing pages (WordPress)
3. Clicks "Design Yours" → enters /choose-your-design funnel
4. Step 1: Select vehicle (Year/Make/Model)
5. Step 2: Choose design/colors (Visualizer integration)
6. Step 3: Configure options (leather type, stitching, etc.)
7. Step 4: See pricing + financing options (Klarna/Affirm)
8. Step 5: Submit lead form (name, email, phone, zip)
9. Lead created in Salesforce (dbwebleadid__c field populated)
10. Nearby dealer is notified → contacts consumer
```

The important business rule is that this funnel creates a retail lead, not a production order. MainShell only sees the customer later through the retail workflow after the lead is qualified or converted.

## Key Components
- **Visualizer sites** (`/source/KatzkinSiteA/`): Multiple brand-specific VIS sites
  - katzkinvis.com, katzkinvisapp.com, igvis.com, atdvis.com
  - longotoyotaleather.com, moparemealeather.com, etc.
  - These generate VIS codes used in the funnel and by dealers on OLOE
- **A/B testing**: Built into funnel for conversion optimization
- **Payment/Financing**: Klarna, AffirmV2 integration for consumer financing quotes
- **GA4 tracking**: Active user metrics used for CVR calculation

## CVR (Conversion Rate) Connection
- CVR = Salesforce leads (dbwebleadid__c ≠ '') / GA4 active users for same period
- The funnel is THE conversion point that CVR measures
- See `katzkin-cvr` skill for detailed CVR calculation

## Key Files/Directories
```
/source/KatzkinSiteB/katzkin.com/
├── wp-content/          # WordPress themes/plugins
├── choose-your-design/  # PHP funnel
│   ├── affirmV2/       # Affirm financing integration
│   ├── klarna/         # Klarna financing
│   ├── ab-testing/     # A/B test framework
│   └── ...
```

## Salesforce Lead Flow
- Lead submitted → SF REST API call → Lead created with:
  - `dbwebleadid__c` = unique ID (proves it came from web)
  - Vehicle info (YMM)
  - Consumer contact (email, phone, zip)
  - Design preferences
- SalesforceSynchronizeService syncs lead back to SQL Server for reporting
- The web lead data is the source for CVR and retail conversion reporting, but it is not the same as a wholesale customer record.
- After that lead becomes an order, Salesforce can send the automated pre-OP email when the order reaches **Paid - Ready for OP**. The funnel does not send that message itself; it only creates the retail lead that later enters the Salesforce order flow.

## TODO — Needs Research
- [ ] Exact PHP funnel file structure and entry points
- [ ] A/B testing framework details
- [ ] Klarna/Affirm integration specifics
- [ ] How VIS code gets passed from visualizer to funnel
- [ ] WordPress theme customizations
- [ ] Current conversion funnel steps (may have changed since initial implementation)

## Related Skills
- `katzkin-cvr` — conversion rate calculation
- `katzkin-integrations-map` — how site connects to SF and other systems
- `katzkin-customers` — retail vs wholesale customer model
- `katzkin-order-entry` — what happens after a lead becomes an order
- `katzkin-oloe` — the B2B counterpart to this B2C flow
