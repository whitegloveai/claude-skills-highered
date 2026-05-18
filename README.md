# WhitegloveAI Claude Skills Library for Higher Education

> Free, open-source Claude Skills purpose-built for higher education institutional operations. Distributed as a Claude Code Plugin Marketplace.

**87 skills across 14 plugins** covering community colleges, four-year universities, and research universities — both public and private. Federal-first regulatory framing with multi-accreditor and multi-state overlay throughout. The largest library in the WhitegloveAI Skills series.

Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™.

---

## Install

In Claude Code:

```
/plugin marketplace add whitegloveai/claude-skills-highered
```

Then add the plugins you want — for example:

```
/plugin install financial-aid
/plugin install student-affairs
/plugin install research-compliance
```

Or install everything at once via the marketplace UI.

---

## What's Inside

| Plugin | Skills | Federal anchor |
| --- | --- | --- |
| [board-of-regents](plugins/board-of-regents/README.md) | 6 | Open meetings, board governance |
| [president-cabinet](plugins/president-cabinet/README.md) | 6 | Institutional governance |
| [admissions-enrollment](plugins/admissions-enrollment/README.md) | 7 | Title VI, ED guidance on AI in admissions |
| [financial-aid](plugins/financial-aid/README.md) | 6 | Title IV (HEA); 34 C.F.R. Parts 668, 673, 674, 675, 682, 685 |
| [academic-affairs](plugins/academic-affairs/README.md) | 7 | Title IX, Title VI, accreditor standards |
| [student-affairs](plugins/student-affairs/README.md) | 7 | Title IX, FERPA, Section 504, ADA, Clery |
| [research-compliance](plugins/research-compliance/README.md) | 6 | Common Rule (45 C.F.R. § 46), 42 C.F.R. Parts 50/93/94, EAR/ITAR/OFAC, Uniform Guidance |
| [finance-business](plugins/finance-business/README.md) | 7 | Uniform Guidance (2 C.F.R. Part 200), EDGAR |
| [athletics-compliance](plugins/athletics-compliance/README.md) | 6 | NCAA Manual, Title IX 34 C.F.R. Part 106.41 |
| [hr-faculty](plugins/hr-faculty/README.md) | 6 | Title VII, ADA, FMLA, Section 504 |
| [communications-marketing](plugins/communications-marketing/README.md) | 6 | FERPA-aware, public-records-aware |
| [it-information-security](plugins/it-information-security/README.md) | 6 | NIST AI RMF, FERPA, multi-state AI law |
| [accreditation](plugins/accreditation/README.md) | 5 | 34 C.F.R. Part 602; SACSCOC, HLC, MSCHE, NWCCU, NECHE, WSCUC |
| [advancement](plugins/advancement/README.md) | 6 | IRS § 501(c)(3), 26 U.S.C. § 170(f)(8), UBIT |

---

## Federal Regulatory Backbone

Every skill in this library is grounded in the federal regulatory framework that governs higher education. Skills cite the federal authority as primary; state-specific and accreditor-specific guidance appears in `examples/` files showing overlay.

- **Student records and privacy** — FERPA (20 U.S.C. § 1232g; 34 C.F.R. Part 99), HIPAA (45 C.F.R. Parts 160 and 164)
- **Financial aid** — HEA Title IV (20 U.S.C. § 1070 et seq.); 34 C.F.R. Parts 668, 673, 674, 675, 682, 685; R2T4 at 34 C.F.R. § 668.22; SAP at 34 C.F.R. § 668.34; verification at 34 C.F.R. § 668.51–61; professional judgment under HEA § 479A and 34 C.F.R. § 668.32(b)
- **Civil rights** — Title IX (20 U.S.C. § 1681; 34 C.F.R. Part 106), Title VI (42 U.S.C. § 2000d; 34 C.F.R. Part 100), Title VII (42 U.S.C. § 2000e), Section 504 (29 U.S.C. § 794; 34 C.F.R. Part 104), ADA Titles II and III (42 U.S.C. § 12131 et seq.; 28 C.F.R. Parts 35 and 36), Age Discrimination Act (42 U.S.C. § 6101 et seq.)
- **Campus safety** — Clery Act (20 U.S.C. § 1092(f); 34 C.F.R. § 668.46), VAWA amendments to Clery, Drug-Free Schools and Communities Act (20 U.S.C. § 1011i)
- **Research compliance** — Common Rule (45 C.F.R. § 46, Subpart A); HHS Subparts B/C/D; PHS research misconduct (42 C.F.R. Part 93); PHS financial COI (42 C.F.R. Part 50, Subpart F); NSF financial COI (45 C.F.R. Part 94); EAR (15 C.F.R. Parts 730–774); ITAR (22 C.F.R. Parts 120–130); OFAC (31 C.F.R.)
- **Athletics** — NCAA Manual (by Division and Bylaw), Title IX athletics requirements (34 C.F.R. Part 106.41)
- **Procurement and grants** — Uniform Guidance (2 C.F.R. Part 200), EDGAR (34 C.F.R. Parts 75–86)
- **Tax-exempt and advancement** — IRS § 501(c)(3) (26 U.S.C. § 501(c)(3); 26 C.F.R. § 1.501(c)(3)-1), charitable contribution substantiation (26 U.S.C. § 170(f)(8); IRS Publication 1771), UBIT (26 U.S.C. § 511–514)
- **Accreditation** — federal recognition framework at 34 C.F.R. Part 602; institution's regional or national accreditor cited by name in examples
- **AI governance** — NIST AI Risk Management Framework as universal baseline; state AI laws (TRAIGA, NY SHIELD-AI, CA AB 1584, CO SB 24-205, IL) referenced where relevant

---

## Advisory Scaffolding

Skills that touch legally sensitive areas — research compliance, Title IV appeals, Title IX, student conduct, academic integrity, tenure and promotion, ADA accommodation, NCAA eligibility, application essay evaluation — carry a verbatim disclaimer:

> Advisory scaffolding — not legal advice. Review by general counsel and [Title IX coordinator / IRB chair / financial aid director / conduct administrator / athletics compliance officer / accreditation liaison] required.

These skills **structure information for the decision-maker; they do not make determinations**. IRB skills never declare exempt/expedited/full-board. Title IV skills never make eligibility decisions. Title IX skills never reach responsibility findings. NCAA skills never make eligibility determinations. The decision authority remains with the institutional official designated under federal regulation, policy, or accreditor standard.

---

## Companion Libraries

- **[claude-skills-gov](https://github.com/whitegloveai/claude-skills-gov)** — local government (68 skills)
- **[claude-skills-k12](https://github.com/whitegloveai/claude-skills-k12)** — K-12 school districts (70 skills)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for authoring standards, citation hygiene rules, advisory scaffolding requirements, the containment rule, and the PR checklist.

---

## License

[MIT](LICENSE). Free for any college, university, vendor, or contributor to use, modify, and redistribute.

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™. Need this operationalized across your institution? [Talk to us.](https://whitegloveai.com/contact)*
