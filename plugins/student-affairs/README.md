# Student Affairs

Claude skills for the dean of students, student conduct, residence life, Title IX, disability services, and parent communication functions in higher education. Every skill is FERPA-aware, cites federal authority precisely, and aligns to the NIST AI Risk Management Framework. Skills that touch the highest litigation exposure carry advisory scaffolding directing review by general counsel and the relevant institutional official.

## Skills in this plugin

| Skill | Artifact | Advisory Scaffolding |
| --- | --- | --- |
| `student-conduct-letter` | Notice-of-charges letter for a conduct hearing, with due process language | Yes |
| `title-ix-investigation-summary` | Structured Title IX investigation summary (no responsibility finding) | Yes |
| `residence-life-incident-report` | Residence life staff incident report routed to the correct office | No |
| `student-org-recognition` | Student organization recognition or renewal letter | No |
| `mental-health-resource-message` | Trauma-informed outreach to a student of concern with resource routing | No |
| `accommodation-letter` | Section 504 / ADA accommodation determination notice to the student | Yes |
| `parent-communication-helper` | FERPA-aware response to parent inquiries through the four FERPA pathways | No |

## Install

```
/plugin marketplace add whitegloveai/claude-skills-highered
/plugin install student-affairs
```

## Federal regulatory anchors

- FERPA — 20 U.S.C. § 1232g; 34 C.F.R. Part 99
- Title IX — 20 U.S.C. § 1681; 34 C.F.R. Part 106
- Section 504 — 29 U.S.C. § 794; 34 C.F.R. Part 104
- ADA Title II (public institutions) — 42 U.S.C. § 12131 et seq.; 28 C.F.R. Part 35
- ADA Title III (private institutions) — 42 U.S.C. § 12181 et seq.; 28 C.F.R. Part 36
- Clery Act — 20 U.S.C. § 1092(f); 34 C.F.R. § 668.46
- VAWA amendments to Clery — 20 U.S.C. § 1092(f)(8)
- Title VI — 42 U.S.C. § 2000d; 34 C.F.R. Part 100
- Drug-Free Schools and Communities Act — 20 U.S.C. § 1011i
- Constitutional due process at public institutions — *Goss v. Lopez*, 419 U.S. 565 (1975)

## Voice

Plain language. Trauma-informed where students are in difficulty. Due-process careful on conduct work. FERPA-safe at all times. Public-records-aware for public institutions. No jargon, no AI buzzwords, no sycophancy.

## Containment

Fictional institution names and case names appear only inside `examples/` directories. The skill bodies and references stay jurisdiction-agnostic and federal-first.

## License

MIT.

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™. Need this operationalized across your institution? [Talk to us.](https://whitegloveai.com/contact)*
