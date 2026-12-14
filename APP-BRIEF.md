# App brief: Relay

Web app built for AWS's "Amplify Your Ideas" hackathon
(builder.aws.com/build/hackathons/f6996585-e410-3e91-911c-cffaf779e7ae,
submissions due 2027-01-15). Onboarded under the
[emi framework](~/Documents/personal/emi/FRAMEWORK.md) — this brief is
Layer 4 (per-app); Layers 0–3 are the shared defaults.

## Positioning

When a developer goes on leave unexpectedly — parental leave, a
hospital stay, any absence they couldn't prepare for — Relay turns
their own commits, PRs, and review comments into a per-person assistant
teammates can ask about their recent work and decisions, instead of
leaving the team to guess, wait, or interrupt them. The reverse also
holds: someone returning from leave can ask what the team's been doing
while they were out, aggregated across their teammates' own assistants.

Deliberately narrower than a general workplace-search tool (Glean,
Notion AI, Copilot already do "ask about your tools" broadly): this is
scoped to the absence/handoff moment specifically, and only to what a
person actually did themselves — never a general project/Confluence
reader.

## Layer 1 — Shape

Decomposed via the `roadmap` skill into 9 tasks (see `ROADMAP.md`) —
too many independently-shippable deliverables for one topology decision
to cover. Each task got its own fresh `shape` call:

- **amplify-foundation, demo-content-seed, ui-preview, ui-prototype,
  live-wiring** → `prompt_chaining` — each is a fixed, known sequence
  of steps.
- **github-ingestion, team-aggregation, submission-artifacts** →
  `parallelization` — independent concurrent subtasks (per-data-type
  fetch; per-person query; video/article/README/tag) merged or
  produced concurrently; rejected `orchestrator_workers` since each
  subtask set is fully predictable ahead of time, not open-ended.
  (`submission-artifacts` was first recorded as `prompt_chaining`;
  corrected after an independent review found its three — now six —
  deliverables don't actually depend on each other, only on
  `live-wiring`, which is exactly `prompt_chaining`'s own "avoid when"
  case.)
- **assistant-engine** → `autonomous_agent`, not `augmented_call` as
  first recorded. Corrected after an independent review: a Bedrock
  agent calling `get_commit`/`get_pr`/`get_issue` tools is a
  ReAct-style loop (reason → call a tool → see output → decide whether
  to call another), and the number of tool calls a question needs
  isn't knowable ahead of time ("what did PR #4 say" needs one call,
  "summarize the last 2 months" needs many) — exactly `autonomous_agent`'s
  definition (open-ended step count, tool output as ground-truth
  feedback at each step), not one well-prompted call. It's a *bounded*
  autonomous agent — a hard max-tool-calls-per-question cap (see
  `ROADMAP.md`'s `assistant-engine` ac3) is what keeps a pathological
  question's cost/latency in check, not the token cap alone.

Two tasks deliberately sit outside the backend dependency chain, and
outside Amplify entirely, so the judge-facing web app gets built and
pressure-tested before backend wiring — and before paying any
deploy-cycle cost — not after: **`ui-preview`** has zero dependencies
at all — pure fake/placeholder data, validated locally, to visualize
the UX before anything else exists. **`ui-prototype`** then rebuilds
`ui-preview`'s validated direction against `demo-content-seed`'s real
persona content as richer mock data, still validated locally (no
Amplify deploy, no dependency on `amplify-foundation`,
`github-ingestion`, or `assistant-engine`) — a live deploy here would
only re-test a pipeline `amplify-foundation` already proves, at the
cost of slowing down the fastest-iteration part of the build.
`live-wiring` is the task where the fully wired app (real backend +
real UI) first goes live on Amplify, reusing `amplify-foundation`'s
already-proven pipeline, and stays live from there through submission
and judging.

Historical record only — any future request on this app gets its own
fresh `shape` evaluation, same as every other app here.

## Layer 2 — Verification anchor(s)

- **Technical anchor**: automated tests for ingestion
  normalization/idempotency and the assistant's tool-calling logic;
  Amplify build + deploy actually succeeding at a live URL.
- **Design/guideline anchor** — Relay's own web-adapted version of
  `ui-review`, defined concretely in `CLAUDE.md` before any UI was
  built, not left as a vague gap: almost all of `design/principles.md`
  applies unchanged (contrast computation, color-token/verdict system,
  spacing grid, concentric radius, redundant-affordance,
  usability/required-state heuristics); a handful of iOS-specific items
  (touch-target citation, Dynamic Type, SF Symbols, native fonts,
  NavigationStack/TabView) get a direct web equivalent, and the
  screenshot-capture procedure swaps Simulator/XCUITest for Playwright.
  This is a local adaptation for Relay specifically, not a change to
  the shared `ui-review` skill — promote it into a real shared variant
  only if a second web app needs the same adaptation (same
  don't-build-ahead-of-a-real-second-case rule `design/families.md`
  already uses).
- **`security-review`**: promoted from this framework's usual
  on-demand status to a mandatory pre-submission gate — Relay is this
  portfolio's first app with a real network/auth surface (GitHub OAuth
  tokens, Bedrock calls, Amplify Auth), exactly the case the framework's
  existing default already flags for the extra injection/auth/transport
  checks.
