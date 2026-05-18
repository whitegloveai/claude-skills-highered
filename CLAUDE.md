# WhitegloveAI Claude Skills Library for Higher Education

> Save this file as `CLAUDE.md` in the project root. Claude Code loads it automatically every session.

---

## Project Mission

Build a free, open-source library of Claude Skills purpose-built for higher education institutional operations. Distributed as a Claude Code Plugin Marketplace under the WhitegloveAI brand. Hosted at `github.com/whitegloveai/claude-skills-highered`. Mirrored on EduHub at whitegloveai.com.

Third library in the WhitegloveAI Skills series:
- `claude-skills-gov` — local government (68 skills, live)
- `claude-skills-k12` — K-12 school districts (70 skills, live)
- `claude-skills-highered` — higher education (this library)

---

## Authoring Standards (Non-Negotiable)

### Every skill MUST:

1. **Use the standard SKILL.md format** — YAML frontmatter (`name`, `description`) + markdown body
2. **Be production-grade, not stub** — every skill ships with full instructions, examples, and edge case handling
3. **Cite federal authority as the primary framework**, with state and accreditor examples in `examples/` showing overlay
4. **Align with NIST AI Risk Management Framework** as the universal AI governance baseline
5. **Carry explicit "Advisory scaffolding — not legal advice. Review by general counsel and [domain leadership] required" language on any Title IX, IRB, financial aid appeal, conduct, accreditation, or athletics-compliance skill**
6. **End with the WhitegloveAI footer**
7. **Use plain language** — these are tools for faculty, registrars, financial aid counselors, conduct officers, advancement staff, and central administration — not engineers or attorneys
8. **Be jurisdiction-agnostic in core content** — federal-first, with state and accreditor examples called out in examples/
9. **Word count 800–1,200**

### Every skill SHOULD:

- Include a `references/` folder with templates, sample outputs, or domain knowledge when helpful
- Include an `examples/` folder with worked examples
- Have a description that triggers reliably — verb-led, specific, names the artifact and trigger

---

## Federal Regulatory Backbone (Cite These Throughout)

Skills in this library reference these federal frameworks as primary authority. State-specific and accreditor-specific citations live in `examples/` files.

### Student records and privacy
- **FERPA** — 20 U.S.C. § 1232g; 34 C.F.R. Part 99. Always full code prefix.
- **HIPAA** — 45 C.F.R. Parts 160 & 164 (relevant for medical school clinical operations, student health centers)
- **Solomon Amendment** — 10 U.S.C. § 983 (military recruiter access)

### Financial aid (Title IV)
- **Higher Education Act (HEA)** — 20 U.S.C. § 1001 et seq.
- **Title IV** — 20 U.S.C. § 1070 et seq.; 34 C.F.R. Parts 668, 673, 674, 675, 682, 685
- **HEOA** (Higher Education Opportunity Act) — Pub. L. 110-315, amended HEA
- **Return of Title IV Funds** — 34 C.F.R. § 668.22
- **Satisfactory Academic Progress (SAP)** — 34 C.F.R. § 668.34
- **Verification** — 34 C.F.R. § 668.51–61
- **Professional Judgment** — 34 C.F.R. § 668.32(b); HEA § 479A

### Discrimination and civil rights
- **Title IX** — 20 U.S.C. § 1681; 34 C.F.R. Part 106
- **Title VI** of the Civil Rights Act — 42 U.S.C. § 2000d; 34 C.F.R. Part 100
- **Title VII** of the Civil Rights Act — 42 U.S.C. § 2000e (employment)
- **Section 504** of the Rehabilitation Act — 29 U.S.C. § 794; 34 C.F.R. Part 104
- **ADA** Title II — 42 U.S.C. § 12131 et seq.; 28 C.F.R. Part 35 (public institutions)
- **ADA** Title III — 42 U.S.C. § 12181 et seq.; 28 C.F.R. Part 36 (private institutions)
- **Age Discrimination Act** — 42 U.S.C. § 6101 et seq.

### Campus safety
- **Clery Act** — 20 U.S.C. § 1092(f); 34 C.F.R. § 668.46
- **VAWA** (Violence Against Women Act) amendments to Clery — 20 U.S.C. § 1092(f)(8)
- **Drug-Free Schools and Communities Act** — 20 U.S.C. § 1011i

### Research compliance
- **Common Rule (Federal Policy for the Protection of Human Subjects)** — 45 C.F.R. § 46, Subpart A
- **HHS Subparts** — 45 C.F.R. § 46 Subparts B, C, D (pregnant women, prisoners, children)
- **Animal welfare** — 9 C.F.R. § 1–4 (USDA); PHS Policy on Humane Care and Use of Laboratory Animals
- **Research misconduct** — 42 C.F.R. Part 93 (PHS-funded research)
- **Financial conflict of interest** — 42 C.F.R. Part 50, Subpart F (PHS); 45 C.F.R. Part 94 (NSF)
- **Export control** — 15 C.F.R. Parts 730–774 (EAR); 22 C.F.R. Parts 120–130 (ITAR); 31 C.F.R. (OFAC)

