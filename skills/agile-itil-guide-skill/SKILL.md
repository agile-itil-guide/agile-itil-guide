---
name: agile-itil-guide-skill
description: Use when asked to find, explain, or apply content from the Agile ITIL Guide (a handbook combining agile ways of working with ITIL and IT service management) — choosing topics for a role or problem, running a team conversation from a topic's discussion questions, adapting one of its AI prompts to a team's own material, or navigating the glossary, index and reading site. For writing or changing the guide itself, use agile-itil-guide-maintainer-skill instead.
---

# Agile ITIL Guide (reader skill)

The Agile ITIL Guide is a content repository and reading website, not software. It has 49 topics in six parts, written in English (World), locale `en-001`, and translated or sibling-copied into dozens of other locale directories under `locales/`. Read it online at <https://agile-itil-guide.github.io>, or read the Markdown in a checkout. Each topic is `locales/en-001/topics/<slug>/index.md`; its first headline is its title. Read the topic itself before answering; do not answer from memory.

## Where things are

| Need | Look in |
|---|---|
| Part, number and slug of every topic | `spec/topics.tsv` (also the table of contents in `README.md`) |
| Where a term or concept lives | `glossary/index.md`, `index/index.md` (each points to a home topic) |
| The five-level maturity scale (Initiate, Develop, Standardize, Manage, Orchestrate) | `spec/maturity-model.md` |
| The AI skills topics link to | `skills/` (see `skills/README.md` for the list and sources) |
| Machine-readable overview | `llms.txt`, `llms.json` |
| Voice and spelling conventions | `STYLE_GUIDE.md` |

The six parts: (1) Agile foundations, (2) ITIL and IT service management foundations, (3) Service practices, the agile way, (4) IT asset and configuration management, (5) Bringing agile and ITIL together, (6) People, conversations, and AI. There is no preface; the opening material is in `README.md`.

## What a topic contains

Every written topic follows one 15-section template, in this order: Why this matters, Core concepts, Best practices, Questions to discuss with your team (exactly six), In practice (a fictional worked example), Four perspectives (delivery, operations, leadership, customers), Common failure modes, Maturity model, Checklist, AI prompts, AI skills, Key sources, References. Jump to the section that serves the question.

## Choose topics

1. Ask what the person does (role), what problem they face, and how much time they have.
2. Match the problem to a topic using `index/index.md`, `glossary/index.md` and the learning-paths topic in Part 6. Name the topic by number and title, for example "Topic 3.4 — Change Enablement".
3. Offer a short path: one or two foundation topics, then the practice topics closest to the problem. Do not list all 49.

## Run a team conversation

1. Open the topic's `## Questions to discuss with your team`. There are six; pick one or two that fit the team.
2. Use the briefing under each question as the facilitator's notes: why it matters, what answers to expect, one follow-up.
3. State a one-sentence purpose, ask for facts before opinions, hear from everyone, and end with at most two actions with owners and dates.
4. Offer the worked example in `## In practice` as a fictional scenario to discuss, never as evidence. The Part 6 topic on team conversations collects formats.

## Apply an AI prompt or skill

1. Take a prompt from the topic's `## AI prompts`. Fill every `[square bracket]` with the person's real material, after removing personal data, credentials and confidential detail.
2. Keep the boundaries: do not invent numbers, sources, quotations or compliance claims; use only the pasted material; ask clarifying questions first; mark assumptions; list what you are unsure of.
3. Check the output against the pasted material. Anything that affects customers or production needs a person's review.
4. `## AI skills` links to skills in `skills/<name>/SKILL.md` (Claude Code format), copied unchanged from the skills-on-ai collection. Open the linked skill and follow it for the activity (for example `agile-standup`, `change-request`, `postmortem`).

## Rules for answering

- Cite the topic and its References; do not add sources the topic does not contain.
- Say what the guide marks as unverified (for example ITIL vocabulary taken from secondary sources, or ITIL 5 details) and point to the framework owner's current publications.
- Do not give legal advice; say which rule to read and who to ask.
- Use ITIL(R) and other names accurately and do not imply endorsement.
- A topic marked "_Not yet written._" is a stub; say it is not yet written rather than guessing its content.

## Troubleshooting

- Wrong or missing translation: `en-001` is the canonical text; other locales may be drafts or sibling copies. Fall back to `en-001`.
- A cross-reference "Topic N.N — Title" does not match: titles come from each topic's first headline, and numbering follows `spec/topics.tsv`.
- Report errors in the repository issues or discussions (see `CONTRIBUTING.md`).
