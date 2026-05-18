# academic-affairs

Claude Skills for the provost and academic affairs domain in higher education institutional operations. Drafted for deans, department chairs, faculty governance leaders, curriculum committee chairs, tenure and promotion committees, academic integrity officers, and the provost's office.

Part of the [WhitegloveAI Claude Skills Library for Higher Education](https://github.com/whitegloveai/claude-skills-highered).

## Skills

| # | Skill | Purpose | Advisory Scaffolding |
| --- | --- | --- | --- |
| 1 | `course-proposal-narrative` | Drafts a new-course proposal narrative for the institution's curriculum committee, covering rationale, learning outcomes, instructional methods, assessment, accreditor alignment, library and IT resource needs, and general education or transferability designations. | N |
| 2 | `program-review-report` | Drafts the body of a periodic academic program review report on a five- to seven-year cycle. Covers program description, student outcomes assessment, faculty profile, curriculum coherence, resource adequacy, recommendations, and action plan. | N |
| 3 | `faculty-search-job-description` | Drafts a tenure-track or non-tenure-track faculty position description compliant with Title VI, Title VII, and Title IX nondiscrimination requirements; includes institutional posting language and a defensible qualifications structure. | N |
| 4 | `tenure-promotion-narrative-helper` | Structures a candidate's tenure and promotion case statement across teaching, scholarship, and service against the institutional standards in the faculty handbook. Title VII adverse-action aware. Does NOT make a tenure or promotion recommendation. | Y |
| 5 | `syllabus-policy-section` | Drafts the institutional policy section of a course syllabus, including academic integrity, accessibility (Section 504/ADA), Title IX mandatory reporting, religious accommodation, AI tool use policy, textbook cost disclosure (20 U.S.C. § 1015b), and FERPA classroom-recording notice. | N |
| 6 | `academic-integrity-response` | Drafts a notice-of-academic-integrity-concern letter to a student, covering the alleged violation, observed facts, institutional response pathway, student rights, and appeal route. Due process language baked in. Does NOT determine responsibility or recommend a sanction. | Y |
| 7 | `curriculum-committee-minutes` | Drafts minutes of a curriculum committee meeting, covering proposals reviewed, motions, votes, action items, and follow-up. Captures procedural compliance with institutional policy. | N |

## Federal regulatory backbone

Skills in this plugin reference, where relevant:

- FERPA — 20 U.S.C. § 1232g; 34 C.F.R. Part 99
- Title VII of the Civil Rights Act — 42 U.S.C. § 2000e
- Title IX — 20 U.S.C. § 1681; 34 C.F.R. Part 106
- Title VI of the Civil Rights Act — 42 U.S.C. § 2000d; 34 C.F.R. Part 100
- Section 504 of the Rehabilitation Act — 29 U.S.C. § 794; 34 C.F.R. Part 104
- Americans with Disabilities Act — 42 U.S.C. § 12131 et seq.; 28 C.F.R. Parts 35 and 36
- Higher Education Opportunity Act textbook provision — 20 U.S.C. § 1015b
- NIST AI Risk Management Framework as the AI governance baseline
- Regional accreditor framing (SACSCOC, HLC, MSCHE, NWCCU, NECHE, WSCUC) cited in examples only

State AI in classroom framing references Texas Responsible AI Governance Act (TRAIGA), New York SHIELD-AI, California AB 1584, Colorado SB 24-205, and Illinois AI-in-employment provisions where applicable.

## Install

```
/plugin marketplace add whitegloveai/claude-skills-highered
/plugin install academic-affairs@whitegloveai
```

## Voice and tone

Plain language. Institutionally appropriate. Due-process-careful on academic integrity. Title VII-aware on tenure and faculty search. FERPA-safe across all student-facing artifacts. Empathetic on academic integrity work, where students are typically under academic stress.

## License

MIT. Free for any college, university, vendor, or contributor to use, modify, and redistribute.

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™. Need this operationalized across your institution? [Talk to us.](https://whitegloveai.com/contact)*