### Athletics compliance
- **NCAA Manual** (Division I, II, or III as applicable) — cite by Bylaw section
- **Title IX athletics requirements** — 34 C.F.R. Part 106.41

### Procurement and grants management
- **Uniform Guidance** — 2 C.F.R. Part 200
- **Education Department General Administrative Regulations (EDGAR)** — 34 C.F.R. Parts 75–86

### Tax-exempt and advancement
- **IRS § 501(c)(3)** — 26 U.S.C. § 501(c)(3); 26 C.F.R. § 1.501(c)(3)-1
- **Charitable contribution substantiation** — 26 U.S.C. § 170(f)(8); IRS Publication 1771
- **UBIT** — 26 U.S.C. § 511–514

### Accreditation
- Cite the institution's regional or national accreditor by name in examples (SACSCOC, HLC, MSCHE, NWCCU, NECHE, WSCUC, ABHE, ACCSC, etc.)
- Federal recognition framework — 34 C.F.R. Part 602

### AI governance
- **NIST AI Risk Management Framework** — universal baseline
- State AI laws cited where relevant (TRAIGA, NY SHIELD-AI, CA AB 1584, CO SB 24-205, IL) — multi-state framing throughout

---

## Repository Structure

```
whitegloveai-claude-skills-highered/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   ├── board-of-regents/
│   ├── president-cabinet/
│   ├── admissions-enrollment/
│   ├── financial-aid/
│   ├── academic-affairs/
│   ├── student-affairs/
│   ├── research-compliance/
│   ├── finance-business/
│   ├── athletics-compliance/
│   ├── hr-faculty/
│   ├── communications-marketing/
│   ├── it-information-security/
│   ├── accreditation/
│   └── advancement/
├── README.md
├── LICENSE                           ← MIT
├── CONTRIBUTING.md
└── PROGRESS.md
```

---

## SKILL.md Template (Use Exactly This Structure)

```markdown
---
name: skill-name-here
description: Action-verb-led description specifying when to use the skill, what artifact it produces, and the trigger conditions. Mention specific higher ed context.
---

# Skill Name (Title Case)

> One-sentence purpose. Who uses this and what they get.

## When to Use

Bullet list of trigger scenarios. Be specific.

## Inputs Needed

What information must the user provide before this skill can run.

## Process

Numbered steps Claude follows.

## Output Format

Exact format of the deliverable.

## Compliance Notes

Federal authority citations (FERPA, Title IV, Title IX, Clery, IRB Common Rule, etc.). State law / accreditor overlay note. Retention and records implications. AI governance disclosure where applicable.

## Advisory Scaffolding (for legally sensitive skills only)

**Advisory scaffolding — not legal advice. Review by general counsel and [Title IX coordinator / IRB chair / financial aid director / conduct administrator / athletics compliance officer / accreditation liaison] required.**

## References

- See `references/[filename].md` for [what's in it]

## Examples

- See `examples/[filename].md` for a worked example

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™. Need this operationalized across your institution? [Talk to us.](https://whitegloveai.com/contact)*
```

---

## Plugin Manifest Template

```json
{
  "name": "DEPARTMENT-NAME",
  "description": "Claude skills for [DEPARTMENT] in higher education institutional operations. FERPA-aware, NIST AI RMF aligned.",
  "version": "1.0.0",
  "author": {
    "name": "WhitegloveAI",
    "email": "skills@whitegloveai.com",
    "url": "https://whitegloveai.com"
  },
  "homepage": "https://whitegloveai.com/eduhub",
  "repository": "https://github.com/whitegloveai/claude-skills-highered",
  "license": "MIT"
}
```

---

## Department & Skill Taxonomy

Build all of these at production quality.

### board-of-regents (6)
- agenda-builder
- minutes-drafter
- regent-briefing-memo
- policy-action-tracker
- resolution-drafter
- executive-session-handler

### president-cabinet (6)
- campus-message-drafter
- board-briefing-memo
- crisis-comms-template
- strategic-plan-narrative
- accreditation-update
- donor-letter-drafter

### admissions-enrollment (7)
- admission-decision-letter
- application-essay-evaluator-rubric **HIGH SCRUTINY — see sensitive domain handling**
- prospect-outreach-message
- waitlist-decision-letter
- transfer-evaluation-summary
- scholarship-decision-letter
- yield-event-invitation

