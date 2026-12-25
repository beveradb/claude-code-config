---
name: ux
description: Orchestrate the installed UI/UX tooling (Impeccable, Vercel web-design-guidelines, frontend-design, browser/device tools) to review and improve a project's web or mobile UI so it is intuitive, uncluttered, accessible and beautiful. Use when the user types /ux, asks to "make the UI good", "review/audit/critique the UX", "clean up this interface", "polish the design", or when starting UI-heavy work on a project and they want design quality handled properly rather than steered by hand.
argument-hint: "[audit | build <feature> | polish <target> | setup | <free-text target or goal>]"
user-invocable: true
---

# /ux: use the UI/UX toolkit properly on this project

The user builds lots of web and mobile UIs with Claude. Left alone, the result is "decent" and they end
up hand-steering hierarchy, clutter, accessibility and polish. This skill tells you which specialist
tools are installed, when each one fits, and how to run them so **you** catch those problems first.

Arguments: `$ARGUMENTS`. With no arguments, run **Audit & improve** (below) on the project's main UI.

## The toolkit

| Tool | Invoke | Use it for |
|---|---|---|
| **Impeccable** (primary, plugin `impeccable@impeccable`) | Skill `impeccable:impeccable` with args `"<command> <target>"` (the user may type `/impeccable <command> <target>`) | Almost everything design-related: context setup, critique, audit, targeted fixes, new UI. Web **and** native iOS/Android. |
| **web-design-guidelines** (Vercel, user skill) | Skill `web-design-guidelines` with a file/glob | Fast, terse `file:line` compliance pass on **web** code (focus states, labels, touch targets, forms, motion prefs, i18n, perf hygiene). Complements Impeccable's judgement with a precise checklist. Not for native apps. |
| **frontend-design** (Anthropic plugin) | Skill `frontend-design:frontend-design` | Fallback aesthetic guidance only if Impeccable is unavailable. Impeccable is a superset; don't load both for the same task. |
| **Impeccable detector** | `"<impeccable skill dir>/scripts/impeccable" detect --json <path-or-url>` | Deterministic 60+ rule scan (AI-slop tells, contrast, tiny text, skipped headings, cramped padding). Point at a **running dev URL** for rendered checks, not just source. Also usable in CI (`--sarif`). |
| **Browser** | `playwright-*` MCP (Firefox = logged-out, Chrome = signed-in), `chrome-devtools` MCP (`lighthouse_audit`, `emulate`, `take_screenshot`) | Look at the real rendered UI at phone (390x844) and desktop widths, light/dark, keyboard-only. Lighthouse for a11y/perf numbers. |
| **Android device** | `phone-adb` skill, then `adb exec-out screencap -p` | Screenshots/interaction on the user's Android phone for React Native / Expo / native Android. |

Impeccable's command vocabulary (pass as the first word of its args):
- **Set up:** `init` (writes PRODUCT.md: users, purpose, constraints), `document` (writes DESIGN.md from existing code), `extract` (pull repeated patterns into the design system), `shape` (plan UX before coding a feature).
- **Evaluate:** `critique` (scored UX review: Nielsen heuristics, cognitive load, personas, runs two isolated subagents + detector) and `audit` (technical: a11y, perf, theming, responsive; P0–P3).
- **Fix one dimension:** `distill` (declutter, the usual fix for "too busy"), `layout` (spacing/rhythm), `typeset` (type hierarchy), `clarify` (copy/labels), `quieter` / `bolder`, `colorize`, `adapt` (screen sizes/devices), `onboard` (first-run, empty states), `harden` (errors, edge cases, overflow, i18n), `optimize` (loading/render perf), `animate` / `delight` (only when asked or clearly missing).
- **Finish:** `polish` (final pass before shipping).
- **Iterate live:** `live` / `generate` (variants in the running app). Only if the user asks; `live` can spawn a CLI agent with permissions bypassed unless `IMPECCABLE_LIVE_COPY_AGENT=chat` is set, so set that.

## Ground rules