- **`accessibility-review`** (web-adapted, see `CLAUDE.md`): also
  promoted to a mandatory pre-submission gate, alongside
  `security-review` — an independent review found this wasn't just a
  missing line item but an entire missing anchor category: a
  streaming-chat web app has real assistive-tech surface (ARIA
  live-regions for new assistant messages, keyboard-focus management,
  semantic roles for the persona switcher) that a UI-only review
  doesn't check.

## Layer 3 — Escalation gates

| Action | Gate rule | Idempotent? |
|---|---|---|
| Ingesting a person's GitHub activity | Always-gated: never runs until that specific person's own opt-in/consent toggle is set | Yes — the ingestion job itself |
| Answering a question that would require content outside the asking context (another person's unshared data, or a project-wide question not tied to one person) | Always-gated: assistant declines/flags rather than answering | n/a |
| Rotating/revoking a connected source's API token | Always confirm first | No — credential change, not safely replayable |

## Acceptance criteria

`ROADMAP.md` is the authoritative per-task source (status/verification
tracked there). Summary:

- A teammate can ask Alex's assistant grounded questions about her own
  GitHub activity and get answers citing real ingested commits/PRs/issues.
- A returning teammate can ask "what's the team working on" and get an
  answer that reasons across the 3 seeded personas' individual
  assistants (e.g. one persona's PR blocked on another's review) —
  never from a shared project-wide store.
- Ingestion for any person requires that person's own consent first,
  shown as a real, visible toggle in the UI, not only a backend flag.
- The app is live on Amplify (free tier), built via AWS Agent Toolkit's
  Amplify skill with proof captured, reachable for the entire judging
  window (through ~2027-02-22).
- The submission repo is public with an OSI-approved open-source
  license, and has a README that lets someone else actually run it.
- An AWS Budget alarm throttles/disables the Bedrock path rather than
  letting spend run unbounded across the ~10-week judging window.
- Submission artifacts complete: demo video (<3 min, independently
  confirmed as genuinely live, not staged), 500+ word article covering
  all six required points with its aha-moment centered on Relay's
  federated-agents mechanism, README, `#workplace-efficiency` tag.

## Deviations from Layers 1–3

- Design/guideline anchor is a local, Relay-specific web adaptation of
  `ui-review` (see `CLAUDE.md`) rather than the iOS-specific
  `ui-review`/`design-tournament`/HIG-reference skills as-is — first
  app in this portfolio that isn't native iOS.
- `security-review` promoted from on-demand to mandatory pre-submission,
  since this is the first app here with a real network/auth surface.
- Demo/seed data for the 3 personas lives in a repo **separate** from
  Relay's own submission repo, by deliberate decision, so the submitted
  GitHub link isn't conflated with the sample data the app analyzes.
- `ui-preview` (zero dependencies, placeholder data) and `ui-prototype`
  (real seeded mock data, live on Amplify) are both built and
  design-reviewed with **no dependency on the real backend**
  (`github-ingestion`/`assistant-engine`), so the judge-facing web
  app's UX gets validated before backend wiring, not after —
  `live-wiring` connects it to the real backend afterward.
- Jira/Confluence/Slack **ingestion**, part of the original idea, is
  deliberately deferred past this month's build — named as future work
  in the article, not built for submission — to keep the 1-month scope
  to one fully-working vertical slice (GitHub/GitLab) plus the
  assistant/UI/demo layers around it. Lightweight **companion seed
  content** for those three tools *is* being authored now (alongside
  `demo-content-seed`, via the builder's own admin API tokens, not a
  built integration), to keep that stretch goal cheap to pick up later
  without committing to it.

## Known schedule risks

Named explicitly after an independent review, not fixed by adding a
task — these are execution-discipline risks, not missing criteria:

- **`demo-content-seed`'s month-2 "genuinely real-time commits" ac2
  is an ongoing discipline, not a single checkpoint.** It competes for
  attention against higher-salience backend work for 4+ weeks; the
  realistic failure mode is a rushed burst of commits in the final
  days that reads as obviously backdated-adjacent, undermining the
  authenticity the criterion exists to protect. Worth a standing
  weekly reminder, not just a roadmap line.
- **`live-wiring` is the first point ingestion, the agentic assistant,
  team-aggregation, and the real UI all meet under real latency and
  real tool-call failures** — every prior task only validated its own
  piece in isolation. Integration tasks like this reliably overrun
  (partial tool results, timeout handling, consent-gate edge cases
  surfacing only once pieces combine); the Week 4 buffer already
  planned should be treated as absorbing *this* risk specifically, not
  generic slack.

## Open questions

- Exact Bedrock model / Agent Toolkit configuration — decided during
  `amplify-foundation`/`assistant-engine`, not promised here.
- Whether any of Jira/Confluence/Slack get attempted at all if time
  remains after the 9 planned tasks are solid — an explicit stretch
  goal, not a commitment.
- Alex's exact in-story "leave start date."
- Final article/video content, written once the working app exists.
