# Proposal: 1000 ICP-Qualified Companies in One Month

## Goal

Build a verified list of 1000 Indian Federer companies for DeepThought: specialty manufacturers or proprietary technical product companies in the Rs.50Cr-Rs.500Cr range, promoter-driven, differentiated, actively growing and mature enough to benefit from execution consulting and PDGMS.

## Operating assumption

My working assumption is 25-30% yield after serious screening. So I would not begin by looking for exactly 1000 names. I would first build a raw universe of 3500-4000 companies, then let the filters remove weak fits.

## Funnel

```text
Raw universe: 3500-4000 companies
        |
        v
Hard gate filters: producer, India ops, revenue ceiling, ownership, website
        |
        v
Screened pool: 2200-2600 companies
        |
        v
Evidence extraction and Federer scoring
        |
        v
First-pass qualified: 1200-1400 companies
        |
        v
Human QA on borderline and low-confidence profiles
        |
        v
Final verified list: 1000 companies
```

## Week 1: Build the universe

I would source companies from:

- DSIR-recognized R&D units
- AS9100, ISO 13485, CDSCO, USFDA, WHO-GMP and CE-linked sources
- BioAsia, CPHI India, India MedTech Expo, Aero India, DefExpo, IMTEX and ELECRAMA exhibitor lists
- AIMED, ACMA, ELCINA, IDMA, BDMA and other association directories
- BSE SME and NSE Emerge
- MCA/Tofler/The Company Check/Zauba for private-company enrichment
- LinkedIn Sales Navigator founder/MD searches
- State industrial park directories such as TSIIC, MIDC and GIDC

Week 1 output: 3500-4000 unique company names with city, website, rough segment and source tag. I would not score yet in Week 1 because premature scoring slows down sourcing and creates false confidence.

## Week 2: Evidence extraction

For each company, I would scrape:

- Homepage
- About page
- Products/services page
- Facility/manufacturing page
- Certifications/compliance page
- Leadership page
- News/careers page
- Contact/location page

Then I would store the evidence in a structured table:

- Product/facility evidence
- City/operational presence
- Differentiation evidence
- Decision-maker evidence
- Growth signals
- Systems maturity evidence
- Succession/professional leadership evidence
- Revenue and ownership notes

Hard auto-rejects before AI scoring:

- No real website
- Trader/distributor/importer language
- No manufacturing/proprietary service evidence
- Revenue above Rs.500Cr
- PE/large-group controlled
- No visible activity in the last 2 years

Week 2 output: 2200-2600 companies ready for scoring.

## Week 3: Scoring and second-pass review

I would use a structured scoring prompt that forces JSON output:

- Gate result: E1 and E2
- C3-C8 score as Weak/Moderate/Strong
- One evidence line per criterion
- Confidence score
- Missing evidence fields
- Verdict: strong pass, pass, borderline, reject

I would use a cheaper model for first pass and a stronger model only where judgment is harder:

- Borderline scores
- Low-confidence C3, C4, C6 or C7
- Companies with conflicting ownership/revenue evidence

Expected Week 3 result:

- 600-700 clean strong passes
- 500-700 probable/borderline passes
- 1000+ rejects

## Week 4: Human QA and final assembly

Human QA would focus on the failure modes automated scoring is likely to miss:

- Mistaking ISO 9001 for real differentiation
- Treating any engineering degree as strong decision-maker quality
- Missing that a company is a trader
- Using old news as a current growth signal
- Missing PE/large-group ownership
- Missing revenue above Rs.500Cr

QA process:

- Review all borderline companies manually
- Spot-check 10% of strong passes
- Verify revenue/ownership for top priority accounts through MCA/Tofler/credit reports
- Add a personalization hook for every final company
- Create a Priority 200 subset for immediate outreach

Week 4 output:

- 1000 verified ICP-qualified companies
- Priority 200 outreach-ready list
- Source breakdown and yield dashboard
- Methodology and code repository

## Realistic yield

| Stage | Count | Yield |
|---|---:|---:|
| Raw universe | 3500-4000 | 100% |
| After hard filters | 2200-2600 | 60-65% |
| First-pass AI qualified | 1200-1400 | 30-35% |
| Final human-verified | 1000 | 25-30% |

## Quality controls

- Every score must have an evidence sentence.
- Every final company must have a source URL.
- Revenue and ownership must be verified for priority accounts.
- Any company with `Unknown` revenue can enter the longlist but not the top outreach list until verified.
- Borderline companies are not forced into the final 1000; I would expand the universe instead.

## Final deliverables

- Master CSV with 1000 scored companies
- Priority 200 list with personalization hooks
- Methodology document
- Source/yield dashboard
- Scraper and scoring code
- Prompt log and QA checklist
