# multi-ai-workspace

**A portable, human-led AI workspace for knowledge management, commercial productivity and continuous improvement.**

Developed by [Jean Tan](https://www.linkedin.com/in/jean-mj-tan/), an enterprise sales and strategic partnerships professional based in Singapore. Started in November 2026, this is a living project built through hands-on experimentation with several AI assistants.

> All public examples and templates are generic. No employer, customer or confidential business data is included.

---

## 1. The problem

Working with several AI assistants brings challenges that go beyond subscription costs and usage limits:

- Knowledge and instructions get scattered across platforms.
- Switching assistants means repeating context and retraining them.
- Written instructions don't necessarily stop mistakes from recurring.
- Each assistant has different strengths, limits and abilities to act.
- What works for one person is hard to replicate across a team.

I wanted a working environment where knowledge, decisions and methods stay portable, whichever AI assistant I use. The aim isn't simply to automate more tasks. It's to build a system that improves over time without adding management overhead.

## 2. Design principles

| Principle | In practice |
| --- | --- |
| **Own the knowledge** | Instructions, playbooks and decisions live in repositories I control, not only inside AI platforms. Personal preferences are kept separate from employer-specific rules, so the setup moves with me. |
| **Each AI does what it's best at** | Responsibilities follow each assistant's demonstrated strengths and limits. |
| **Continuity through handoffs** | A structured handoff note lets another assistant continue the work without repetition. |
| **Human approval** | Clear boundaries for external communication, sensitive data and anything that can't be undone. |
| **Evidence over promises** | Every claim is labelled: documented, implemented, tested or verified. |
| **One active version** | Each document has one current version; older versions are archived, not left lying around. |

## 3. Workspace architecture

The workspace separates shared knowledge, each AI's own records and role-specific information.

```
AI Workspace
│
├── 00 Start Here
│   ├── START HERE
│   ├── Handoff
│   └── Decision Log
│
├── 01 Portable Profile
│   └── Working preferences and principles
│
├── 02 Role Pack
│   └── Role-specific instructions and boundaries
│
├── 03 Playbooks
│   └── Repeatable workflows and procedures
│
├── 04 Knowledge Base
│   └── Learning, observations, ideas and insights
│
├── AI-Specific Workspaces
│   ├── Working-style notes
│   ├── Operating protocol
│   ├── Incident log
│   └── Peer-review findings
│
├── Shared AI Prompts
│   └── Onboarding, assessment and cross-validation
│
└── Archives
    └── Superseded document versions
```

### Technology layers

| Tool | Purpose |
| --- | --- |
| Google Drive | Shared working documents, instructions, playbooks and handoffs |
| Obsidian | Personal knowledge management, connected thinking and evolving ideas |
| GitHub | Public documentation, generic templates and reusable methods |
| AI assistants | Research, execution, strategic thinking, drafting and validation |

The architecture is designed to evolve: a new tool can be added without replacing everything else.

## 4. Multi-AI collaboration

Rather than expecting every assistant to do every task equally well, I assign responsibilities based on what I've observed.

| Role | Current responsibility |
| --- | --- |
| Claude | Research, workflow development, execution and coordination |
| ChatGPT | Strategic exploration, brainstorming, drafting and independent review |
| Gemini | Read-only backup and workspace continuity |
| Human (me) | Direction, judgment, prioritisation and final approval |

These assignments aren't permanent. They change as capabilities, reliability and business needs change.

## 5. Continuous improvement

Every AI assistant keeps its own operating protocol and incident log. When something goes wrong:

1. Repair the affected work.
2. Decide whether the issue is new or a repeat.
3. Find the underlying cause.
4. Improve the workflow or the check that let it through.
5. Document the corrective action.
6. Test whether the fix actually works.
7. Share lessons that apply to other assistants.

**When a rule keeps failing, change the check, not just the wording.** An incident isn't resolved because an AI apologises or updates its instructions. It's resolved when the test passes.

## 6. What failed, and what I changed

This project is shaped by practical failures, not just theory.

| What happened | What I changed |
| --- | --- |
| An AI could read shared files but couldn't keep instructions given in chat. | Set it up through the platform's supported settings with reference documents attached, and assigned it a read-only backup role. |
| An AI gave click-by-click instructions for a button that didn't exist. | Product-specific steps must be checked against the official help page, or clearly marked as unverified. |
| Prospecting checks repeatedly accepted weak evidence that someone still worked at a company. | Tightened the evidence standard itself instead of rewriting the same instruction again. |
| One AI's self-assessment risked being shaped by another AI's conclusions. | Each AI now completes its own assessment independently before any peer review. |
| Repeated prompt revisions during execution caused interruptions and rework. | Added end-to-end checks before release and kept versions stable while work is running. |
| *Risk prevented:* several assistants writing to the same workspace could overwrite each other's documents. | Each AI owns its own documents, with naming conventions and clear write boundaries. |

The central lesson: effective AI adoption needs workflow design, governance and verification, not just better prompting.

## 7. Results so far

**Tested, November 2026**

- Three AI assistants can read the same shared workspace; two can also update it.
- A second assistant resumed live work from the Handoff note alone, with no context re-explained.
- Each AI has its own operating protocol and incident log.
- A first cross-AI peer review identified complementary strengths and improvement practices.
- Reusable commercial playbooks and a shared knowledge structure are in place.

**Still being validated**

- Consistent use of instructions across new conversations
- Long-term effectiveness of corrective controls
- Fewer repeated mistakes and manual interventions
- Actual time savings across assistants
- Replicating individual workflows across a commercial team

These are early results from a personal working environment, not enterprise-scale benchmarks.

## 8. Getting started

Generic templates are coming soon in [`/templates`](./templates):

| Template | Purpose |
| --- | --- |
| START HERE | A common entry point for every AI assistant |
| Handoff | Current work, decisions, pending actions and next steps |
| Decision Log | Decisions, reasons and approval status |
| AI Operating Protocol | Working rules, verification requirements and an incident log |

Start with one assistant and one repeatable workflow. Set up the knowledge structure and verification rules before adding more tools or automation, then adapt the templates to your own responsibilities and data.

## 9. Where this is heading

This project starts with my own commercial workflows. Next, I'm exploring:

- Turning AI-assisted sales and partnership workflows into reusable methods and training material
- Cross-AI learning and independent validation
- Scaling individual expertise into team capabilities

---

I approach AI from a commercial perspective, combining professional experience with hands-on experimentation, and I'm documenting the journey openly so others can learn from both what worked and what didn't.

[Connect with me on LinkedIn](https://www.linkedin.com/in/jean-mj-tan/) · Singapore 🇸🇬
