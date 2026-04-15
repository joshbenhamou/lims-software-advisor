# Example conversation — LIMS Advisor skill

This shows how the skill runs in practice. The skill asks questions in natural groups,
not as a giant numbered list.

---

**User:** We need to choose a LIMS. We're a CRO doing analytical chemistry work for pharma clients — GMP environment, about 80 users across two sites (UK and US).

**Claude:**
Thanks — useful context. A few questions to narrow this down:

Are you ISO 17025 accredited, or do your pharma clients require you to work to 21 CFR Part 11 / EU Annex 11 standards? And do you currently have a LIMS you're replacing, or is this a greenfield deployment?

---

**User:** We're ISO 17025 accredited. We also need 21 CFR Part 11 because most of our clients are FDA-regulated. We're replacing an old Access database that one of our scientists built years ago.

**Claude:**
Understood — that Access database situation is more common than people admit.

Two more things that matter a lot for CROs in your position: first, what's your instrument landscape like? Are you heavily instrument-automated (robotics, liquid handlers, direct instrument data capture) or more manual/analyst-driven? Second, do you have an IT team in-house, or is IT managed externally/leanly?

---

**User:** We have HPLC, GC, and some Karl Fischer instruments. No robotics. IT is pretty lean — one person who manages everything. Budget is probably £100–150k per year all-in.

**Claude:**
That's helpful. One last area — your two-site setup (UK + US): do you need data to stay in each country for any reason, or is a single cloud instance fine? And are your pharma clients ever asking to audit your data systems directly?

---

**User:** Single cloud instance is fine. Yes, clients do occasionally audit us — it's come up twice in the last year.

**Claude:**

## LIMS recommendation for Analytical CRO (GMP, 80 users, UK + US)

### Build vs buy verdict

Building internally is not appropriate here. You have a lean IT team, client audit exposure, 21 CFR Part 11 and ISO 17025 obligations, and a £100–150k/yr budget. A custom build would take 2–3 years minimum, require ongoing developer resource you don't have, and put you in the position of validating a bespoke system every time a client auditor walks in. Buy.

---

### Recommended shortlist

**1. LabWare LIMS**
The strongest fit for an analytical CRO in a GMP/ISO 17025 environment with direct instrument integration needs. Its validation pedigree and instrument driver library are genuinely unmatched in your context. The fact that your pharma clients audit you is a significant factor — LabWare is a name auditors recognise and trust.

Key fit factors:
- Industry gold standard for 21 CFR Part 11 and ISO 17025 audit readiness
- Best instrument driver library for HPLC, GC, and titration (Karl Fischer) platforms
- Multi-site deployment well established
- Audit trail and electronic records functionality mature and battle-tested

Watch out for:
- Implementation cost often exceeds licence cost — budget for a 12–18 month implementation project with specialist consultants, which may push you above your £150k/yr envelope in year one
- UX is dated; expect pushback from analysts used to modern interfaces

---

**2. Thermo Fisher SampleManager LIMS**
Strong second choice if your instrument estate includes Thermo Fisher equipment (especially HPLC). ISO 17025 and 21 CFR Part 11 compliant, with good stability testing workflow support which CROs often need. Slightly more accessible than LabWare for smaller IT teams.

Key fit factors:
- ISO 17025 and EPA/regulatory compliance well supported
- Native integration with Thermo HPLC and analytical instruments if applicable
- Stability testing and analytical QC workflows well developed
- More accessible implementation than LabWare for lean IT teams

Watch out for:
- Less compelling if your instruments are not Thermo — instrument drivers outside the Thermo ecosystem are thinner than LabWare
- UI is showing its age in places

---

**3. LabVantage SAPPHIRE (cloud)**
The most credible "legacy vendor goes cloud" option in your budget range. If cloud-first is important and you want to avoid the complexity of on-premise management with a lean IT team, LabVantage Cloud on AWS is a reasonable choice with validated environment support.

Key fit factors:
- AWS cloud deployment with validated environment available
- 21 CFR Part 11 and ISO 17025 supported
- Multi-site single-instance well established
- More modern deployment model than LabWare or SampleManager for a lean IT team

Watch out for:
- Not as deep on instrument integration as LabWare for your specific platforms
- Roadmap investment following PE ownership — ask directly about product investment plans

---

### Vendors ruled out and why

- **Benchling** — Cloud-only and strong API, but instrument integration depth for analytical chemistry (HPLC, GC, Karl Fischer) is insufficient. Better suited to biotech R&D than analytical CRO.
- **STARLIMS** — Strong compliance credentials but the SAP ecosystem focus doesn't add value here, and pricing complexity for non-SAP organisations is a headache.
- **Open-source (SENAITE/Bika)** — ISO 17025 features exist but 21 CFR Part 11 support is limited and client audits would require extensive validation documentation your IT team can't support.

---

### Compliance checklist for your evaluation

For each shortlisted vendor, verify:
- [ ] Current 21 CFR Part 11 validation package (IQ/OQ/PQ documentation) — ask for a sample
- [ ] ISO 17025 customer references in analytical CRO contexts specifically
- [ ] Audit trail completeness — can it capture every record change with timestamp and user ID?
- [ ] Electronic signature support (21 CFR Part 11 §11.50)
- [ ] Validated cloud environment documentation (if going cloud) — ask for their CSA package
- [ ] Data residency confirmation for UK GDPR (if any EU client data is processed)

---

### Questions to ask every vendor (the ones they don't love)

1. "Can you give me a reference from an analytical CRO of similar size who went live in the last 3 years — not a pharma manufacturer?"
2. "What is the total cost of ownership including implementation, validation support, and annual maintenance for 80 users across 2 sites? In writing, please."
3. "How many of your customers have been through an FDA audit of the LIMS specifically — and what was the outcome?"
4. "What happens to our data if we decide to leave? What does the export look like and how long does it take?"
5. "Who actually does our implementation — your team, or a third-party systems integrator? Can we have their names?"
6. "What's your HPLC/GC instrument driver coverage — specifically [your vendors]? Who maintains those drivers when the instrument vendor releases a software update?"
7. "What did you charge your last 3 customers of similar size? Ballpark is fine."
