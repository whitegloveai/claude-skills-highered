# board-of-regents

Claude skills for the board of regents, trustees, or governors office in higher education — the institution's governing body. Used by board secretaries and clerks, board chairs, presidents and chiefs of staff, general counsel, and the regents or trustees themselves.

Public institutions are subject to the applicable state open meetings law (commonly called a sunshine law, open public meetings act, or freedom of information act, varying by state) along with the institution's enabling statute and board bylaws. Private institutions are governed by their bylaws, state nonprofit corporate statutes, and (for tax-exempt institutions) federal tax law at 26 U.S.C. § 501(c)(3). These skills produce instructional output that is generic across both worlds; specific state frameworks appear only in `examples/`.

General counsel and the board secretary or clerk are required reviewers on every artifact produced by these skills.

## Federal anchors

- Federal recognition framework for accreditation, which the board oversees — 34 C.F.R. Part 602
- FERPA on student matters that surface in board materials — 20 U.S.C. § 1232g; 34 C.F.R. Part 99
- IRS § 501(c)(3) governance considerations for private institutions — 26 U.S.C. § 501(c)(3); 26 C.F.R. § 1.501(c)(3)-1
- Solomon Amendment on military recruiter access policy — 10 U.S.C. § 983
- Board responsibility for Title IV oversight under the Higher Education Act — 20 U.S.C. § 1099c
- NIST AI Risk Management Framework for board-level AI governance policy

## State law overlay

Public institution boards generally must give advance public notice, conduct business in open session except for narrowly defined closed-session topics, take final action only in open session, and create a record of votes. The specific notice period, the permitted closed-session topics, the recording requirements, and the penalty structure are set by the applicable state open meetings statute. Private institution boards follow their bylaws and state nonprofit corporate law, which typically do not require open meetings but impose fiduciary duties of care, loyalty, and obedience.

## Skills

| Skill | Purpose |
| --- | --- |
| [agenda-builder](skills/agenda-builder/SKILL.md) | Drafts a board meeting agenda satisfying bylaws and the applicable state open meetings law |
| [minutes-drafter](skills/minutes-drafter/SKILL.md) | Drafts board meeting minutes with attendance, motions, votes, and executive session entry/exit |
| [regent-briefing-memo](skills/regent-briefing-memo/SKILL.md) | Drafts a plain-language briefing memo to a regent or trustee on a specific topic |
| [policy-action-tracker](skills/policy-action-tracker/SKILL.md) | Drafts a tracking document for board-level policy actions through the institution's policy lifecycle |
| [resolution-drafter](skills/resolution-drafter/SKILL.md) | Drafts a board resolution in standard parliamentary form with citation to underlying authority |
| [executive-session-handler](skills/executive-session-handler/SKILL.md) | Drafts notice and procedural memo for entering executive (closed) session under the applicable authority |

## Install

```
/plugin install board-of-regents
```

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™.*
