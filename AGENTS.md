# Omo Yorùbá of Southern California: agent guide

The website of Omo Yorùbá of Southern California, a 501(c)(3) founded in 1997 in Los
Angeles. Edited by the owner (technical, works with AI) and by org members who add
photos, news and events. Three jobs, in order: prove legitimacy and impact to grant
reviewers in under two minutes; make joining obvious; run the vendor, sponsor and ticket
funnels for the Odunde Festival (June, Leimert Park) and the End-of-Year Gala (November
or December).

This file is the tool-neutral contract for every coding agent (Claude Code, Codex, Cursor,
Copilot). `CLAUDE.md` imports it and adds the Claude Code entry points (ADR 0012).

Stack: Astro 7 with `output: 'server'` on Vercel and route caching; Sanity Studio v6 embedded
at `/admin` (ADR 0017); Storybook via `@storybook-astro/framework`; Bun workspaces; Node 22 runtime.

## Commands

| Command | Does |
| --- | --- |
| `bun install` | installs every workspace and the git hooks (lefthook) |
| `bun dev` | Astro dev server for `packages/web`; run it in the background, never in the foreground |
| `bun storybook` | Storybook (Phase 1) |
| `bun run test` | Vitest in every package that has a `vitest.config.ts` (`bun test` is Bun's own runner) |
| `bun e2e` | Playwright (Phase 3) |
| `bun lint` | Biome, then the em dash, Yoruba diacritics and colour literal checks (`.lintignore` lists the exemptions) |
| `bun typegen` | Sanity TypeGen: extracts `packages/content/schema.json`, generates `sanity.types.ts` (CI job `TypeGen drift` checks both) |
| `bun seed` | seeds the `development` dataset with the confirmed facts and photographs (`-- --dry-run`, `-- --replace`); needs an Editor token |
| `bun run export` | saves a dataset as NDJSON outside the repo (`OY_EXPORT_DIR`), the first step of a migration day |
| `bun run migrate -- <name>` | a stored-content migration's dry run; `--from <export>` rehearses, `--apply` writes, `restore <snapshot>` undoes (runbook, Migrations) |
| `bun run import-album -- <manifest>` | an album's photographs from a folder, as a dry run; `--apply` uploads the files and saves the album as a draft (`packages/content/scripts/import-album.ts`) |
| `bun run --filter @oy/content sanity -- <args>` | the Sanity CLI with `packages/web/.env` loaded (`documents`, `datasets`, `functions test`) |
| `bun check` | typecheck, lint, unit tests, toolchain pins; pre-push and CI run this |
| `bun run build` | production build of `packages/web` (`bun build` is Bun's bundler) |

Node 22 and Bun 1.4 must be active: `.mise.toml`, `.node-version` and `packageManager` pin
them (run `mise trust` once, then `mise install`).

## Where things live

Every workspace lives under `packages/`, apps and libraries alike, modelled on the
green-goods repo (ADR 0003). The handoff's `apps/` split is not used.

- `packages/web`: pages, layouts, actions, Sanity loading, `astro.config.ts`, the Studio mount.
- `packages/tokens`: every colour, type, spacing, pattern and font. Tokens only.
- `packages/ui`: every visual component (`.astro`) with its story and test; `.storybook/` config and theme.
- `packages/content`: the content model, structure, Pending registry, enquiry spec, GROQ, generated types, seed, the two Sanity Functions (`functions/`); `sanity.blueprint.ts` at the root declares them.
- `packages/lint`: em dash, Yoruba diacritics and colour literal checks; `yoruba-terms.json`.
- `docs/design`: the design handoff (brief, specs, prototypes). Read-only reference.
- `docs/adr`, `docs/plans`, `docs/tickets`, `docs/research`, `docs/runbook.md`.
- `.claude/skills`: this repo's own skills; `.agents/skills` is a symlink to it for other tools.
- `.mcp.json`: the Sanity MCP server for Claude Code (Codex: add it to `~/.codex/config.toml`).
- `.github`: CI (`ci.yml`), the weekly audit, Dependabot for action pins, the PR template.
- `sanity.blueprint.ts`: the Blueprint manifest for the Sanity Functions (kept at the root next to `bun.lock`).

## Rules that lint cannot catch

From `docs/design/README.md` section 3; that file is the source when in doubt.

- "Odunde" is one word in all display text (decision of 1 September 2026). The design
  system readme still spells it as two words; ignore that. The nav shows it with marks:
  "Ọdúndé Festival". Lowercase `odunde` in URLs and file names.
- The tax status carries no year (decision of 9 October 2026, ADR 0049): the trust line reads
  "501(c)(3) nonprofit • Founded 1997 • Los Angeles, CA" (EIN stays on Impact and Donate, decision of 22 November 2026), and the Tax status
  cell on Impact and Donate reads "501(c)(3)" with the note "Founded 1997". The handoff writes
  "501(c)(3) since 1997"; ignore that. "Since 1997" stays where it speaks of the organization
  or its work.
- Cards: 6px radius, paper ground, indigo hairline, 8px aṣọ òkè top edge, grain-dots
  texture (`data-card="grain-dots"` on the page root). Not 14px.
- No hover lift anywhere. Buttons darken or fill and settle 1.5% on press. Cards change
  border colour. Photos never zoom.
- Nav: Events dropdown (Ọdúndé Festival, End-of-Year Gala), Programs, Get Involved,
  Impact, Our Story, gold Donate button. Contact lives in the footer only. Full-screen
  overlay under 880px, as the ported CSS builds it (the brief and ROUTES say 760px; Phase 3
  kept the CSS). Logo mark 40px plus the two-line wordmark; line two hides under 1060px.
- Every Donate button opens the Give Dialog (Zeffy embed, fallback to Contact and the
  mailing address). `#give` in the URL opens it on load.
- A button set to the membership form opens the Join Dialog (Zeffy's membership form in the
  same shell, fallback to the member enquiry) once Organization details hold that form, and
  the member enquiry until then. A take-part row's member way is such a button. `#join` in the
  URL opens the dialog on load (ADR 0050). Zeffy is a frame in our own dialog, never a script.
- The Gala's Get tickets buttons open the Tickets Dialog on the Gala page while the edition's
  ticket link is a Zeffy ticket form (`#tickets` opens it on load, ADR 0052); any other ticket
  link opens in a new tab.
- Every form opens the Enquiry Modal (dialog on desktop, bottom sheet under 720px) from a
  card that first explains what it asks. Eight kinds: sponsor, performer, table, member,
  volunteer, enrol, vendor, contact.
- Yoruba Language Lessons (never "School"): one teacher, live online, times and fees agreed
  with her directly. No terms, no Saturdays, no venue.
- Gallery: album mosaic, no filters, opening an album opens the Lightbox (the brief's viewer), credits per album.
- No news: the site has no news posts, News page or homepage news section (ADR 0048). Page 17's
  wireframe stays in the handoff only.
- Full diacritics on every Yoruba word. The type must render the test string cleanly at
  every size: "Ẹ káàbọ̀ sí Ọjà Balógun, Àgbàlá Ọmọde àti Ẹgbẹ́ Ìbílẹ̀. Odún dé! Ẹ ṣeun."
- Indigo carries 60 to 70 percent of visual weight. Gold is for actions and celebration
  only, one gold primary action per screen view, never body text on light. Terracotta warms
  kickers and festival moments. Green stays inside Cultural Collective content.
- Pattern is texture, never costume: àdìrẹ dot fields, aṣọ òkè stripes, ayo dot rows, all
  low opacity. Never kente, never Adinkra.
- The elder test: WCAG AA, 17px minimum body, 44px minimum touch targets.
- No em dashes anywhere (UI copy, code comments, docs). No emoji. Glyphs are limited to
  • → ✓ ×. Sentence case for headings and buttons; kickers and path chips are the only
  uppercase text.
- Success on every owned form opens with "Ẹ ṣé! ✓" then a plain sentence saying what
  happens next. Errors are sentences naming the field, never colour alone, and never clear
  what was typed. Every form shows a human fallback beside it.
- Nothing opens on load: no entry pop-up, no scroll-triggered newsletter, no exit intent.
  The URL-driven exceptions are `#give`, `#join`, `#tickets` and a photo address (`?photo=<key>`
  on an album page opens the Lightbox on that photograph, ADR 0037).
- Type: Source Serif 4 (headings 600 and 700), Source Sans 3 (body 400, 600, 700), fallback
  through Noto Serif and Noto Sans, then Georgia and system-ui. Hero 44 to 64px, H2 32 to 40,
  H3 20 to 24, body 17 to 18, kicker 12px uppercase 0.15em tracking bold. Line-height 1.15
  headings, 1.6 body.
- Spacing on an 8px grid, section padding 72 to 96px desktop and 48px mobile, content
  width 1100px.

## Working rules

- Components: a new visual treatment goes into `@oy/ui` first, with a story; pages arrange
  library parts and own no component styling. Colours come from `@oy/tokens` only.
- Content: never invent content (no dates, prices, figures, names, quotes). Empty renders
  Pending, and every required-for-launch field is registered in `packages/content/src/pending.ts`.
  A row marked `parked` there is asked for by nobody: the page leaves its block out while it is empty
  (ADR 0058).
  Use the Sanity MCP for content and the schema for shape; an album's photographs in bulk go through
  `bun run import-album`, which saves a draft for the owner to publish.
- Storybook: `.astro` components only. If the framework blocks a component, stop and ask
  the owner before any pivot. Same for anything in `docs/design/AGENT-DOCS.md` section 8.
- Conflicts: `oy-components.css` beats `_ds/`; the Build Brief's polish passes beat the
  wireframes; the handoff beats the design system readme. Say which you followed.
- Sessions: review the diff with the `review` skill (`.agents/skills/review`, which reads
  `.agents/adapter.md`) before every commit; conventional commit messages. A session's report
  goes in its pull request body, not in a committed handoff or report file.
- No em dashes anywhere in this repo: prose, comments, UI copy, commit messages.

## Merging

Every merge into `main` is a production deploy: Vercel serves www.omoyorubasocal.org from it, and
there is no integration branch. `.agents/merge-policy.json` sorts a change into a tier by the paths
it touches (the highest tier any path reaches wins) and names the proof each tier needs:

| Tier | What | Proof, recorded under Verification in the pull request body | Who merges |
| --- | --- | --- | --- |
| Critical | enquiry and form handling (actions, the form bridge and components, the enquiry and subscriber schema, the Studio's enquiry inputs and roles), the dataset and every content script, Sanity and Vercel config, CSP and caching, the link and Zeffy guards, dependencies and toolchain, the git guard, `scripts/` and CI | `bun run check`, `bun run build` and `bun e2e` (CI green on the head), and an adversarial review by a fresh agent with its findings addressed | afo |
| Sensitive | the content model, queries, routes, the Pending registry, agent config, test configs | `bun run check` and an adversarial review by a fresh agent with its findings addressed | the agent, on that proof |
| Routine | everything else | the targeted check (`bunx vitest related --run <path>`, or the narrowest command that exercises the change) and CI green | the agent, on that proof |

A fresh agent is one briefed with the diff and the tier's risks, not the author's conclusions.
Nothing auto-merges, and agents never use `gh pr merge --auto`. Merge with the reviewed head as the expected head, `gh pr merge <n> --squash --match-head-commit
<sha>`, and stop if the head has moved. No Merge Gate check enforces this; the pull request body
is the record.

## Rules and their enforcers

| Rule | Enforcer |
| --- | --- |
| No em dashes in prose, code, copy or commits | lint: `packages/lint` em dash check (pre-commit, `bun run lint`, CI); commit-msg hook and CI's Commit messages job |
| Full diacritics on every Yoruba word | lint: the Yoruba diacritics check; Studio validation and the content-lint Function for editors |
| Colours come from `@oy/tokens` only | lint: the colour literal check |
| Conventional commit subjects | hook: commit-msg; CI: `scripts/check-commits.sh` |
| `bun run test` and `bun run build`, never `bun test` or `bun build` | guard: `.agents/policy.json` (machine guards, local sessions only) |
| `docs/design` is a read-only reference | guard: `.agents/policy.json` (local sessions only); review |
| `sanity.types.ts` is generated, never edited | guard: `.agents/policy.json` (local sessions only); CI: TypeGen drift |
| No destructive git (forced push, hard reset, clean, branch deletion, whole-tree checkout or restore) | hook: `.claude/hooks/block-dangerous-git.sh` for Claude Code and Codex, a seatbelt that a script or variable can still get past; test: `scripts/tests/git-guard.test.sh` in CI |
| Enquiries only ever in a private dataset | build: `scripts/check-dataset-private.mjs` in every Vercel build and wizard stage 3; test: `scripts/tests/dataset-guard.test.sh` in CI |
| Every required-for-launch field is in the Pending registry | test: `packages/content/src/pending.test.ts` |
| Every content type has a Presentation location | test: `packages/content/src/studio/presentation.test.ts` |
| Node and Bun pins agree, and Vercel builds through the pinned Bun | `scripts/check-toolchain-pins.sh` in `bun run check` |
| WCAG AA on every page | CI: Playwright and axe |
| Scripts Astro leaves inline (`is:inline`, `define:vars`, any attribute but `type="module"`) never grow or gain a type error, a shrink is locked into the baseline in the same change, and no package source under `src` gains a zero-delay timer (ADR 0018 asks to keep inline scripts small) | check: `scripts/check-inline-scripts.mjs` against `scripts/data/inline-scripts-baseline.json`, in `bun run check` |
| GROQ, `@sanity/client` (its subpaths included) and `sanity:client` stay in `@oy/content` and the web loaders (`lib/sanity`, `lib/forms/site-deps.ts`, `pages/api/preview`), in `.ts` and `.astro` frontmatter; a bundled `<script>` in an `.astro` file is not linted | lint: Biome `noRestrictedImports`; test: `packages/lint/src/import-boundaries.test.ts` |
| The agent kit's contract (this file, `.agents/`, skills, hooks, PR template, CODEOWNERS) | CI: Agents Doctor, which checks their shape only |
| The merge policy agrees with CODEOWNERS, the CI jobs and the tree | test: `scripts/tests/merge-policy.test.sh` in CI |
| Proof by tier before a merge | review: the pull request body (Merging, above) |
| Never invent content; the design rules in "Rules that lint cannot catch" | review |

## Agent skills

### Shared engineering guidance

Use the personal `pragmatic-programming` skill for coding work and
`domain-driven-design` when changing domain meaning, behavior, identity, lifecycle,
consistency, or integration contracts. If not discovered, read the relevant
`~/.agents/skills/<skill-name>/SKILL.md` when available. On an environment without
these personal skills, follow this repository's guidance and report the missing
shared guidance; do not install or duplicate it automatically. Load only relevant
references. Existing repository rules and explicit user decisions govern the work.

Apply these methods through [Domain docs](docs/agents/domain.md) and the existing
`oy-content-model`, `oy-component`, and `oy-page` skills. Keep definitions, content
ownership, generation, and validation in their current authorities. Use the Commands
and Working rules above for applicable checks and session completion; report the
changed behavior and actual proof without inventing a new gate for routine edits.

### Issue tracker

The repository is the tracker: the open review and wayfinder tickets live under `docs/tickets/`,
labels bug, content, design, infra, later. Nothing for this site goes to Linear (afo, 21 November
2026). Add no new effort folders, plans or handoffs; a session's report goes in its pull request
body. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `CONTEXT.md` at the root and `docs/adr/`. See `docs/agents/domain.md`.

## Pointers

- `.claude/skills/` (`.agents/skills` links to it): this repo's skills `oy-design-system`,
  `oy-component`, `oy-page`, `oy-content-model`, `oy-content-ops`, `oy-voice`,
  `verify-omo-yoruba` (with its feature map of the eight flows; model-invoked) and `oy-release`
  (user-invoked), plus the kit's `review`, `debug`, `plan`, `ship-change` and
  `research`, copied from dev-surfaces `agents/kit/skills`, which read `.agents/adapter.md`.
- `.agents/merge-policy.json`: tiers, required checks, merge method. `.agents/policy.json`:
  command and path rules for the shared guards.

- `CONTEXT.md`: vocabulary. `docs/adr/`: decisions. `docs/plans/wayfinder.md`: the map
  and the owner's open decisions. `docs/research/`: verified library facts.
- `docs/design/`: the handoff. `README.md` there is the brief; `PROMPTS.md` has one prompt
  per phase and the stall rules.
- `docs/runbook.md`: env vars, deploy, preview, webhook, rollback, purge, CSP.
- `docs/content-ops.md`: editor guide (Phase 10).
