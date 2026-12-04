# Release Management Process — From Requirements to Production Live

**Every release moves through ten stages and six quality gates, from release-item finalization to
production live. A release advances only when a gate's checks are met and recorded.** This document sets out the
standard process, the checks at each step, and who owns them. "Sprint 1" is used as the example release
throughout.

- [Lifecycle at a glance](#lifecycle-at-a-glance)
- [Principles](#principles)
- [Stage-by-stage process](#stage-by-stage-process)
- [Typical timeline](#typical-timeline)
- [Roles and responsibilities (RACI)](#roles-and-responsibilities-raci)
- [Release documentation checklist](#release-documentation-checklist)
- [Go/No-Go and Production Live checklist](#gono-go-and-production-live-checklist)
- [Post-release review and metrics](#post-release-review-and-metrics)
- [Where the Release Manager agent supports each stage](#where-the-release-manager-agent-supports-each-stage)

---

## Lifecycle at a glance

```mermaid
flowchart LR
    S1[1. Release items<br/>finalization] --> S2[2. PRD review]
    S2 --> S3[3. PRD closure]
    S3 --> G1{{G1 Requirements<br/>approved}}
    G1 --> S4[4. Tech spec]
    S4 --> S5[5. Code merge]
    S5 --> G2{{G2 Code<br/>complete}}
    G2 --> S6[6. QA cycle]
    S6 --> S7[7. QA sign-off]
    S7 --> G3{{G3 QA<br/>sign-off}}
    G3 --> S8[8. UAT]
    S8 --> G4{{G4 UAT<br/>sign-off}}
    S6 -. docs start .-> S9[9. Release docs]
    G4 --> S9
    S9 --> G5{{G5 Documentation<br/>ready}}
    G5 --> S10[10. Go/No-Go]
    S10 --> G6{{G6 Go/No-Go}}
    G6 --> LIVE([Production live:<br/>every region deployed<br/>and sanity-passed])
    LIVE --> PR[Post-release review]

    classDef gate fill:#e7f1fb,stroke:#1f6fd1,stroke-width:2px;
    classDef live fill:#e5f4e4,stroke:#2e7d32,stroke-width:2px;
    class G1,G2,G3,G4,G5,G6 gate;
    class LIVE live;
```

| Gate | After stage | Passes when |
|---|---|---|
| G1 Requirements approved | 3. PRD closure | PRDs approved; out-of-scope items moved to "Not planned" |
| G2 Code complete | 5. Code merge | All in-scope code merged; anything else out of scope or behind a flag |
| G3 QA sign-off | 7. QA sign-off | Execution and pass-rate thresholds met; no Sev1; must-fix closed |
| G4 UAT sign-off | 8. UAT | Every reviewer signed off; no open UAT blockers |
| G5 Documentation ready | 9. Release docs | Guides, release notes, changelog and Swagger approved |
| G6 Go/No-Go | 10. Go/No-Go | Checklist met with evidence; Change Requests approved |

---

## Principles

1. **One release, one calendar.** Every release has a baseline in the release timeline calendar. Date changes are
   announced in the release scrum, and the calendar is updated the same day.
2. **Gates are evidence-based.** A gate passes when its checks are met *and* the evidence is linked: a work item, test run,
   sign-off message or document. "Done" in a meeting is not evidence.
3. **Scope is controlled after code freeze.** Anything added after code merge needs release-manager approval and a
   must-fix or feature-flag decision.
4. **One tag convention.** Must-fix items use `must_have_<release>`. UAT feedback uses `UAT_<release>` and links to the
   UAT parent ticket. Items keep the release tag even if they move iteration.
5. **Feature flags are explicit.** Every feature that ships dark is listed with its flag and owner before Go/No-Go.
6. **Documentation is part of done.** A feature is not release-ready until its user guide and release-note entry exist,
   plus the Swagger and changelog entries if APIs change.
7. **Status is shared, not chased.** Weekly status is posted in the release scrum channel, UAT status in the UAT
   channel, and deployments in the deployment channel.
8. **Gaps are named.** Anything that cannot be verified is listed as a manual check with an owner, never assumed.

---

## Stage-by-stage process

Each stage lists what must be true to start, what happens, the checks to finish, and the output. Gate checks are in
**bold**.

### 1. Release items finalization

| | |
|---|---|
| Owner | Product management, release manager |
| Entry | Previous release's backlog reviewed; roadmap priorities agreed |
| Activities | Select features and enhancements; create Features in the release iteration; set the calendar baseline; create the release dashboard and shared queries |
| Output | Release scope in the work tracker; calendar row; release status dashboard |

- [ ] Every committed item is a Feature or User Story in the release iteration, with an owner and target date
- [ ] Calendar baseline published, with every milestone up to the first production environment
- [ ] Release dashboard and shared queries created (Features, Open defects, Must-have, UAT)

### 2. PRD to review

| | |
|---|---|
| Owner | Product managers |
| Entry | Scope finalized |
| Activities | Write PRDs (problem, users, requirements, acceptance criteria, non-functional needs); share them for review with engineering, QA, design and docs |
| Output | PRD drafts linked to each Feature |

- [ ] One PRD per feature, linked from the Feature
- [ ] Acceptance criteria are testable
- [ ] Dependencies (other teams, vendors, environments) are named

### 3. PRD closure — Gate G1: Requirements approved

| | |
|---|---|
| Owner | Product managers; approvers from engineering and QA |
| Entry | Review comments received |
| Output | Approved PRDs; scope frozen for design |

- [ ] **All PRD comments resolved and PRD marked approved**
- [ ] **Items not ready are moved to the next release ("Not planned in <release>" list)**
- [ ] Documentation needs identified per feature (new guide, update, none)

### 4. Tech spec

| | |
|---|---|
| Owner | Engineering managers, tech leads |
| Entry | PRD approved |
| Activities | Design, API changes, data migrations, feature flags, security review, test approach |
| Output | Tech spec per feature; test plan suites created |

- [ ] API changes listed (new, changed and retired endpoints) for the Swagger docs and changelog
- [ ] Migrations and their rollback described
- [ ] Feature-flag plan per feature
- [ ] QA test cases drafted in the release test plan

### 5. Development and code merge — Gate G2: Code complete

| | |
|---|---|
| Owner | Engineering managers |
| Entry | Tech spec approved |
| Activities | Build, unit test, code review, merge to the release branch |
| Output | All in-scope code merged; code freeze |

- [ ] **All committed features merged to the release branch by the code-merge date**
- [ ] **Anything not merged is moved out of scope or put behind a feature flag (recorded)**
- [ ] Security scans run on the release branch (dependency and container-image scans)
- [ ] Build pipelines green

### 6. QA drop and QA cycle

| | |
|---|---|
| Owner | QA leads |
| Entry | Code complete; build deployed to the QA environment |
| Activities | Run the test plan by suite; log bugs with severity and priority; tag must-fix items; run regression |
| Output | Test results recorded in the test-management tool; triaged defects |

- [ ] Every suite has an assigned tester and recorded results (not tracked outside the plan)
- [ ] Bugs triaged daily; must-fix items tagged `must_have_<release>`
- [ ] Regression suite run on the release build

### 7. QA sign-off — Gate G3: QA sign-off

| | |
|---|---|
| Owner | QA leads per area |
| Output | QA sign-off posted in the release scrum channel and recorded on the release deployment story |

- [ ] **Test execution 100%, pass rate ≥ 98% (or exceptions approved)**
- [ ] **Zero open Sev1; every open Sev2 has a workaround and fix date**
- [ ] **All must-fix items closed or waived (all iterations, not just the dashboard)**
- [ ] Features moved to Verified

### 8. UAT — Gate G4: UAT sign-off

| | |
|---|---|
| Owner | Release manager (coordination); UAT reviewers (business) |
| Entry | QA sign-off; build on the preview/UAT environment |
| Activities | UAT kickoff email and channel post (window, environment, parent ticket, scope, known issues); reviewers test and log feedback; daily triage |
| Output | UAT sign-off per reviewer |

- [ ] UAT kickoff names the window, environment, parent ticket and open-issues query
- [ ] All feedback logged as Bug or Feedback with `UAT_<release>`, linked to the parent ticket
- [ ] Coverage confirmed per area (no area with zero feedback without explicit confirmation)
- [ ] **Every reviewer posts sign-off or blockers in the kickoff thread**
- [ ] **No open UAT blockers; remaining items accepted as known issues**

### 9. Release documentation — Gate G5: Documentation ready

| | |
|---|---|
| Owner | Doc owners, product managers, API owner |
| Entry | Starts alongside QA; finalized once UAT scope is settled |
| Activities | User guides, release notes, internal release notes, changelog, Swagger/API docs |
| Output | Approved documents in the document store, published to the docs site |

See the [Release documentation checklist](#release-documentation-checklist).

- [ ] **Every release-note feature has its user guide (or is marked not needed)**
- [ ] **Release notes, internal notes, changelog and Swagger approved; beta-only and dropped features removed**

### 10. Go/No-Go and production deployment — Gate G6: Go/No-Go

| | |
|---|---|
| Owner | Release manager (chair); engineering, QA, product, DevOps, support |
| Entry | G3, G4 and G5 passed (or conditions agreed) |
| Activities | Go/No-Go meeting; one Change Request per region; deployment; prod sanity per region; release communication |
| Output | Decision record; production live in every region |

See the [Go/No-Go and Production Live checklist](#gono-go-and-production-live-checklist).

---

## Typical timeline

This example baseline for Sprint 1 counts days from release-item finalization. It takes about 13 weeks to reach production.

```mermaid
gantt
    title Sprint 1 example baseline (about 13 weeks)
    dateFormat  X
    axisFormat  Day %s
    section Plan
    Release items finalized      :milestone, m1, 0, 0
    PRD review and closure       :a1, 7, 12
    Tech spec                    :milestone, m2, 18, 18
    section Build
    Development, code merge      :a2, 18, 50
    section Test
    QA drop to QA sign-off       :a3, 53, 67
    UAT kickoff to sign-off      :a4, 81, 85
    section Release
    Production, first region     :milestone, m3, 90, 90
```

Development is the longest stage, at about 5 weeks. QA takes 2 weeks, followed by a 2-week buffer before UAT. UAT takes
5 days, and production starts 3 working days after UAT sign-off. Documentation runs alongside QA and UAT and must be
ready at G5, before Go/No-Go. Each release's actual dates come from the release timeline calendar.

---

## Roles and responsibilities (RACI)

R = responsible (does the work), A = accountable (signs off), C = consulted, I = informed.

| Stage | Release manager | Product mgmt | Eng managers | QA | UAT reviewers | Doc owners | DevOps / SRE | Support / CS |
|---|---|---|---|---|---|---|---|---|
| 1. Release items finalization | A | R | C | C | I | I | I | I |
| 2. PRD to review | I | A/R | C | C | C | C | I | I |
| 3. PRD closure (G1) | C | A/R | C | C | I | I | I | I |
| 4. Tech spec | I | C | A/R | C | I | I | C | I |
| 5. Code merge (G2) | C | I | A/R | I | I | I | C | I |
| 6. QA cycle | I | C | R | A/R | I | I | C | I |
| 7. QA sign-off (G3) | C | I | C | A/R | I | I | I | I |
| 8. UAT (G4) | R | C | C | C | A/R | I | C | I |
| 9. Documentation (G5) | C | A | C | I | I | R | I | C |
| 10. Go/No-Go and deploy (G6) | A/R | C | C | C | C | C | R | I |
| Post-release review | A/R | C | C | C | I | I | C | C |

---

## Release documentation checklist

Documentation starts during QA and is finalized once UAT scope is settled. Every document lives in the release's own
folder. A folder or file that does not name the release is a gap.

| Document | Location | Owner | Due | Done when |
|---|---|---|---|---|
| User guides (one per new or changed feature) | `User guides/<ver> User Guide <release>/<area>/` | Doc owners | UAT kickoff | Approved; screenshots match the release UI |
| Release notes (customer-facing) | `Release Notes/<release>/` | Product management | UAT kickoff (draft), Go/No-Go (final) | Only shipping features; beta-only and dropped items removed |
| Internal release notes | `Release Notes/<release>/UAT Versions/` | Release manager, area owners | Go/No-Go | All areas filled, including infra, security, performance |
| Changelog | `Release Notes/<release>/` | Doc owner | Go/No-Go | Added, changed and deprecated entries match the release notes |
| Swagger / API documentation and diff | `Release Notes/<release>/API Documentation/` | API owner | 7 days before production | Swagger files and diff report present; retired endpoints marked |
| "Not planned in <release>" | `Release Notes/<release>/` | Product management | PRD closure | Lists everything moved out of scope |
| Deprecation notices | Release notes + customer communication | Product management | Go/No-Go | Every retired capability or endpoint announced with alternatives |

**Checks before G5**

- [ ] Each feature in the release notes maps to a user guide, or is marked not needed
- [ ] Documentation tasks in the work tracker match the files (no task still "New" when the guide exists)
- [ ] Release notes, changelog and Swagger agree on API changes
- [ ] Beta-only and feature-flagged features are described correctly (or left out)
- [ ] Documentation sign-off posted in the release scrum channel

---

## Go/No-Go and Production Live checklist

**Go/No-Go meeting (Gate G6).** Held after UAT sign-off, before the first deployment window.

| Area | Check | Evidence |
|---|---|---|
| Quality | Zero open Sev1; every Sev2 has an approved workaround and fix date | Open-defects query |
| Quality | All must-fix items closed or waived (all iterations) | Must-fix query by tag |
| Quality | Test execution and pass rate meet thresholds; regression passed | Test plan progress report |
| UAT | Sign-off from every reviewer; no open blockers | UAT kickoff thread |
| Scope | Every unfinished feature removed or behind a flag, with owner | Feature list; feature-flag sheet |
| Docs | G5 passed | Document tracker |
| Security | Scan findings reviewed; accepted risks recorded | Vulnerability status for the release |
| Operational | Change Request per region, approved | Change Requests |
| Operational | Deployment runbook and rollback plan reviewed | DevOps runbook |
| Operational | Monitoring and alerts ready for new features | Alert configuration |
| Support | Support briefed; known-issues list shared | Support handover |

**Decision:**
- **Go.**
- **Conditional Go:** conditions with owners and deadlines before the window.
- **No-Go:** what must change, and a date to reassess.

Record the decision, the attendees and the follow-ups.

```mermaid
flowchart LR
    A[Go/No-Go approved] --> B[Pre-deployment checks]
    B --> C[Deploy region 1]
    C --> D{Prod sanity<br/>passed?}
    D -- yes --> E[Next region]
    D -- no --> F[Fix or roll back<br/>per rollback plan]
    F --> C
    E --> G{All regions<br/>done?}
    G -- no --> C
    G -- yes --> H([Production live])
```

**Production deployment (per region)**

1. Pre-deployment: configuration PRs reviewed; secrets and environment values set; Helm or infra changes ready; policy
   scripts prepared; feature flags configured; database migration dry-run done.
2. Deploy the regions in the planned order. Keep each region's Change Request open and name its deployment owner.
3. Post each region's completion in the deployment channel.
4. Prod sanity: QA runs the sanity suite in that region and posts either "sanity completed" or the issues found.
5. Watch alerts and dashboards for the agreed period. Fix or roll back per the rollback plan.
6. Close the Change Request with the result.

**Production is live when:**

- [ ] Every planned region is deployed and sanity-passed
- [ ] Feature flags are set as agreed per environment
- [ ] The release has introduced no open P1 production issue
- [ ] Release notes and user guides are published; changelog and Swagger are live
- [ ] Release communication is sent (customers, internal teams, sales enablement)

---

## Post-release review and metrics

Within one week of the last region going live, the release manager runs a short review and feeds the actions into the
next release.

- [ ] Hypercare closed: production issues from the release triaged and assigned
- [ ] Feature flags turned on as planned, or a date set
- [ ] Carry-over items moved to the next iteration with the right tags
- [ ] Lessons learned recorded (what slipped, why, what changes next time)
- [ ] Calendar updated with actual dates

| Metric | How it is measured | Use |
|---|---|---|
| Schedule variance per milestone | Actual date minus baseline date, in days | Shows which stage slips most |
| Scope stability | Items added or removed after code merge | Controls late scope |
| Must-fix at QA sign-off | Open must-fix items on the sign-off date | Readiness at the gate |
| Test execution and pass rate at sign-off | From the test plan progress report | Testing completeness |
| UAT engagement | Feedback items per reviewer and per area | Shows UAT coverage |
| Escaped defects | Production bugs traced to the release within 30 days | Release quality |
| Documentation on time | Documents present at G5 vs expected | Docs readiness |
| Deployment success | Regions deployed without rollback; issues per region | Operational quality |

Use the same metrics for every release so trends are comparable.

---

## Where the Release Manager agent supports each stage

The agent reads the work tracker, test plans, chat, email and the document store (read-only), and reports against
this process. People still own every decision.

| Stage | What the agent checks | What stays manual |
|---|---|---|
| 1–3. Scope and PRDs | Feature list in the iteration; "Not planned" list exists; calendar baseline present | PRD quality and approval |
| 4. Tech spec | API-change documentation tasks exist | Design review |
| 5. Code merge (G2) | Features not in QA after the merge date; late merges reported in chat | Branch and pipeline health |
| 6–7. QA (G3) | Test execution by suite and tester; must-fix across all iterations; Sev1/Sev2 | Testing done outside the plan; severity accuracy |
| 8. UAT (G4) | UAT items by tag and title; parent-ticket links; sign-off posts; reviewer availability | Verbal sign-offs; UAT coverage quality |
| 9. Documentation (G5) | Each release-note feature mapped to a guide; release notes, changelog, Swagger present | Accuracy of content |
| 10. Go/No-Go (G6) | Evidence per checklist item; recommendation re-checked by a reviewer agent | The decision |
| Deployment | Change Requests per region; deployment and sanity posts | Pipelines, CAB approval, system health |
| Post-release | Baseline vs actual; carry-over items | Lessons learned |

See [RELEASE_MANAGEMENT_AGENT_WORKFLOW.md](RELEASE_MANAGEMENT_AGENT_WORKFLOW.md) for the agent and skill details.
