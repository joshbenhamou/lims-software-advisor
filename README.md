# LIMS Advisor — Claude Skill

A Claude skill that helps lab professionals select the right Laboratory Information Management System (LIMS) — or decide whether to build one internally.

Built for: **Pharma R&D · Clinical/hospital · CRO/CDMO · Biotech startups**

---

## What it does

Runs a structured discovery interview, then produces a ranked shortlist of the top 3 vendors for your specific situation — with honest rationale, compliance flags, and a build-vs-buy verdict.

Covers these vendors:
- Benchling
- LabWare LIMS
- STARLIMS (Abbott)
- LabVantage SAPPHIRE
- Thermo Fisher SampleManager
- Dotmatics
- IDBS / Axiell
- Open-source options (SENAITE, Bika LIMS, LabCollector)

Compliance frameworks covered: 21 CFR Part 11, EU Annex 11, ISO 17025, HIPAA, GxP (GMP/GLP/GCP).

---

## How to install

### Option 1 — Claude.ai (with skills support)

If your Claude setup supports skills (e.g. via a system prompt or Claude Cowork), add the contents of `SKILL.md` to your skill library.

### Option 2 — Paste into system prompt

Copy the full contents of `SKILL.md` and paste it into the system prompt of your Claude environment (API, Claude for Teams, etc.).

### Option 3 — Use as a prompt prefix

Copy the `SKILL.md` content and paste it at the start of a new Claude conversation, then start asking your LIMS question.

---

## Example usage

**You:** "We're a 40-person biotech, pre-IND, looking for our first LIMS. We'll probably need to be 21 CFR Part 11 compliant within 18 months."

**Claude:** *(asks 2–3 clarifying questions about deployment, instruments, budget, team)*

**Claude:** *(produces ranked shortlist: e.g. Benchling #1, LabVantage #2, open-source ruled out due to upcoming compliance needs)*

---

## Sample output format

```
## LIMS recommendation for Biotech startup (pre-IND, 40 users)

### Build vs buy verdict
Building is not recommended here. You have an 18-month compliance clock
and no dedicated engineering team — a custom build would take longer
than that just to reach stability, let alone validate.

### Recommended shortlist

**1. Benchling**
Best fit for a pre-IND biotech that needs to move fast and will need
21 CFR Part 11 within 18 months. Cloud-native, validated environment
available, and the API will serve you well as your automation needs grow.

Key fit factors:
- Cloud-native with GxP-ready validated environment on AWS
- 21 CFR Part 11 compliant out of the box
- Strong API for future automation integration
- Good ELN + LIMS in one platform for R&D teams

Watch out for:
- Enterprise pricing adds up quickly — negotiate hard at renewal
- Some newer modules lag on API coverage

...
```

---

## Caveats

- Vendor pricing data is approximate — all major LIMS vendors operate opaque, quote-based pricing. Always verify current pricing directly.
- This skill reflects knowledge up to mid-2025. The LIMS market consolidates frequently — check for recent acquisitions before finalising a vendor decision.
- This is a decision-support tool, not a substitute for a formal RFP process for large enterprise deployments.

---

## Contributing

Spotted a vendor gap, a compliance error, or outdated information? PRs welcome. Please include a source for any factual changes to vendor capabilities.

Vendors not currently covered that would be useful to add:
- LabWare LabX
- MEDITECH (clinical)
- Apex LIMS
- CloudLIMS
- Freezerworks

---

## Licence

MIT — use freely, attribution appreciated.

---

*Built as a weekend project. Not affiliated with any LIMS vendor.*
