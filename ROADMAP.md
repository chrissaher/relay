# Roadmap: Relay

## amplify-foundation: Amplify Gen2 backend scaffold + live deploy

status: in_progress
depends_on: []
shape: prompt_chaining
acceptance_criteria:
  - id: ac1
    check: AWS Amplify Gen2 backend (Auth, Data, Functions) scaffolded using AWS Agent Toolkit's Amplify skill, with evidence (transcript/log) captured proving the skill was installed and actually used — required submission proof.
    independent: false
    mandatory: true
  - id: ac2
    check: A minimal page, built with whatever frontend framework/build tooling Relay will use throughout (not a disconnected placeholder stack), is deployed live on Amplify hosting (free tier) at a publicly reachable URL — this is what retires Amplify's deployment-pipeline risk for real, once, rather than deferring a framework-specific surprise to a later task.
    independent: false
    mandatory: true
  - id: ac3
    check: The live deployment survives a cold rebuild/redeploy without manual intervention — a fresh subagent confirms by triggering a redeploy and reloading the URL.
    independent: false
    mandatory: true
  - id: ac4
    check: The submission repo is public with an approved OSI open-source license (e.g. MIT or Apache-2.0) added at repo creation — the hackathon's own Terms require this explicitly, and relicensing after history is already public is worse than doing it at creation.
    independent: false
    mandatory: true
  - id: ac5
    check: Bedrock model access for whichever model(s) assistant-engine will use is requested/confirmed in week 1, regardless of when assistant-engine itself starts — approval can need console review or a support ticket with multi-day turnaround on a fresh account, and discovering this blocking deep into the task chain would silently eat schedule slack.
    independent: false
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## demo-content-seed: 3-persona demo-content repo + companion Jira/Confluence/Slack seed content

status: pending
depends_on: []
shape: prompt_chaining
acceptance_criteria:
  - id: ac1
    check: A dedicated demo-content repo, separate from Relay's own submission repo, contains 3 personas (Alex + 2 teammates) sharing at least one common repo, with backdated (GIT_AUTHOR_DATE/GIT_COMMITTER_DATE) month-1 history including genuine cross-interaction (at least one persona reviewing/approving another's PR).
    independent: true
    mandatory: true
  - id: ac2
    check: A second month of genuinely real-time commits/PRs/issues (including further cross-persona review activity) is added to the same demo-content repo as Relay itself is being built, rather than further backdating.
    independent: false
    mandatory: true
  - id: ac3
    check: A concrete in-story "leave start date" is documented for Alex specifically, marking where her ingestible activity ends; the other two personas remain active throughout, so the team-aggregation/returning-from-leave story stays coherent.
    independent: false
    mandatory: true
  - id: ac4
    check: Content is varied and decision-bearing enough to support at least 5 realistic demo questions, including at least one cross-person question (e.g. "who reviewed Alex's PR #X and what did they say").
    independent: true
    mandatory: true
  - id: ac5
    check: Lightweight companion content for the same personas/timeframe is seeded directly into a real Jira site, Confluence space, and Slack workspace the builder owns, via admin/personal API tokens — not a built ingestion feature. Scoped modestly (a handful of tickets/pages/messages per persona). Exists to keep a future ingestion stretch goal cheap and to give the article/video optional richer material; does not block or gate any other task.
    independent: false
    mandatory: false
  - id: ac6
    check: The demo-content repo's own README states explicitly that its early history uses intentionally backdated commit timestamps to simulate elapsed time for demo purposes, so a judge who clicks through never reads it as deceptive date manipulation.
    independent: false
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## ui-preview: Zero-dependency fake-data UI visualization

status: in_progress
depends_on: []
shape: prompt_chaining
acceptance_criteria:
  - id: ac1
    check: A runnable, visualizable version of the judge-facing web app (persona switcher/chat view, team view) exists using fully hardcoded/placeholder fake data — no dependency on amplify-foundation, demo-content-seed, or any backend/API.
    independent: false
    mandatory: true
  - id: ac2
    check: A fresh subagent pass against Relay's web-adapted design/guideline anchor (CLAUDE.md) finds no P0/P1 findings on the core layout/flow (persona switch, ask-a-question, team view) before ui-prototype begins — a concrete bar, not just "reviewed."
    independent: true
    mandatory: true
  - id: ac3
    check: The per-person consent/opt-in toggle is part of the visualized layout as a real, visible UI element — not only a backend flag — since it's both a craft/execution signal and a demo beat worth showing.
    independent: true
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## ui-prototype: Judge-facing web app, validated locally, against seeded mock data

status: pending
depends_on: [demo-content-seed, ui-preview]
shape: prompt_chaining
acceptance_criteria:
  - id: ac1
    check: ui-preview's validated layout/flow is rebuilt, run locally (dev server, no Amplify deploy needed here), now driven by demo-content-seed's actual persona content as mocked responses instead of placeholder data — still no dependency on the real ingestion/assistant backend or on amplify-foundation.
    independent: true
    mandatory: true
  - id: ac2
    check: Loading, empty, and error states are all designed and demonstrable via the mock layer (per design/principles.md's required-state checklist), not just the happy path.
    independent: true
    mandatory: true
  - id: ac3
    check: Passes Relay's web-adapted design/guideline anchor (CLAUDE.md's checklist) with a ship verdict before live-wiring starts, so UX problems get caught while they're still cheap to fix.
    independent: true
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## github-ingestion: Per-person GitHub ingestion pipeline + consent gate

