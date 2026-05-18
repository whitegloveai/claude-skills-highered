# communications-marketing

Claude skills for the institutional communications and marketing office in higher education. Built for press secretaries, communications directors, social media managers, alumni-relations editors, and chief communications officers who need fast, on-brand, FERPA-aware drafts.

## Skills

| Skill | What it does |
| --- | --- |
| `press-release-drafter` | Drafts an AP-style institutional press release on a news topic — research finding, faculty award, capital project, enrollment milestone, leadership appointment, accreditation news — with headline, dateline, lead, body, quotes, and boilerplate. FERPA-safe when individuals are referenced. |
| `alumni-newsletter-builder` | Drafts a monthly or quarterly alumni newsletter with sections for alumni accomplishments, institution news, upcoming events, giving opportunities, class notes, and recognition. Warm, plain-language, FERPA-aware on current student references. |
| `social-media-institutional-style` | Drafts platform-specific social media content (LinkedIn, Instagram, Facebook, X, TikTok, YouTube) consistent with the institution's voice and brand. Accessibility-compliant — alt text, captions, plain language. Considers each platform's audience and norms. |
| `crisis-comms-template` | Drafts the comms team's tactical crisis comms playbook — media holding statement, talking points, journalist outreach script, social media response tree, FAQ document, internal comms cascade. Tactical, fast-deploy. **Companion to** the president-cabinet plugin's `crisis-comms-template`, which covers the presidential-voice messages (Clery Timely Warning, Emergency Notification, post-event campus message) and the Clery legal triggers. |
| `recognition-announcement` | Drafts a recognition announcement — faculty award, staff award, student award, alumni award, honorary degree, named recognition. Warm, sincere, and audience-appropriate. |
| `op-ed-drafter` | Drafts an op-ed under a leader's byline (president, provost, dean, regent chair) on an institutional issue — public policy debate, sector trends, community engagement, research findings, current event response. Plain-language, accessible to general audiences. |

## How this plugin's `crisis-comms-template` differs from the president-cabinet one

There are two `crisis-comms-template` skills in this library. They are intentionally complementary, not duplicative.

- **`president-cabinet/crisis-comms-template`** — Templates for the institution's **presidential-voice** crisis messages: Clery Timely Warning (34 C.F.R. § 668.46(e)), Clery Emergency Notification (34 C.F.R. § 668.46(g)), post-event campus update, family liaison message, Title IX-coordinator note, media holding statement. The on-duty decision-maker authors of record are the campus safety chief and the institution's designated official.
- **`communications-marketing/crisis-comms-template`** — The **comms team's tactical playbook** that wraps around those legal triggers: media holding statement variants, journalist outreach script, social media response tree, FAQ document, internal comms cascade, and a press-officer go-bag. Author of record is the chief communications officer.

Use both. The president-cabinet skill produces the messages that satisfy Clery and reach the campus community. The communications-marketing skill produces the tactical artifacts the press office uses to handle media, social media, and internal stakeholders while the event unfolds.

## Install

```
/plugin marketplace add whitegloveai/claude-skills-highered
/plugin install communications-marketing
```

## Federal anchors

- FERPA — 20 U.S.C. § 1232g; 34 C.F.R. Part 99
- Clery Act — 20 U.S.C. § 1092(f); 34 C.F.R. § 668.46 (Timely Warning and Emergency Notification legal triggers are anchored in the president-cabinet plugin)
- Title IX — 20 U.S.C. § 1681; 34 C.F.R. Part 106
- Section 504 / ADA web accessibility — 29 U.S.C. § 794; 34 C.F.R. Part 104; 42 U.S.C. § 12131 et seq.; institutional standard WCAG 2.1 AA
- Copyright Act — 17 U.S.C. § 101 et seq. (image and content licensing)
- COPPA — 15 U.S.C. § 6501 et seq.; 16 C.F.R. Part 312 (where marketing reaches K-12 audiences)
- NIST AI Risk Management Framework — universal AI governance baseline
- State open records laws, state right-of-publicity statutes, state donor recognition naming policies — overlay in examples

## License

MIT. Free for any college, university, vendor, or contributor to use, modify, and redistribute.

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™. Need this operationalized across your institution? [Talk to us.](https://whitegloveai.com/contact)*
