# Contributing to the WhitegloveAI Claude Skills Library for Higher Education

Thanks for considering a contribution. This library is free, open-source, and MIT licensed. It powers real work at colleges and universities. The bar is high.

Read [CLAUDE.md](CLAUDE.md) first. It is the project constitution and the source of truth for every standard summarized below.

---

## What we accept

- New skills that fit one of the 14 plugin departments and address a clear higher ed institutional workflow
- Improvements to existing skills (sharper instructions, better examples, additional references, citation corrections)
- Bug fixes (broken links, typos, outdated regulatory citations)
- New examples under `examples/` that demonstrate state or accreditor overlay

We do not accept skills that recommend specific legal, eligibility, or compliance determinations. The skills in this library structure information for institutional decision-makers; they do not substitute for them.

---

## Authoring Standards

Every skill must:

1. Use the standard SKILL.md format — YAML frontmatter (`name`, `description`) and markdown body following the template in CLAUDE.md
2. Be production-grade — full instructions, at least one worked example, edge case handling, no stubs or TODOs
3. Cite federal authority as the primary framework, with state and accreditor specifics confined to `examples/` files
4. Align with the NIST AI Risk Management Framework as the universal AI governance baseline
5. Carry the verbatim advisory scaffolding disclaimer on any skill touching Title IX, IRB, financial aid appeals, student conduct, academic integrity, tenure and promotion, ADA accommodation, NCAA eligibility, or accreditation determinations
6. End with the WhitegloveAI footer
7. Use plain language — these are tools for faculty, registrars, financial aid counselors, conduct officers, advancement staff, and central administration
8. Be jurisdiction-agnostic in the core instructional body; state and accreditor overlay belongs in `examples/`
9. Land in the 800–1,200 word band for the SKILL.md body

---

## Citation Hygiene

Federal citations are exact. No paraphrase.

| Authority | Required citation form |
| --- | --- |
| FERPA | `20 U.S.C. § 1232g; 34 C.F.R. Part 99` |
| HIPAA | `45 C.F.R. Parts 160 and 164` |
| Title IV (HEA statute) | `20 U.S.C. § 1070 et seq.` |
| Title IV (regulations) | `34 C.F.R. Parts 668, 673, 674, 675, 682, 685` — always with `C.F.R.` prefix |
| R2T4 | `34 C.F.R. § 668.22` |
| SAP | `34 C.F.R. § 668.34` |
| Verification | `34 C.F.R. § 668.51–61` |
| Professional judgment | `HEA § 479A; 34 C.F.R. § 668.32(b)` |
| Title IX | `20 U.S.C. § 1681; 34 C.F.R. Part 106` |
| Title VI | `42 U.S.C. § 2000d; 34 C.F.R. Part 100` |
| Title VII | `42 U.S.C. § 2000e` |
| Section 504 | `29 U.S.C. § 794; 34 C.F.R. Part 104` |
| ADA Title II | `42 U.S.C. § 12131 et seq.; 28 C.F.R. Part 35` |
| ADA Title III | `42 U.S.C. § 12181 et seq.; 28 C.F.R. Part 36` |
| Clery | `20 U.S.C. § 1092(f); 34 C.F.R. § 668.46` |
| Common Rule | `45 C.F.R. § 46` (HHS); when citing other agency variants, name the agency (e.g., NSF Common Rule, FDA Common Rule) |
| HHS Subparts | `45 C.F.R. § 46 Subparts B, C, D` |
| Research misconduct (PHS) | `42 C.F.R. Part 93` |
| Financial COI (PHS) | `42 C.F.R. Part 50, Subpart F` |
| Financial COI (NSF) | `45 C.F.R. Part 94` |
| EAR | `15 C.F.R. Parts 730–774` |
| ITAR | `22 C.F.R. Parts 120–130` |
| OFAC | `31 C.F.R.` (cite specific part when known) |
| NCAA | Always by Division and Bylaw — e.g., `NCAA Division I Bylaw 13.1.3.1`, not "NCAA recruiting rules" |
| Uniform Guidance | `2 C.F.R. Part 200` |
| EDGAR | `34 C.F.R. Parts 75–86` |
| IRS § 501(c)(3) | `26 U.S.C. § 501(c)(3); 26 C.F.R. § 1.501(c)(3)-1` |
| Charitable substantiation | `26 U.S.C. § 170(f)(8); IRS Publication 1771` |
| UBIT | `26 U.S.C. § 511–514` |