status: pending
depends_on: [amplify-foundation]
shape: parallelization
acceptance_criteria:
  - id: ac1
    check: Given a GitHub user + repo + time window, the pipeline pulls commits, PR descriptions/review comments, and issues as independent concurrent fetch jobs, normalizing all three into one per-person record in the Amplify data store.
    independent: true
    mandatory: true
  - id: ac2
    check: Ingestion only runs after that specific person's explicit opt-in/consent toggle is set — this is Relay's Layer 3 escalation gate, not an optional setting.
    independent: true
    mandatory: true
  - id: ac3
    check: Re-running ingestion for the same person/window is idempotent — no duplicate records.
    independent: false
    mandatory: true
  - id: ac4
    check: Before this task is marked verified, it's run end-to-end against demo-content-seed's real 3-persona repo (not just a throwaway test repo used during earlier development) — the dependency on demo-content-seed's real content is a verification-time requirement, not a build-blocking one, so both tasks could be built in parallel.
    independent: true
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## assistant-engine: Agentic grounded Q&A per person

status: pending
depends_on: [github-ingestion]
shape: autonomous_agent
acceptance_criteria:
  - id: ac1
    check: Given a person + a natural-language question, the assistant calls tools (e.g. get_commit, get_pr, get_issue) against that person's ingested data and answers grounded in what it actually retrieved, not a static pre-written summary.
    independent: true
    mandatory: true
  - id: ac2
    check: The assistant declines or clearly flags questions outside its scope — a different person's unshared content, or a project-wide question not tied to any one person's own interactions.
    independent: true
    mandatory: true
  - id: ac3
    check: Each question is capped at a hard maximum number of tool calls (named concretely during implementation, not just a token budget) — the per-question tool-call count isn't predictable ahead of time, so this is what actually bounds a pathological question's cost/latency, not the token cap alone.
    independent: false
    mandatory: true
  - id: ac4
    check: An AWS Budget alarm is configured for Bedrock spend specifically, with an action that throttles or disables the Bedrock-calling path rather than only sending a notification — needed because the app must stay live and query-able by anyone (including an AI judging system) for the ~10-week judging window, not just during development.
    independent: false
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## team-aggregation: Cross-person "what's the team working on" view

status: pending
depends_on: [assistant-engine]
shape: parallelization
acceptance_criteria:
  - id: ac1
    check: A query like "what's the team working on" delegates to the 3 seeded personas' own individual assistants (preferably via Bedrock's native multi-agent collaboration — a supervisor agent delegating to per-persona collaborator agents — rather than hand-rolled fan-out code) and reasons over genuine cross-person references in their combined output (e.g. one persona's PR blocked on another's review comment), not just concatenating independent per-person answers. Never reads from a separate project-wide store.
    independent: true
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## live-wiring: Replace ui-prototype's mocks with real backend calls

status: pending
depends_on: [ui-prototype, team-aggregation]
shape: prompt_chaining
acceptance_criteria:
  - id: ac1
    check: ui-prototype's mocked response layer is replaced with real calls to assistant-engine (per-person chat) and team-aggregation (team view), with no UX/behavior regression from the already-shipped prototype.
    independent: true
    mandatory: true
  - id: ac2
    check: A fresh subagent re-confirms Relay's web-adapted design/guideline anchor still holds (ship verdict) once real, less-predictable live responses (real latency, real tool-call failure cases) are wired in, not just the mocked happy path.
    independent: true
    mandatory: true
  - id: ac3
    check: The fully wired app (real backend + real UI) is deployed live on Amplify, reusing amplify-foundation's already-proven pipeline — this is the first time the real (non-mocked) app goes live, and it stays live from here through the end of judging.
    independent: false
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:

## submission-artifacts: Demo video + article + category tag

status: pending
depends_on: [live-wiring]
shape: parallelization
acceptance_criteria:
  - id: ac1
    check: Demo video under 3 minutes, showing the live app answering real questions about Alex and about the team.
    independent: false
    mandatory: true
  - id: ac2
    check: A fresh reviewer who wasn't involved in recording confirms the video genuinely shows the real live app in action, not a staged/scripted-looking recreation.
    independent: true
    mandatory: true
  - id: ac3
    check: Article of at least 500 words covering all six required points (build overview, problem/why it matters, an aha moment, a tip/resource, lessons learned, estimated running cost). The aha-moment section specifically centers on Relay's genuinely distinctive mechanism — federated per-person agents queried concurrently, never a shared project-wide index — rather than a generic "we built a RAG chatbot" framing, since this is the strongest technical-innovation hook in the brief and the article is where that criterion actually gets scored.
    independent: true
    mandatory: true
  - id: ac4
    check: A README (distinct from the demo-content repo's own README) lets someone else actually set up and run the code — dependencies, env vars, how to stand up their own Amplify backend.
    independent: true
    mandatory: true
  - id: ac5
    check: The submission repo is confirmed still public with its OSI-approved license intact at submission time (added back in amplify-foundation; this is the final re-check, not where it's first added).
    independent: false
    mandatory: true
  - id: ac6
    check: Builder Center project tagged #workplace-efficiency.
    independent: false
    mandatory: true
verification:
  anchor:
  result: pending
  verified_by:
