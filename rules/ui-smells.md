## Building UI: avoid LLM UI smells

Before building or changing any user-facing UI in any project (web pages, app or mobile screens,
components, styling, or UI copy), read `~/.claude/docs/LLM_UI_SMELLS.md` and follow it. Skip it
for work with no user-facing UI.

The short version, so it holds even mid-task:

- Every flourish (animation, gradient, border, badge) must communicate state or hierarchy. If
  it only makes the screen look less plain, cut it.
- No decorative monospace "eyebrow" labels, section numbers, or `//` furniture above headings.
- No badges or pulsing dots for normal, permanent states. Badges are for exceptional or
  in-flight states.
- UI copy is about the user's task. Never surface the tech stack, architecture, internal field
  names, or anything from the prompt or brief.
- Plain, literal copy. No "Elevate / Supercharge / Unleash / Seamless" marketing voice, and no
  hint text that repeats the button beside it.
- No default indigo/violet gradients or aurora blobs, and no cream-paper + editorial-serif +
  terracotta "tasteful" default either. Use the project's design system, or pick a palette
  that fits the product.
- Structure with whitespace and type, not cards inside cards.
- No emoji in headings, buttons, or navigation. Use one consistent icon set, and only where an
  icon adds clarity.

Before calling UI work done, run the checklist in section 4 of the guide against what was built.
A project's own design system or brand guidelines take precedence where they conflict.

Other config dirs (`~/.claude-<name>`) pick this rule up through a symlink:
`ln -s ../../.claude/rules/ui-smells.md ~/.claude-<name>/rules/ui-smells.md`.
