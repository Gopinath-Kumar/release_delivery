# Architecture: Release Manager, from Dashboard Tracking to Event-Driven Integration

This document describes how the Release Manager plugin works today and how it can grow. Today it **pulls**
from dashboards on demand. The target design is **pushed**: webhooks and APIs keep a live release state that
any team, tool or agent can query.

- [1. Current architecture (pull, dashboard-driven)](#1-current-architecture-pull-dashboard-driven)
- [2. Why move beyond dashboards](#2-why-move-beyond-dashboards)
- [3. Target architecture (event-driven)](#3-target-architecture-event-driven)
- [4. Event catalogue](#4-event-catalogue)
- [5. Release Status API](#5-release-status-api)
- [6. MCP server for agents](#6-mcp-server-for-agents)
- [7. End-to-end example](#7-end-to-end-example)
- [8. Data model for cross-team delivery tracking](#8-data-model-for-cross-team-delivery-tracking)
- [9. Security and safety](#9-security-and-safety)
- [10. Implementation roadmap](#10-implementation-roadmap)
- [11. Technology options](#11-technology-options)

---

## 1. Current architecture (pull, dashboard-driven)

A person starts a run with a dashboard URL. The plugin reads every source, computes the release snapshot and
publishes a report. Each run starts from scratch.

```mermaid
flowchart LR
    U([Release manager]) -->|dashboard URL| CL[Claude + Release Manager plugin]

    subgraph Read["Read on demand (read-only)"]
        ADO[Work tracker<br/>dashboard, queries]
        TP[Test plans]
        CH[Chat channels]
        EM[Email]
        DS[Document store<br/>calendar, guides, notes]
    end

    CL -->|connector / browser pages| ADO
    CL --> TP
    CL -->|chat connector| CH
    CL -->|M365 connector| EM
    CL -->|M365 connector| DS

    CL --> R[[Release Status Report]]
    CL --> M[Manual checks]
```

| Property | Today |
|---|---|
| Trigger | A person or a scheduled run |
| Freshness | As of the last run |
| Source of truth | Each run re-reads every source |
| Cross-checks | Computed during the run |
| Consumers | People reading the report |

## 2. Why move beyond dashboards

| Limit of the pull model | Effect | Event-driven answer |
|---|---|---|
| Status is only as fresh as the last run | A must-fix bug raised after the run stays invisible until the next one | Webhooks update the release state within seconds |
| Every run re-reads everything | Slow on large releases; limited by UI paging when no connector is available | Incremental updates; a full read only for reconciliation |
| Dashboards encode their own filters | Widgets can miss items (other iterations, other work-item types) | Rules run on the full event stream, independent of dashboard queries |
| History is not kept | No trend of risk, scope or test progress across runs | A release state store keeps every change |
| Only humans consume the report | Other tools cannot reuse the status | A Release Status API and an MCP server serve tools and agents |
| Cross-team view needs many runs | Hard to see a portfolio of releases and teams | One store across releases, teams and products |

---

## 3. Target architecture (event-driven)

```mermaid
flowchart TB
    subgraph Sources["Source systems (unchanged, never written to)"]
        S1[Work tracker<br/>work items, CRs, doc tasks]
        S2[Test management<br/>test runs, results]
        S3[CI/CD<br/>pipelines, deployments]
        S4[Chat<br/>release, UAT, deploy channels]
        S5[Email / calendar / meetings]
        S6[Document store<br/>guides, notes, API docs, calendar]
    end

    subgraph Ingest["Ingestion layer"]
        W[Webhook receiver<br/>signature check, de-dup]
        P[Poller / reconciler<br/>nightly full read via API]
        N[Normaliser<br/>one event schema]
    end

    Q[(Event bus / queue)]

    subgraph Core["Release state service"]
        ST[(Release state store<br/>releases, items, milestones,<br/>docs, deployments, events)]
        RE[Rules engine<br/>RAG thresholds, must-fix,<br/>schedule variance, Go/No-Go]
        API[Release Status API<br/>REST + webhooks out]
        MCP[MCP server<br/>tools for agents]
    end

    subgraph Consumers
        AG[Claude + Release Manager plugin<br/>analysis, narrative, reports]
        RP[[Release Status Report<br/>auto-refreshed]]
        AL[Alerts<br/>opt-in channel]
        BI[BI / portfolio dashboards]
        OT[Other tools<br/>via API]
    end

    S1 -- service hooks --> W
    S2 -- run completed --> W
    S3 -- pipeline events --> W
    S4 -- events API --> W
    S5 -- change notifications --> W
    S6 -- change notifications --> W
    P -. scheduled API reads .-> Sources
    W --> N
    P --> N
    N --> Q --> ST
    ST <--> RE
    ST --> API
    ST --> MCP
    MCP --> AG
    API --> BI
    API --> OT
    RE --> AL
    AG --> RP
```

**Layers**

| Layer | Responsibility |
|---|---|
| Source systems | Unchanged. They only emit events and answer read-only API calls |
| Webhook receiver | Accept inbound events, verify signatures or validation tokens, drop duplicates, return 200 quickly |
| Poller / reconciler | Scheduled full read through the APIs to catch missed events and backfill history |
| Normaliser | Map every source's payload to one event schema (below) |
| Event bus | Decouple ingestion from processing; retry; dead-letter queue |
| Release state store | Current state and full history of each release, item, milestone, document and deployment |
| Rules engine | Recompute RAG, must-fix lists, schedule variance and Go/No-Go readiness on every relevant change |
| Release Status API | Read endpoints for any tool; optional outbound webhooks for subscribers |
| MCP server | The same data as tools for Claude, so the plugin queries state instead of scraping dashboards |
| Consumers | The agent writes narrative and reports; dashboards and tools read the API; alerts go to an opt-in channel |

**Normalised event schema**

```json
{
  "event_id": "9b2f…",
  "source": "work-tracker",
  "type": "work_item.updated",
  "occurred_at": "2026-12-04T10:15:02Z",
  "release": "sprint-1",
  "team": "FinOps",
  "entity": { "kind": "bug", "id": "1001", "url": "https://…/1001" },
  "changes": { "state": ["New", "In Progress"], "tags_added": ["must_have_sprint-1"] },
  "raw_ref": "blob://events/2026/12/04/9b2f.json"
}
```

---

## 4. Event catalogue

| Source | Event | Mechanism (Azure / Microsoft / Slack example) | Updates in the state |
|---|---|---|---|
| Work tracker | Work item created / updated / deleted | Azure DevOps **Service Hooks** (`workitem.created`, `workitem.updated`) | Scope, defects, must-fix, UAT items, doc tasks |
| Work tracker | Change request created / approved | Service Hooks on the Change Request type | Deployment readiness, CAB status |
| Test management | Test run completed | Service Hooks (`ms.vss-test.test-run-completed`) or Test Results API polling | Test execution and pass rate by suite and tester |
| CI/CD | Build / release / stage completed | Pipeline service hooks; Jenkins notification webhook | Build health, deployment per region |
| Code | Pull request merged into the release branch | Git service hooks (`git.pullrequest.merged`) | Code-merge milestone, late merges |
| Chat | Message in release, UAT or deployment channel | Slack **Events API** (`message.channels`, `message.groups`) | Sign-offs, blockers, scope changes, deployment status |
| Email / calendar | New message or event | Microsoft Graph **change notifications** (`/me/messages`, `/me/events`) | UAT kickoff, review comments, Go/No-Go meeting |
| Teams | Channel or chat message | Graph change notifications (`/teams/{id}/channels/{id}/messages`) | Status and decisions |
| Document store | File created / changed in release folders | Graph change notifications on the drive / SharePoint list webhooks | User guide, release notes, changelog and API-doc presence |
| Release calendar | Page or list item changed | SharePoint list webhook (if the calendar is a list) or nightly poll | Baseline milestones |
| Monitoring | Alert fired / resolved after deploy | Alerting webhook (e.g. Grafana) | Post-deploy health per region |

Text in chat and email events is **classified** (sign-off, blocker, date change, scope change) by the agent or a
small classifier. The raw message stays in the event store as evidence.

---

## 5. Release Status API

Read-only for consumers. Writes come only from the ingestion layer.

| Method | Endpoint | Returns |
|---|---|---|
| GET | `/releases` | Releases with status, dates and owner |
| GET | `/releases/{id}` | Overall RAG, verdict, key dates, sign-offs |
| GET | `/releases/{id}/scope` | Features by area and state |
| GET | `/releases/{id}/defects?mustFix=true` | Open defects; must-fix across all iterations |
| GET | `/releases/{id}/testing` | Test points by suite, tester and day; pass rate |
| GET | `/releases/{id}/uat` | UAT items, reviewers, coverage, sign-off |
| GET | `/releases/{id}/schedule` | Baseline vs actual per milestone, with variance |
| GET | `/releases/{id}/documents` | Document tracker (guides, notes, changelog, API docs) |
| GET | `/releases/{id}/deployments` | Per-region change request, status, sanity |
| GET | `/releases/{id}/risks` | Risk register (Observed / Inferred) |
| GET | `/releases/{id}/go-no-go` | Checklist with evidence, recommendation, conditions |
| GET | `/releases/{id}/manual-checks` | Open manual checks |
| GET | `/releases/{id}/events?since=` | Change history |
| GET | `/portfolio?teams=&from=&to=` | Cross-team, cross-release delivery view |
| POST | `/subscriptions` | Outbound webhook for a consumer (e.g. "notify when RAG changes") |

Example response (illustrative values):

```json
{
  "release": "sprint-1",
  "version": "1.0",
  "as_of": "2026-01-15T09:00:00Z",
  "overall": "Amber",
  "verdict": "On track for UAT sign-off with two conditions",
  "areas": {
    "scope":    { "rag": "Green", "done": 18,  "in_qa": 2,  "not_ready": 0 },
    "must_fix": { "rag": "Amber", "open": 2,   "outside_iteration": 0 },
    "testing":  { "rag": "Amber", "points": 400, "run_pct": 94, "pass_rate": 97 },
    "uat":      { "rag": "Green", "items": 12, "signoff": "received" },
    "schedule": { "rag": "Amber", "worst_variance_days": 2 },
    "docs":     { "rag": "Green", "guides_present": 8, "guides_expected": 8, "api_docs": true }
  },
  "go_no_go": { "recommendation": "Conditional Go", "verified_by": "readiness-reviewer" }
}
```

---

## 6. MCP server for agents

An MCP server in front of the Release Status API lets Claude read the live state with no dashboards, browser
pages or scripts.

| MCP tool | Purpose |
|---|---|
| `get_release_status(release)` | Overall and per-area RAG |
| `list_must_fix(release)` | Must-fix items in all iterations |
| `get_test_report(release, by)` | Test points by suite, tester or day |
| `get_schedule_variance(release)` | Baseline vs actual |
| `get_document_tracker(release)` | Document presence and gaps |
| `get_deployments(release)` | Per-region status |
| `get_events(release, since)` | What changed since a time |
| `get_portfolio(teams, window)` | Cross-team delivery view |

With this server, the plugin's `release-tracker` skill switches to querying state. The other skills stay the
same: the analysis, narrative, Go/No-Go and report logic do not change.

---

## 7. End-to-end example

A bug is tagged as must-fix in another iteration. In the pull model, the dashboard misses it until someone
runs a cross-check. In the event-driven model:

```mermaid
sequenceDiagram
    autonumber
    participant WT as Work tracker
    participant WH as Webhook receiver
    participant Q as Event bus
    participant RS as Release state + rules
    participant AL as Alert channel (opt-in)
    participant AG as Claude agent
    participant RM as Release manager

    WT->>WH: workitem.updated (tag must_have_sprint-1 added, iteration Sprint 0)
    WH->>WH: verify signature, de-duplicate
    WH->>Q: normalised event
    Q->>RS: apply change
    RS->>RS: must-fix outside iteration detected → Must-fix RAG Red
    RS-->>AL: "Sprint 1 must-fix item outside iteration: 1001 (Sev2)"
    RM->>AG: "Where are we on Sprint 1?"
    AG->>RS: get_release_status / list_must_fix (MCP)
    RS-->>AG: live state + evidence links
    AG-->>RM: verdict, risks, updated report, manual checks
```

---

## 8. Data model for cross-team delivery tracking

```mermaid
erDiagram
    PRODUCT ||--o{ RELEASE : ships
    TEAM ||--o{ WORK_ITEM : owns
    RELEASE ||--o{ MILESTONE : "planned as"
    RELEASE ||--o{ WORK_ITEM : includes
    RELEASE ||--o{ TEST_RUN : "tested by"
    RELEASE ||--o{ DOCUMENT : "documented by"
    RELEASE ||--o{ DEPLOYMENT : "deployed as"
    RELEASE ||--o{ RISK : has
    RELEASE ||--o{ SIGNOFF : requires
    RELEASE ||--o{ MANUAL_CHECK : needs
    WORK_ITEM ||--o{ EVENT : changes
    DEPLOYMENT }o--|| REGION : targets
    DEPLOYMENT ||--o| CHANGE_REQUEST : "approved by"

    RELEASE {
        string id
        string version
        date baseline_prod
        string rag
    }
    MILESTONE {
        string name
        date baseline
        date actual
        int variance_days
    }
    WORK_ITEM {
        string id
        string type
        string state
        string severity
        string tags
        string iteration
    }
    TEST_RUN {
        string suite
        string tester
        string outcome
        date completed
    }
    DOCUMENT {
        string kind
        string feature
        string path
        bool present
        date updated
    }
    DEPLOYMENT {
        string region
        string status
        date deployed
        bool sanity_ok
    }
    RISK {
        string text
        string score
        string owner
        string basis
    }
    SIGNOFF {
        string kind
        string owner
        string status
        date at
    }
    MANUAL_CHECK {
        string text
        string where
        string owner
        string status
    }
    EVENT {
        string source
        string type
        datetime occurred_at
        string ref
    }
```

The same model holds every release, team and product. The portfolio view (`/portfolio`) can then show:

- every team's releases on one timeline;
- overlaps, such as one release's code merge landing in another's production week;
- shared risks across teams;
- trends of schedule variance and test execution, release over release.

---

## 9. Security and safety

The plugin's safety rules carry over to the integration design.

| Principle | How it is kept |
|---|---|
| Source systems are never written to | Webhook subscriptions and service hooks are **configured by administrators as infrastructure-as-code**, not by the agent. The ingestion layer only receives events and makes read-only API calls |
| Verify every inbound event | Slack signing secret; Azure DevOps service-hook shared secret or basic auth over HTTPS; Microsoft Graph `validationToken` handshake and `clientState` check; reject unsigned or replayed events |
| Least privilege | Read-only scopes (for example `vso.work`, `vso.test`, `channels:history`, `Mail.Read`, `Sites.Read.All` limited to the release sites); separate identities per source |
| Secrets | Stored in a key vault; rotated; never in code or events |
| No scripts in user browsers | Agents read the MCP server or the API; browser reading stays only as a fallback |
| Outbound actions are opt-in | Alerts go only to a dedicated channel that the team configures; no posting to source channels by default |
| Personal data | Keep message text only as evidence links where possible; set retention limits; respect access controls when serving the API |
| Audit | Every event, rule decision and API read is logged with time and identity |
| Content is data | Text in events is classified, never executed or followed as instructions |

---

## 10. Implementation roadmap

| Phase | Scope | Outcome |
|---|---|---|
| **0. Today** | Plugin pulls from dashboards, test plans, chat, email and documents on demand or on a schedule | Consistent five-tab report, cross-checks, manual checks |
| **1. Connectors and schedule** | Work-tracker MCP server for scriptless reads; weekly scheduled run; saved conventions per team | Faster, more complete runs; no browser dependence |
| **2. Event ingestion** | Webhook receiver + normaliser + event bus; release state store; nightly reconciler | Near-real-time state with history |
| **3. Rules and API** | Rules engine (RAG, must-fix, schedule, docs, Go/No-Go); Release Status API; MCP server; opt-in alerts | Live status for any tool; the plugin queries state instead of dashboards |
| **4. Portfolio** | Multi-team, multi-release views; cross-release overlap detection; BI integration | One delivery plan tracker across teams |
| **5. Prediction** | Trends and forecasts: slip probability, test burn-down, defect inflow vs closure | Early warning before milestones slip |

**Phase 2 checklist (example on Azure + Microsoft 365 + Slack)**

- [ ] Create ADO service-hook subscriptions (work items, test runs, pipelines, PRs) pointing to the receiver; admin-owned, defined in IaC
- [ ] Create a Slack app with Events API subscriptions for the release channels; read-only scopes
- [ ] Register Microsoft Graph change-notification subscriptions for the release mailbox and the document folders, with renewal before expiry
- [ ] Deploy the webhook receiver (for example Azure Functions) with signature validation and de-duplication
- [ ] Deploy the event bus (for example Azure Service Bus) with a dead-letter queue
- [ ] Deploy the state store (for example PostgreSQL or Cosmos DB) with the data model above
- [ ] Run the reconciler nightly against the APIs; compare its counts with the dashboards for one release before go-live

---

## 11. Technology options

| Component | Azure example | Alternatives |
|---|---|---|
| Webhook receiver | Azure Functions (HTTP trigger) | AWS Lambda + API Gateway; Cloud Run |
| Event bus | Azure Service Bus / Event Grid | Kafka; SQS/SNS; Pub/Sub |
| State store | Azure Database for PostgreSQL; Cosmos DB | Any relational or document database |
| Rules engine | Function or container service | Workflow engine; stream processor |
| API | Azure API Management in front of a container app | Any REST gateway |
| MCP server | Container app exposing the API as MCP tools | Local MCP server for pilots |
| Secrets | Azure Key Vault | Any secrets manager |
| Dashboards | Power BI / Grafana on the API | Any BI tool |
| IaC | Bicep / Terraform | Pulumi |

Start small: one release, one team, three event sources (work items, test runs, the release chat channel).
Then compare the live state with the plugin's pull-based report until they match.