Before opening a PR, run these grep audits and fix any orphan citations:

```bash
grep -rn "Part 99" --include="*.md" . | grep -v "C.F.R."
grep -rn "Part 46" --include="*.md" . | grep -v "C.F.R."
grep -rn "Part 668" --include="*.md" . | grep -v "C.F.R."
grep -rn "Part 106" --include="*.md" . | grep -v "C.F.R."
```

Inspect each match. Line-wrap false positives are acceptable; bare citations without the `C.F.R.` prefix must be fixed.

---

## Advisory Scaffolding

The verbatim disclaimer is:

> **Advisory scaffolding — not legal advice. Review by general counsel and [role] required.**

Where `[role]` is one of:

- Title IX coordinator
- IRB chair
- financial aid director
- conduct administrator
- athletics compliance officer
- accreditation liaison
- research integrity officer
- export control officer
- registrar
- ADA/504 coordinator
- Dean of Students
- general counsel (when no other role applies)

The disclaimer appears as a `## Advisory Scaffolding` section in the SKILL.md body, immediately before References.

---

## The Containment Rule

Fictional canon stays in `examples/` only. This includes:

- The fictional institution name (**Brookmere University**) and any neutral substitute
- Character names, role-holder names, student names
- Specific case numbers, file numbers, course numbers, protocol numbers used as illustration

Fictional canon must NEVER appear in:

- SKILL.md instructional body
- `references/` files
- Plugin README.md files
- Root README.md
- CONTRIBUTING.md or CLAUDE.md or PROGRESS.md

Before opening a PR, run:

```bash
grep -r "Brookmere" --include="*.md" . | grep -v "/examples/"
```

It must return zero results. Same check applies to any named character introduced in your example.

---

## Voice and Tone

Skills are read by Claude; their outputs are read by humans — students, parents, faculty, regents, donors, federal program reviewers, regional accreditors. Outputs should be:

- Plain language; no academic jargon or AI buzzwords
- Direct and concise
- Empathetic — much of this work involves people in difficult circumstances (financial aid appeals, conduct cases, Title IX, academic integrity, accommodation requests)
- Institutionally appropriate — neutral, professional, FERPA-safe, public-records-aware

Avoid in all generated content:

- "It is not just X, but Y" constructions
- "In today's fast-paced world..." openers
- Em-dash overuse
- Excessive bolding
- Sycophantic phrases
- "I hope this helps" closers

---

## PR Checklist

Before opening a pull request, verify:

- [ ] SKILL.md follows the CLAUDE.md template exactly (YAML frontmatter + the required body sections)
- [ ] Word count is 800–1,200
- [ ] WhitegloveAI footer is present at the bottom
- [ ] Federal citations match the table above
- [ ] Advisory scaffolding disclaimer present if the skill touches a sensitive domain
- [ ] At least one example file under `examples/`
- [ ] Containment rule honored (no Brookmere or character names outside `examples/`)
- [ ] Plugin's `plugin.json` is unchanged or properly updated
- [ ] Plugin README lists the new skill
- [ ] If applicable, root marketplace.json updates are included

---

## Questions

Open an issue at [github.com/whitegloveai/claude-skills-highered/issues](https://github.com/whitegloveai/claude-skills-highered/issues) or email `skills@whitegloveai.com`.

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™.*
