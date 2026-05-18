# financial-aid

Claude skills for the financial aid office in higher education. The highest Title IV audit exposure plugin in the WhitegloveAI Higher Education Skills Library. Department of Education program reviews, single audits, and Heightened Cash Monitoring 2 (HCM2) findings can cost institutions millions of dollars and disrupt access to Pell, Direct Loan, Federal Work-Study, and campus-based aid. Citation precision is non-negotiable.

These skills structure information for the financial aid director, the verification team, and counselors who hold the federal regulatory authority. **They do not make eligibility determinations.** Satisfactory Academic Progress appeal outcomes, professional judgment adjustments, Return of Title IV (R2T4) calculations, and verification adjudication remain with the financial aid administrator under 34 C.F.R. Parts 668, 673, 674, 675, 682, 685.

## Federal anchors

- Higher Education Act (HEA) — 20 U.S.C. § 1070 et seq.
- Title IV regulations — 34 C.F.R. Parts 668, 673, 674, 675, 682, 685
- Return of Title IV Funds — 34 C.F.R. § 668.22
- Satisfactory Academic Progress (SAP) — 34 C.F.R. § 668.34
- Verification — 34 C.F.R. § 668.51–61
- Professional Judgment — HEA § 479A; 34 C.F.R. § 668.32(b)
- Pell Grant — 34 C.F.R. Part 690
- Direct Loan — 34 C.F.R. Part 685
- FERPA — 20 U.S.C. § 1232g; 34 C.F.R. Part 99

## Skills

| Skill | Purpose | Advisory scaffolding |
| --- | --- | --- |
| [sap-appeal-response](skills/sap-appeal-response/SKILL.md) | Structures a student's Satisfactory Academic Progress appeal narrative under 34 C.F.R. § 668.34 | Yes |
| [professional-judgment-justifier](skills/professional-judgment-justifier/SKILL.md) | Drafts an aid administrator's professional judgment narrative under HEA § 479A and 34 C.F.R. § 668.32(b) | Yes |
| [return-of-title-iv-narrative](skills/return-of-title-iv-narrative/SKILL.md) | Drafts the explanatory narrative for a Return of Title IV Funds calculation under 34 C.F.R. § 668.22 | Yes |
| [award-letter-explainer](skills/award-letter-explainer/SKILL.md) | Drafts a plain-language explainer of a student's financial aid award letter | No |
| [verification-request-letter](skills/verification-request-letter/SKILL.md) | Drafts the letter requesting verification documents under 34 C.F.R. § 668.51–61 | No |
| [financial-aid-appeal-decision](skills/financial-aid-appeal-decision/SKILL.md) | Structures the institution's decision letter on a financial aid appeal | Yes |

## Install

```
/plugin install financial-aid
```

## A note on federal citation precision

Every Title IV-touching skill in this plugin carries the full Code of Federal Regulations prefix on every citation. The Department of Education's program review process and the institution's annual single audit under 2 C.F.R. Part 200 Subpart F both turn on whether the institution can show the rule, the determination, and the supporting documentation. Loose citation invites findings. The skills in this plugin model precise citation discipline for the office.

## FERPA posture

Student-level financial aid records are education records under FERPA (20 U.S.C. § 1232g; 34 C.F.R. Part 99). Drafts produced by these skills are intended for use inside the financial aid office's authorized workflow. Do not paste student identifiers into external AI tools that lack a written FERPA-compliant data processing agreement with the institution.

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™.*
