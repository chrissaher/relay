# Working in this repo

Relay is a web app (AWS Amplify) built for AWS's "Amplify Your Ideas"
hackathon. See `APP-BRIEF.md` for full scope/positioning and
`ROADMAP.md` for the task breakdown, status, and acceptance criteria —
read `ROADMAP.md` first in any new session, it's the durable record of
what's already decided/verified, not something to re-derive from
conversation memory.

Read `~/Documents/personal/emi/FRAMEWORK.md` (Layers 0–3, shared
defaults) before proposing anything that deviates from this brief.

## Hackathon constraints (hard requirements, not design choices)

- Must stay **live on AWS Amplify (free tier)**, publicly reachable,
  through the entire judging window (submission 2027-01-15 through
  winners announced ~2027-02-22). An app that isn't live doesn't move
  on to judging — no exceptions for "it worked when we recorded the
  video."
- Must show proof that **AWS Agent Toolkit's Amplify skill** was
  installed and used to build it — capture this early (week 1), not at
  the end.
- The repo must be **public with an approved OSI open-source license**
  (e.g. MIT/Apache-2.0) — verified directly against the hackathon's own
  Terms, not assumed. Add the license at repo creation (`amplify-foundation`),
  not after history is already public.
- Submission needs: GitHub repo + README (one that actually lets
  someone else run the code), a demo video under 3 minutes, a 500+
  word article (6 required points — see `APP-BRIEF.md`), and exactly
  one category tag (`#workplace-efficiency`).
- **Request Bedrock model access in week 1**, regardless of when
  `assistant-engine` itself starts — approval can require console
  review or a support ticket with multi-day turnaround on a fresh
  account, and this is easy to discover too late since it's not
  blocking until deep into the task chain.
- Judged 25/25/25/25 on technical innovation, craft/execution,
  usefulness/impact, creativity/storytelling.

## Design/guideline anchor — Relay's web-adapted `ui-review`

Defined here before any UI was built, per direct discussion — these
skills need to be set *before* implementation, not patched in after.
This is a local adaptation for Relay specifically, not a change to the
shared `ui-review` skill (that stays iOS-scoped until a second web app
in this portfolio needs the same adaptation — don't build ahead of a
real second case).

**Keep from `~/Documents/personal/emi/design/principles.md` unchanged**
— all of it applies to a web app as-is: contrast computed via
`dataviz`'s `validate_palette.js` `contrast()` function (WCAG AA, both
appearances), semantic color tokens with light/dark pairs, the
good/warn/destructive verdict system, one meaning per color, identity
never color alone, default role mapping, spacing grid (4/8pt),
concentric corner radius, redundant-affordance check, avoiding
templated-AI-slop defaults, and the usability heuristics (visibility of
system status, user control, consistency, error prevention, recognition
over recall, minimalism, required-state coverage, platform-convention
completeness, visually-signal-interactivity, sparse-list-intentionality).

**Direct web substitutions** for the handful of iOS-specific items:

| iOS version (`principles.md`) | Relay's web equivalent |
|---|---|
| 44×44pt touch targets (Apple HIG) | WCAG 2.5.5 — min 44×44 CSS px tappable area |
| Dynamic Type (`Font` text styles) | Responsive, rem-based type scale; respects browser text-size/zoom; no fixed-px body text |
| SF Symbols over custom icons | One consistent icon set used throughout (don't mix icon libraries) |
| Native system fonts | System font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, ...`) unless a brand reason justifies a webfont |
| `NavigationStack`/`TabView` as the base | Standard web nav conventions: clear primary nav, correct browser-back behavior, meaningful/shareable URLs (a persona's chat view should be deep-linkable) |
| Reduce Motion / Increase Contrast | `prefers-reduced-motion` / `prefers-contrast` media queries, same obligation |

**Relay-specific platform-convention-completeness examples** (the
heuristic that catches a missing *expected* feature nothing explicit
required): message list auto-scrolls to the latest message; Enter to
send, Shift+Enter for a newline; a visible "thinking" state while the
assistant is working, not a frozen UI; copy-to-clipboard on an answer;
the persona switcher/team-view toggle is always reachable, never
buried.

**Procedure substitution** for `ui-review`'s own steps: replace
XCUITest/Simulator sitemap screenshots with a committed Playwright
script walking every reachable route/state (each persona's chat view,
the team view, loading/empty/error states) at mobile + desktop widths,
both color schemes via `prefers-color-scheme` emulation. Same dispatch
of a fresh, non-implementing subagent reviewer, handed this checklist
(not just a doc path) plus `ROADMAP.md`'s task-specific acceptance
criteria; same `ship`/`do_not_ship` + P0–P3 output; same re-run-with-a-
new-reviewer-until-ship discipline.

## Accessibility anchor — Relay's web-adapted `accessibility-review`

Added after an independent review found the earlier design-anchor
adaptation covered `ui-review` but silently dropped `accessibility-review`
entirely — not a missing line item, a missing anchor category. Promoted
to mandatory pre-submission alongside `security-review` (see
`APP-BRIEF.md` Layer 2): a streaming-chat web app has real assistive-tech
surface that a visual-only review doesn't check.

- **ARIA live regions** on the chat message list — a new assistant
  message arriving must be announced to a screen-reader user, not just
  appended silently to the DOM.
- **Keyboard-only operability, no focus traps** — persona switching,
  sending a question, and opening the team view must all be reachable
  and usable without a mouse; focus must move sensibly after each
  action (e.g. into the new message, not lost to `<body>`).
- **Semantic roles**, not just visual styling — the persona switcher
  gets an actual `tablist`/`radiogroup`-equivalent role (whichever
  fits its real interaction model), not a `<div>` styled to look like
  tabs.
- **The "thinking" state is itself announced** — a screen-reader user
  needs to know the assistant is working, the same way a sighted user
  sees the visible thinking indicator (`design/principles.md`'s
  "visibility of system status," applied to assistive tech
  specifically, not just sighted users).

Same fresh-subagent, no-self-grading discipline as every other anchor
in this framework — a reviewer who actually walks the page with a
screen reader / keyboard only, not one who greps for `aria-*` attributes
in the source.

## Demo data

"Alex" (the seeded persona whose work the app analyzes) lives in a
**separate repo**, not this one. Don't ingest or reference this repo's
own commit history as demo content — see `APP-BRIEF.md`'s Deviations
section for why.

## Layer 0/1 for future requests

Any new request on this app is Type B under `intake` — fresh `shape`
decision every time, not inherited from `ROADMAP.md`'s initial per-task
choices.
