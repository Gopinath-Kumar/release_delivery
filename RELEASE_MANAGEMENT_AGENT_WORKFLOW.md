# Release Management Through the Agent Workflow — Claude Agents and Skills by Stage

**Claude agents and skills can do the gathering, checking and drafting at every release stage, while people keep
every approval and gate decision.** This document maps each stage of the
[release process](RELEASE_MANAGEMENT_PROCESS.md) to the agent or skill that helps, what it produces, and where a person
decides. Items marked *Proposed* are not built yet. "Sprint 1" is used as the example release.

- [Agent workflow at a glance](#agent-workflow-at-a-glance)
- [The agent toolkit](#the-agent-toolkit)
- [Stage by stage](#stage-by-stage)
- [Operating cadence](#operating-cadence)
- [Human in the loop and guardrails](#human-in-the-loop-and-guardrails)
- [Adoption path](#adoption-path)

---

## Agent workflow at a glance

```mermaid
flowchart TB
    subgraph Stages["Release stage"]
        direction LR
        P1[Plan, PRD<br/>stages 1-3] --> P2[Build<br/>stages 4-5] --> P3[QA<br/>stages 6-7] --> P4[UAT<br/>stage 8] --> P5[Docs<br/>stage 9] --> P6[Go-live<br/>stage 10]
    end
    subgraph Agents["Claude agents and skills"]
        direction LR
        A1[release-tracker<br/>PRD reviewer*]
        A2[release-risk: slips<br/>spec reviewer*]
        A3[test case report<br/>must-fix]
        A4[UAT status<br/>UAT triage*]
        A5[doc tracker<br/>notes / guides]
        A6[go-no-go<br/>+ readiness-reviewer]
    end
    subgraph People["People decide"]
        direction LR
        H1{{G1 requirements}}
        H2{{G2 scope, flags}}
        H3{{G3 QA sign-off}}
        H4{{G4 UAT sign-off}}
        H5{{G5 docs approval}}
        H6{{G6 Go decision}}
    end
    P1 --> A1 --> H1
    P2 --> A2 --> H2
    P3 --> A3 --> H3
    P4 --> A4 --> H4
    P5 --> A5 --> H5
    P6 --> A6 --> H6
    H6 --> LIVE([Production live])

    classDef agent fill:#e7f1fb,stroke:#1f6fd1;
    classDef human fill:#e5f4e4,stroke:#2e7d32;
    class A1,A2,A3,A4,A5,A6 agent;
    class H1,H2,H3,H4,H5,H6 human;
```

Each phase flows down. The stage runs, Claude's agents and skills gather and check the evidence, and a person passes
the gate. `release-cycle` orchestrates across all stages. Every run ends with a Release Status Report and a list of
manual checks. `*` = proposed.

---

## The agent toolkit

There are three kinds of building blocks:
- **Skills:** instructions Claude loads for a task.
- **Agents:** independent workers, such as a reviewer that checks another agent's output.
- **Connectors:** read access to your systems.

| Building block | Type | Status | What it does |
|---|---|---|---|
| `release-cycle` | Skill (Release Manager plugin) | Available | Orchestrates the workflow; carries one release snapshot between stages |
| `release-tracker` | Skill (plugin) | Available | Dashboard intake, features, defects, must-fix across iterations, test plan, UAT items |
| `release-risk` | Skill (plugin) | Available | RAG per area, risk register, baseline vs actual calendar |
| `go-no-go` | Skill (plugin) | Available | Readiness checklist with evidence, recommendation, deployment tracking |
| `release-docs` | Skill (plugin) | Available | Document tracker; five-tab Release Status Report |
| `readiness-reviewer` | Agent (plugin) | Available | Re-checks every "Met" item independently before a Go is shown |
| `release-notes-reviewer` | Skill | Available | Reviews and structures release notes |
| `internal-release-notes-writer` | Skill | Available | Writes internal release notes (Word) |
| `changelog-writer` | Skill | Available | Writes the customer-facing changelog |
| `user-guide-reviewer` | Skill | Available | Reviews and improves user guides |
| `newsletter-email` | Skill | Available | Builds the monthly product newsletter from release notes |
| Docs, Word, PDF, Excel skills | Skills | Available | Produce shareable documents and exports |
| Work tracker, chat, email / document store | Connectors | Available (work tracker via MCP server or read-only browser pages) | Read work items, test plans, channels, email, documents |
| Scheduled tasks | Claude feature | Available | Run any of the above on a schedule |
| PRD reviewer | Skill | *Proposed* | Checks PRDs for testable acceptance criteria, dependencies and doc needs |
| Tech-spec reviewer | Skill | *Proposed* | Checks API changes, migrations, rollback and feature-flag plans |
| Test-case generator | Skill | *Proposed* | Drafts test cases from acceptance criteria for the test plan |
| UAT triage agent | Agent | *Proposed* | Classifies UAT feedback daily and drafts the UAT status |
| Deployment monitor | Agent | *Proposed* | Watches deployment channels, CRs and alerts during the window (event-driven) |

---

## Stage by stage

| Stage | Agent / skill | What it does | Output | Human decides |
|---|---|---|---|---|
| 1. Release items finalization | `release-tracker`, Excel/Sheets skill | Lists committed features from the iteration; checks every item has an owner and date; checks the calendar row and dashboard queries exist | Scope list with gaps | Final scope |
| 2. PRD to review | PRD reviewer *(Proposed)*; Docs skill | Checks each PRD for testable acceptance criteria, dependencies and documentation needs; drafts review comments | Review notes per PRD | Requirements content |
| 3. PRD closure (G1) | `release-tracker`, `release-risk` | Confirms PRDs are linked and approved; drafts the "Not planned in <release>" list from items moved out | G1 evidence; Not-planned draft | G1 pass |
| 4. Tech spec | Tech-spec reviewer *(Proposed)*; test-case generator *(Proposed)* | Checks API changes, migrations, rollback and flags; drafts test cases from acceptance criteria | Spec review notes; draft test cases | Design approval |
| 5. Code merge (G2) | `release-tracker`, `release-risk` | Flags features not in QA after the merge date; reads late-merge chatter in the release scrum; computes code-merge variance | G2 evidence; slip list | Scope cuts, feature flags |
| 6. QA cycle | `release-tracker` (test case report) | Execution by suite, tester and day; suites with no recorded runs; must-fix across all iterations; new vs carry-over defects | Test case report; defect summary | Triage, severity |
| 7. QA sign-off (G3) | `go-no-go` (quality items), `readiness-reviewer` | Checks thresholds (execution, pass rate, Sev1/Sev2, must-fix) with evidence; independent re-check | G3 readiness with evidence | QA sign-off |
| 8. UAT (G4) | `release-tracker` (UAT), UAT triage agent *(Proposed)* | UAT items by tag and title, parent-ticket links, reviewer status, coverage by area, sign-off posts in the kickoff thread | UAT Status tab; daily UAT summary | UAT sign-off |
| 9. Release documentation (G5) | `release-docs` + `release-notes-reviewer`, `internal-release-notes-writer`, `changelog-writer`, `user-guide-reviewer` | Maps every release-note feature to a user guide; finds missing guides and Swagger; drafts and reviews notes, internal notes, changelog and guides in new docs | Document tracker; reviewed drafts | Content approval |
| 10. Go/No-Go (G6) | `go-no-go`, `readiness-reviewer`, `release-docs` | Full checklist with evidence; recommendation and conditions; Go/No-Go report | Go/No-Go report | **The decision** |
| Production deployment | `go-no-go` (deployment tracking), deployment monitor *(Proposed)* | Per-region Change Requests, deployment and sanity posts, lessons from the last release | Release Prod Deployment Status tab | Deploy, roll back |
| Production live and comms | `newsletter-email`, `changelog-writer` | Drafts the newsletter and changelog from the final release notes | Unsent drafts for review | Send |
| Post-release review | `release-risk`, Docs skill | Baseline vs actual for every milestone; carry-over items; metrics; draft lessons learned | Post-release review doc | Actions for next release |

**Example prompts**

| Stage | Say to Claude |
|---|---|
| Any | "Run the release workflow for `<dashboard URL>`" |
| 1 | "List the Sprint 2 features without an owner or target date" |
| 5 | "Which Sprint 1 features are not in QA after the code-merge date?" |
| 6–7 | "Test case report for Sprint 1 by suite and tester" · "Are we ready for QA sign-off?" |
| 8 | "UAT status for Sprint 1: what's logged, who hasn't signed off?" |
| 9 | "Which Sprint 1 user guides are missing?" · "Review the Sprint 1 release notes" · "Draft the Sprint 1 changelog" |
| 10 | "Prepare the Sprint 1 Go/No-Go report" |
| Deploy | "Track the Sprint 1 prod deployment by region" |
| Live | "Draft the monthly newsletter from the Sprint 1 release notes" |
| Post | "Post-release review for Sprint 1: baseline vs actual and lessons" |

---

## Operating cadence

Scheduled tasks run the workflow without anyone starting it. On-demand prompts answer questions in between.

| When | Run | Who reads it |
|---|---|---|
| Every week, before the release huddle | Full workflow → refreshed Release Status Report + manual checks | Release scrum |
| Daily during QA | Test case report + must-fix list | QA leads, EMs |
| Daily during UAT | UAT status: new feedback, coverage, missing sign-offs | Release manager, UAT reviewers |
| UAT kickoff and G5 | Document tracker; release-notes and user-guide review | Doc owners, product managers |
| Day before Go/No-Go | Go/No-Go report with independent re-check | Go/No-Go attendees |
| Deployment days | Per-region deployment and sanity tracking | DevOps, QA, release manager |
| One week after live | Post-release review draft | Release manager |
| Any time | Questions in plain words (see example prompts) | Anyone |

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduled task
    participant C as Claude + release skills
    participant R as Read-only sources
    participant D as Release Status Report
    participant P as Release manager / gate owner

    S->>C: Weekly run (before the release huddle)
    C->>R: Read work items, test plans, chat, email, documents
    R-->>C: Evidence
    C->>C: Score RAG, risks, schedule, documents, Go/No-Go
    C->>D: Refresh report + manual checks
    P->>D: Review, comment, tick manual checks
    P->>P: Decide at the gate
```

---

## Human in the loop and guardrails

**Agents gather, check and draft; people decide.** Every gate (G1–G6) is passed by a named person, using the agent's
evidence.

| Guardrail | How it works |
|---|---|
| Read-only to source systems | No edits to dashboards, queries, work items, test plans or the document store; no changes to user guides or release notes |
| No scripts | Nothing injected into pages, browsers or systems |
| No posting or sending | Drafts (newsletter, emails, notes) are left unsent for a person to review and send |
| No credentials | Agents never type passwords; people sign in |
| Independent check | The `readiness-reviewer` agent re-checks a Go before anyone sees it |
| Ask, don't guess | If a folder or file does not match the release, the agent asks for the link |
| Evidence and labels | Every number links to its source; inferred risks are labelled Inferred |
| Named gaps | Every report ends with manual checks: what the agent could not verify, where to look and who owns it |

---

## Adoption path

| Step | What | Status |
|---|---|---|
| 1 | Install the Release Manager plugin; connect chat and email/document connectors; sign in to the work tracker in the browser | Available now |
| 2 | Run the workflow from the release dashboard every week as a scheduled task | Available now |
| 3 | At G5, use the documentation skills (release notes, internal notes, changelog, user guides); after go-live, use the newsletter skill | Available now |
| 4 | Set up the work-tracker MCP server for faster, scriptless reads | Next |
| 5 | Build the proposed skills: PRD reviewer, tech-spec reviewer, test-case generator | Next |
| 6 | Add the UAT triage and deployment monitor agents | Later |
| 7 | Move to event-driven tracking (webhooks, Release Status API, MCP), as described in [ARCHITECTURE.md](ARCHITECTURE.md) | Later |

Start with steps 1–3 on the next sprint (Sprint 2). Compare the agent's report with the usual status for two weeks,
then adopt the weekly scheduled run as the standard status.