### financial-aid (6) **HIGH AUDIT EXPOSURE — all skills cite Title IV authority precisely**
- sap-appeal-response — 34 C.F.R. § 668.34, with advisory scaffolding
- professional-judgment-justifier — HEA § 479A, with advisory scaffolding
- return-of-title-iv-narrative — 34 C.F.R. § 668.22, with advisory scaffolding
- award-letter-explainer
- verification-request-letter — 34 C.F.R. § 668.51–61
- financial-aid-appeal-decision — with advisory scaffolding

### academic-affairs (7)
- course-proposal-narrative
- program-review-report
- faculty-search-job-description
- tenure-promotion-narrative-helper — with advisory scaffolding (high stakes, often litigated)
- syllabus-policy-section
- academic-integrity-response — with advisory scaffolding (due process)
- curriculum-committee-minutes

### student-affairs (7)
- student-conduct-letter — with advisory scaffolding (due process)
- title-ix-investigation-summary — with advisory scaffolding (HIGH legal exposure)
- residence-life-incident-report
- student-org-recognition
- mental-health-resource-message
- accommodation-letter — Section 504 / ADA
- parent-communication-helper — FERPA-aware

### research-compliance (6) **HIGHEST RESEARCH-GRANT EXPOSURE**
- irb-protocol-summary — 45 C.F.R. § 46, with advisory scaffolding (does NOT make exempt/expedited/full-board determinations)
- conflict-of-interest-narrative — 42 C.F.R. Part 50 Subpart F, with advisory scaffolding
- research-misconduct-response — 42 C.F.R. Part 93, with advisory scaffolding
- grant-budget-justification
- sponsored-program-progress-report
- export-control-questionnaire — EAR/ITAR/OFAC, with advisory scaffolding

### finance-business (7)
- budget-narrative-writer
- fiscal-year-end-report
- audit-response-helper
- bond-disclosure-section
- vendor-rfp-builder
- financial-aid-package-impact-statement
- transparency-report-generator

### athletics-compliance (6) **NCAA VIOLATION EXPOSURE**
- ncaa-rules-education-bulletin — by NCAA Bylaw, with advisory scaffolding
- eligibility-determination-summary — with advisory scaffolding (does NOT make eligibility determinations)
- recruiting-coordinator-message — NCAA recruiting bylaw aware
- student-athlete-handbook-section
- athletics-incident-report
- transfer-portal-communication

### hr-faculty (6)
- staff-job-description
- faculty-contract-letter
- evaluation-narrative-helper
- leave-request-response — FMLA aware
- ada-accommodation-drafter — EEOC interactive process (no medical determinations), with advisory scaffolding
- search-committee-summary

### communications-marketing (6)
- press-release-drafter
- alumni-newsletter-builder
- social-media-institutional-style
- crisis-comms-template
- recognition-announcement
- op-ed-drafter

### it-information-security (6)
- ai-acceptable-use-policy — NIST AI RMF anchored, FERPA-aware, multi-state AI law referenced
- ferpa-data-handling-policy
- vendor-risk-questionnaire
- incident-response-classifier
- system-of-record-mapper
- ai-governance-checklist

### accreditation (5) **INSTITUTIONAL CONSEQUENCES**
- sacscoc-substantive-change-narrative (genericizable to other regional accreditors via examples)
- program-review-summary
- qep-narrative-helper (QEP = Quality Enhancement Plan, SACSCOC-specific framing with cross-references to HLC/MSCHE/NWCCU/NECHE/WSCUC equivalents)
- compliance-certification-section
- off-campus-site-justifier

### advancement (6)
- donor-thank-you-letter
- gift-acknowledgment-tax-letter — IRS § 170(f)(8) compliant
- capital-campaign-narrative
- grant-proposal-drafter
- alumni-engagement-message
- planned-giving-prospect-letter

**Total: 87 skills across 14 plugins.** (The per-plugin taxonomy above sums to 87 — the library shipped at 87.)

---

## Voice & Tone Standards

Skills are read by Claude, but their outputs are read by humans. The output style of every skill should be:

- **Plain language**, no academic jargon or AI buzzwords
- **Direct and concise** — higher ed administrators are stretched thin
- **Empathetic** — much of this work involves students and families in difficult circumstances (financial aid appeals, conduct cases, Title IX, academic integrity, accommodation requests)
- **Institutionally appropriate** — neutral, professional, FERPA-safe, public-records-aware (especially for public institutions)

Avoid in all generated content:
- "It is not just X, but Y" constructions
- "In today's fast-paced world..." openers
- Em-dash overuse
- Excessive bolding
- Sycophantic phrases
- "I hope this helps" closers

---

## Sensitive Domain Handling

Several skills touch legally sensitive areas. Apply these rules without exception.