- **Narrow targets beat whole apps.** Run critique/fixes per surface or flow ("the onboarding flow", `src/pages/Settings.tsx`), not "the whole site" at once.
- **Look at it rendered.** Start the dev server (in the background, note how to stop it) and screenshot before and after. Don't judge layout from source alone. Stop servers you started when done.
- **Respect the existing brand.** Refinement preserves identity, copy and behaviour. Don't redesign the visual world, change factual copy, or add features unless asked.
- **Accessibility is not optional.** WCAG 2.2 AA is the floor: contrast, focus visibility, labels, keyboard paths, touch targets ≥ 44px, reduced motion.
- **Keep the repo workflow.** Code changes follow the normal rules (worktree via `/start`, tests, `/coderabbit`, `/pr`). Don't commit on main.
- **Commit the context files.** `PRODUCT.md`, `DESIGN.md`, and the shared `.impeccable/` files (`config.json`, `design.json`, `surfaces/*.md`, `critique/ignore.md`) belong in the repo. Add Impeccable's ignore block to `.gitignore` for the rest (see its README / `init`).

## Workflows

### 0. First, orient (every run)
1. Identify the platform (web framework, React Native/Expo, SwiftUI, Android) and the main user-facing surfaces/flows. Skip quietly if the project has no UI and say so.
2. Check for `PRODUCT.md` / `DESIGN.md`. If they're missing, run `impeccable init` (it asks only what it can't infer) and, for an existing UI, `impeccable document`. This is what makes every later recommendation specific to this product instead of generic.
3. Get it running and viewable (dev URL, simulator, or phone via `phone-adb`).

### Audit & improve (default)
1. **Pick 1–3 surfaces** that matter most (primary task flow first). Confirm the list with the user if it's not obvious.
2. For each surface: `impeccable critique <surface>` (UX judgement), then `impeccable audit <surface>` (technical). On web, also run `web-design-guidelines` on that surface's files.
3. **Synthesize one prioritized list** across all three sources: deduplicate, rank by user impact (blocks task > causes struggle > cosmetic), and say which command fixes each. Present it briefly. The user decides scope unless they already said "just fix it".
4. **Fix** with the matching steer/finish commands (typically `distill` → `layout`/`typeset` → `clarify` → `harden` → `adapt`), one surface at a time.
5. **Verify:** re-screenshot at phone + desktop, re-run `detect` on the dev URL, and `polish` as the last pass. Report before/after.

### `build <feature>`: new UI
`impeccable shape <feature>` to plan the UX first, then build via the Impeccable skill (plain build request), then `audit` + `web-design-guidelines` before calling it done. The Impeccable hook will also flag issues after each edit; act on them, don't ignore them.

### `polish <target>`: pre-ship pass
`impeccable polish <target>`, then `harden` if errors/empty/loading states are thin, then `web-design-guidelines` on web.

### `setup`: make future sessions do this automatically
Ensure PRODUCT.md / DESIGN.md exist (workflow 0), then **with the user's OK** add this to the project's `CLAUDE.md` (adjust the platform line):

```markdown
## UI/UX quality
This project's UI is held to a high bar: intuitive, uncluttered, accessible (WCAG 2.2 AA), beautiful.
- Product and design context: PRODUCT.md, DESIGN.md. Read before UI work; keep DESIGN.md current.
- For any UI change, use the `impeccable:impeccable` skill (shape before new features, audit/critique after, polish before shipping) and run `web-design-guidelines` on changed web UI files.
- Verify visually at phone (390x844) and desktop widths before calling UI work done. `/ux` runs the full review.
```

## Reporting
Keep it short: surfaces reviewed, the top issues (what, why it hurts users, fixed or not), screenshots before/after where you took them, and what's left for the user to decide. Say plainly if a tool failed or a step was skipped (e.g. detector unavailable, couldn't run the app).

## If a tool is missing
These tools are installed per Claude config dir. If `impeccable:impeccable` or `web-design-guidelines` isn't in your skill list, say so and point the user to the install steps rather than silently skipping:
- Impeccable: `claude plugin marketplace add pbakaus/impeccable && claude plugin install impeccable@impeccable --scope user` (prefix with `CLAUDE_CONFIG_DIR=<dir>` for a non-default config dir), then start a new session.
- web-design-guidelines: vendored in this repo at `skills/web-design-guidelines` (symlink it into the config dir's `skills/`).
