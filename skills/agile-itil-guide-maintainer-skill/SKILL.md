---
name: agile-itil-guide-maintainer-skill
description: Use when asked to write, review, translate, renumber or update a topic, glossary entry, skill link, reference, locale or the reading website in the Agile ITIL Guide monorepo, run its quality gates, or publish the site — keeping everything consistent with spec/index.md. For reading or applying the guide's content, use agile-itil-guide-skill instead.
---

# Agile ITIL Guide (maintainer skill)

A specification-driven content monorepo: a book (49 Markdown topics, 6 parts, many locales) plus a SvelteKit static reading site. Agents do most of the authoring and checking.

## Read first, in order

1. `spec/index.md` — the governing specification (product definition, layout, 15-section topic template §3, manifest §4, locales §4a, style §5, citation rules §6, skills §7, consistency §8, site §9, definition of done §10, gates §11, renumbering §12). The spec wins wherever files disagree: fix the file, or change the spec on purpose and align everything in the same commit.
2. `AGENTS.md` (hard rules and workflow; `CLAUDE.md` is a pointer to it), then the role card in `AGENTS/` (`researcher`, `topic-author`, `reviewer`, `reference-editor`, `site-developer`).
3. `STYLE_GUIDE.md`, `spec/topics.tsv`, `spec/maturity-model.md`, `plan.md` (phases), `tasks.md` (live checklist).

## Repo layout

- `locales/<language>-<region>/topics/<slug>/` with `index.md`, a relative symlink `README.md -> index.md`, and an immutable `.locale-peer-id`. `en-001` is canonical; every other locale must have exactly the manifest slugs.
- `glossary/index.md`, `index/index.md` — reference matter; one home topic per concept.
- `skills/` — copied skills (unchanged, from `~/git/skills-on-ai/skills-on-ai/skills`, listed in `skills/README.md`) plus the two original skills `agile-itil-guide-skill` and `agile-itil-guide-maintainer-skill`.
- `_sources/research-notes.md` — verified research; `audits/` and `docs/audits/` — audit output.
- `bin/` — `check`, `build-llms`, `build-readme`, `deploy-site`, `locale-peer-id`, `grep-locale-peer-id`, `slug-case`, `markdown-read-to-headline`.
- `agile-itil.github.io/` — the site subproject (SvelteKit 3, Svelte 5, adapter-static, pnpm, Lily Design System packages). `llms.txt`, `llms.json`, `sitemap.xml`, `sitemaps/`, `tools/gen_sitemap.py` are generated or supporting files.

## Hard rules (from AGENTS.md)

Never invent sources, URLs, figures or quotations. Verify every Wikipedia slug (5 to 12 per topic, each also in References). Follow the 15-section template exactly with its counts (six questions; 8 to 12 best practices; 3 to 5 maturity rows; 6 to 12 checklist items; 3 to 5 prompts; 1 to 5 skills). Directory names are slugs with no numbers. Work serially: one writer per file, no fan-out unless the maintainer asks. Cross-references read "Topic N.N — Title" with the exact title. Fictional examples only. Do not edit copied skills here; change them upstream and copy again. Never edit `agile-itil.github.io/src/content/`; change the source and run the sync script.

## Writing or changing a topic

1. Research and record what you read in `_sources/research-notes.md`.
2. Draft `locales/en-001/topics/<slug>/index.md`; first line `# Title`, then a bold one-sentence thesis. En-001 spelling, second person, acronyms expanded on first use per topic.
3. Prompts: bold purpose, fenced `text` block, `[placeholders]`, request for clarifying questions, "List what you are unsure of."
4. Structural changes (add, rename, remove a topic) update `spec/index.md` §4, `spec/topics.tsv`, `README.md`, `glossary/index.md`, `index/index.md` and `llms.*` in one commit; new topics go at the end of their part so numbers do not change (spec §12).
5. Register terms in glossary and index; tick `tasks.md` in the same commit.

## Gates and build commands

```
bin/check              # offline: locale names, completeness, peer ids, 15-section structure, skill links, cross-refs
bin/check --links      # also resolves every Wikipedia slug (network)
bin/check --strict     # also fails on stub topics; use for release
bin/build-llms         # regenerate llms.txt / llms.json
bin/build-readme       # regenerate the README table of contents (between toc markers)
```

Site (pnpm only, inside `agile-itil.github.io/`): `pnpm sync` (copy content in), `pnpm check` (0 errors), `pnpm build`, `pnpm dev`. Publish only with `bin/deploy-site` (a `git subtree push --prefix=agile-itil.github.io site main`; `--dry-run` previews). The `site` remote must exist first; never push to the site repository directly.

## Commit conventions

One logical change per commit, ending with the harness `Co-Authored-By` trailer. Commits may be SSH-signed; if one hangs, ask the maintainer to run `ssh-add`. After an interrupted batch, check what reached disk before re-running. Update `tasks.md` with the work.

## Pitfalls

- `bin/check` skips stubs (`_Not yet written._`) in content gates; `--strict` does not.
- Changing a first headline changes the title everywhere: rerun `bin/build-readme`, `bin/build-llms`, and fix every "Topic N.N — Title" cross-reference.
- `.locale-peer-id` values must be identical across locales for the same slug and never edited.
- Drift to know about: `bin/deploy-site` comments name `agile-itil-guide/agile-itil-guide.github.io` while spec §9 names `agile-itil/agile-itil.github.io`; `tasks.md` Phase 2 lists 1.4 as Scrum while the manifest has 1.4 as Delivery Forecasting and Planning Metrics. Confirm with the maintainer before relying on either.