### Research Compliance skills (highest exposure)
- IRB skills NEVER make exempt/expedited/full-board determinations — that's the IRB's role
- Research misconduct skills NEVER reach findings — that's the institutional research integrity officer's role
- Export control skills NEVER make export licensing decisions — that's the institutional export control officer's role
- All carry "Advisory scaffolding — not legal advice. Review by general counsel and [IRB chair / RIO / export control officer] required."

### Title IX skills
- Skills NEVER reach conclusions on responsibility
- Skills NEVER predict outcomes
- Skills structure information for the decision-maker — they don't substitute for the decision-maker
- Advisory scaffolding disclaimer on every Title IX skill

### Financial Aid skills
- Title IV skills NEVER make eligibility determinations — that's the financial aid director's role under federal regulation
- SAP, professional judgment, R2T4, verification, and appeal skills all carry advisory scaffolding
- Federal citation precision is non-negotiable — Title IV audit findings can cost institutions millions

### Conduct and Academic Integrity skills
- Due process language baked into every conduct letter and academic integrity response
- Skills NEVER recommend specific sanctions
- Advisory scaffolding present

### Tenure and Promotion skills
- Skills structure information for tenure/promotion review committees — they don't make recommendations
- Tenure decisions are among the most-litigated higher ed actions; advisory scaffolding is mandatory

### Athletics Compliance skills
- Skills NEVER make NCAA eligibility determinations
- Skills NEVER predict NCAA enforcement outcomes
- Bylaw citations precise; advisory scaffolding on every eligibility-adjacent skill

### Application Essay Evaluator (admissions-enrollment)
- Skill structures rubric-based evaluation — does NOT score essays
- Skill carries explicit guidance against using AI to make admissions decisions
- References Department of Education guidance on AI in admissions and applicable state laws

### Privacy
- FERPA citations: always full code (20 U.S.C. § 1232g and 34 C.F.R. Part 99)
- HIPAA citations: always full code (45 C.F.R. Parts 160 and 164)
- Skills NEVER generate output that combines personally identifiable information with directory information in a way that creates a FERPA disclosure

---

## License

MIT. Free for any college, university, vendor, or contributor to use, modify, and redistribute.

---

## Workflow Conventions

- Commit after every phase completes
- One skill per directory
- Filenames lowercase-kebab-case
- All reference and example files use `.md` extension
- Fictional canon (institution name, character names) **contained to examples/ only**
- Suggested fictional institution name: **Brookmere University** (or similar deliberately neutral name not matching any real institution)

---

## Release Notes Template (for v1.0.0)

```
## WhitegloveAI Claude Skills Library for Higher Education — v1.0.0

Free, open-source Claude Skills purpose-built for higher education institutional operations. Distributed as a Claude Code Plugin Marketplace.

**87 skills across 14 plugins** — the per-plugin taxonomy summed to 87 when authored; library shipped at 87:
- board-of-regents (6), president-cabinet (6), admissions-enrollment (7), financial-aid (6), academic-affairs (7), student-affairs (7), research-compliance (6), finance-business (7), athletics-compliance (6), hr-faculty (6), communications-marketing (6), it-information-security (6), accreditation (5), advancement (6)

**Built for the federal regulatory reality of higher education:**
- Title IV (HEA) citation precision across financial-aid plugin
- FERPA canonical citation on every student-records skill
- Title IX, Title VI, Section 504, ADA, Clery Act, VAWA citation hygiene
- Common Rule (45 C.F.R. § 46), 42 C.F.R. Parts 50/93/94, EAR/ITAR/OFAC on research-compliance
- NCAA Bylaw citation by section on athletics-compliance
- IRS § 170(f)(8) on advancement gift acknowledgment
- Uniform Guidance (2 C.F.R. Part 200) on finance and grants
- NIST AI RMF anchored AI governance throughout
- Multi-accreditor framing (SACSCOC, HLC, MSCHE, NWCCU, NECHE, WSCUC)

**Quality bar:**
- Every skill in the 800–1,200 word band
- One worked example per skill
- Selective reference files for domain depth
- Jurisdiction-agnostic instructional layer; fictional Brookmere University contained to examples/
- Advisory scaffolding disclaimers on all legally sensitive skills (research compliance, financial aid, Title IX, conduct, tenure, athletics, accreditation)

**Install:**
`/plugin marketplace add whitegloveai/claude-skills-highered`

**License:** MIT. Free for any college, university, vendor, or contributor to use, modify, and redistribute.

Built by WhitegloveAI — your Managed AI Service Provider™.

Companion to claude-skills-gov (local government, 68 skills) and claude-skills-k12 (K-12 districts, 70 skills). At 87 skills, the higher-education library is the largest in the WhitegloveAI Skills series.
```

---

*This file is the project constitution. Every Claude Code session in this project loads it automatically.*
