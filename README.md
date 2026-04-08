# Jira ↔ Siebel CRM: Enterprise Bidirectional Integration

> **Architecture:** 100% Serverless · **Language:** Python 3.11 · **Runtime:** Bitbucket Pipelines

A production-grade, serverless integration between **Siebel CRM** and **Jira Cloud** — synchronizing service requests bidirectionally in real time, with no dedicated server or polling infrastructure.

---

## Business Problem

The commercial team registered service requests in **Siebel CRM**, while the delivery team worked exclusively in **Jira**. There was no connection between the two systems.

The result: manual handoffs, duplicated data entry, lost traceability, and delayed responses — because neither team had visibility into the other's system.

**Business rule:** Activities are **created only in Siebel**. Jira only **updates** existing activities. This preserves CRM as the system of record for client-facing data.

**Impact after implementation:**
- Eliminated all manual data duplication between commercial and delivery teams
- Real-time bidirectional sync: Siebel → Jira (creation) and Jira → Siebel (updates)
- 27+ CRM fields mapped and synchronized automatically
- Full attachment sync in both directions
- Zero dedicated infrastructure — entirely serverless

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 JIRA → SIEBEL (update)                  │
│                                                         │
│  Jira Cloud                Bitbucket            Siebel  │
│  ┌──────────┐   API POST   ┌──────────┐  PUT   ┌─────┐ │
│  │  Jira    │─────────────►│ Pipeline │───────►│ CRM │ │
│  │Automation│  (issue key) │jira-to-  │        │ API │ │
│  │  Rule    │              │siebel    │        │     │ │
│  └──────────┘              └──────────┘        └─────┘ │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                 SIEBEL → JIRA (create)                  │
│                                                         │
│  Siebel          Bitbucket              Jira Cloud      │
│  ┌──────┐  API   ┌──────────┐  POST     ┌──────┐       │
│  │ CRM  │───────►│ Pipeline │──────────►│ Jira │       │
│  │      │(actID) │siebel-to-│           │ API  │       │
│  │      │        │jira      │           │  v3  │       │
│  └──────┘        └──────────┘           └──────┘       │
└─────────────────────────────────────────────────────────┘
```

**Why serverless?** No dedicated server was available. Bitbucket Pipelines acts as an on-demand executor — triggered by Jira Automation or Siebel webhooks, it runs the Python script and terminates. No infrastructure to maintain.

---

## Data Flow

### Siebel → Jira (ticket creation)

1. Analyst creates a service request in Siebel CRM
2. Siebel fires a request to Bitbucket Pipelines API
3. Pipeline `siebel-to-jira` starts
4. Python script fetches activity data from Siebel (GET)
5. Maps 27+ CRM fields to Jira fields
6. Creates or updates Jira issue (POST/PUT)
7. Syncs attachments if present

### Jira → Siebel (status and field updates)

1. Delivery team updates the Jira issue
2. **Jira Automation** detects the change (Issue Updated rule)
3. Automation sends a **Web Request** to Bitbucket Pipelines API
4. Pipeline `jira-to-siebel` starts
5. Script fetches issue from Jira (GET)
6. Maps Jira fields → Siebel fields
7. Updates Siebel activity (PUT)
8. Syncs attachments if present

---

## Anti-Loop System (5 Layers)

Bidirectional integrations risk infinite loops: A updates → B syncs → A detects change → syncs back → repeat. This solution implements a **5-layer LoopGuard** engine — each layer works independently, and any single layer is enough to stop the loop:

| Layer | What it checks | Verdict if detected | Speed |
|---|---|---|---|
| 1 | Integration service account as event author | `SKIP_SELF_ORIGIN` | ⚡ Instant |
| 2 | Origin label/marker on the record | `SKIP_ORIGIN_LABEL` | ⚡ Instant |
| 3 | Idempotency key (event already processed) | `SKIP_IDEMPOTENT` | Fast |
| 4 | Empty changelog (no real changes) | `SKIP_NO_CHANGE` | Fast |
| 5 | Existing sync mapping (update vs create) | Routes to UPDATE | DB lookup |

**Layer 1** — When the integration creates an issue in Jira, the event carries the service account's ID. On the next webhook, the script compares the actor ID against the known integration account — if they match, the event is discarded immediately.

**Layer 2** — Records created by the integration are tagged with an origin label (e.g., `synced_from_siebel` on the Jira side). Incoming webhooks for tagged records are discarded as echoes.

**Edge cases handled:**
- Race conditions (two webhooks for the same event arrive simultaneously) → Layer 3
- Automatic retries from Jira/Siebel → Layer 3
- Manual edits on the destination record → Layers 1+2 identify it's not the bot
- Cascading updates after sync → Layer 1

---

## Tech Stack

- **Jira Automation** — Send Web Request (event trigger)
- **Bitbucket Pipelines** — serverless runtime
- **Python 3.11** — sync engine, API clients, LoopGuard, field mapper
- **Jira REST API v3** — issue CRUD, transitions, attachments
- **Siebel REST API** — activity CRUD
- **FastAPI** — maintained for compatibility (not active in production)
- **pytest** — 66 automated tests

---

## Project Structure

```
jira-siebel-integration/
├── api_clients/
│   ├── base_client.py          # HTTP base client (retry, pagination, rate limit)
│   ├── jira_client.py          # Jira Cloud REST API v3 client
│   └── siebel_client.py        # Siebel CRM client (abstraction layer)
├── config/
│   ├── settings.py             # Config via environment variables
│   ├── field_mapping.py        # Mapping loader
│   └── field_mapping.yaml      # Jira ↔ Siebel field mapping (configurable)
├── models/
│   ├── ticket.py               # Unified model + SourceSystem enum
│   ├── comment.py              # Comment model
│   └── sync_record.py          # Sync record
├── services/
│   ├── event_handler.py        # Event-driven processor
│   ├── ticket_service.py       # Ticket sync + origin label injection
│   ├── comment_service.py      # Comment sync
│   ├── conflict_resolver.py    # Conflict resolution strategy
│   └── field_mapper.py         # Bidirectional field mapping
├── utils/
│   ├── loop_guard.py           # LoopGuard — 5-layer anti-loop engine
│   ├── webhook_security.py     # HMAC-SHA256 / Bearer Token validation
│   ├── retry.py                # Exponential backoff retry
│   ├── idempotency.py          # Idempotency store (prevents duplicates)
│   ├── dead_letter.py          # Dead-letter queue for failed records
│   └── sanitizer.py            # Input validation and sanitization
├── pipelines/
│   ├── sync_jira_to_siebel.py  # Jira → Siebel pipeline script
│   └── sync_siebel_to_jira.py  # Siebel → Jira pipeline script
├── tests/                      # 66 automated tests
├── main.py                     # CLI entry point
├── bitbucket-pipelines.yml
└── requirements.txt
```

---

## Reliability Features

| Feature | Implementation |
|---|---|
| **Exponential backoff retry** | All API calls retried on transient failures |
| **Dead-letter queue** | Failed records saved to `dead_letter/` for analysis |
| **Idempotency** | Each event has a unique key — safe to rerun without duplicates |
| **Configurable conflict resolution** | `SYNC_CONFLICT_PRIORITY`: `jira`, `siebel`, or `latest` |
| **Configurable field mapping** | `field_mapping.yaml` — no code changes needed |
| **HMAC-SHA256 webhook validation** | Jira webhooks validated before processing |
| **Bearer token validation** | Siebel webhooks authenticated |
| **Structured logging** | JSON/readable logs with per-event status |

---

## Automated Tests (66 tests)

| Test file | Count | Coverage |
|---|---|---|
| `test_loop_guard.py` | 14 | All 5 layers for both Jira and Siebel, layer priority |
| `test_webhook_security.py` | 6 | HMAC valid/invalid/missing, Bearer valid/invalid/missing |
| `test_webhooks.py` | 6 | FastAPI endpoints, health check |
| `test_sync_service.py` | ~12 | EventHandler (loop skips, genuine processing) |
| `test_jira_client.py` | ~10 | Jira CRUD + origin label injection |
| `test_siebel_client.py` | ~10 | Siebel CRUD + origin marker |
| `test_field_mapper.py` | ~8 | Bidirectional field and status mapping |

```bash
# Run all tests
python -m pytest tests/ -v

# Run with coverage
python -m pytest tests/ --cov=. --cov-report=term-missing
```

---

## Environment Variables

| Variable | Description | Secured |
|---|---|---|
| `JIRA_URL` | Jira base URL | No |
| `JIRA_EMAIL` | Service account email | No |
| `JIRA_TOKEN` | Jira API token | ✅ Yes |
| `JIRA_PROJECT_KEY` | Jira project key | No |
| `JIRA_WEBHOOK_SECRET` | HMAC-SHA256 secret for webhook validation | ✅ Yes |
| `JIRA_INTEGRATION_USER_ID` | Service account ID (anti-loop filter) | No |
| `SIEBEL_BASE_URL` | Siebel API base URL | No |
| `SIEBEL_API_KEY` | Siebel API key | ✅ Yes |
| `SIEBEL_USER` | Siebel auth username | No |
| `SIEBEL_WEBHOOK_TOKEN` | Bearer token for Siebel webhook validation | ✅ Yes |
| `SIEBEL_INTEGRATION_USER` | Siebel service account username (anti-loop) | No |
| `SYNC_CONFLICT_PRIORITY` | Conflict strategy: `jira`, `siebel`, `latest` | No |

---

## Local Usage

```bash
# Jira → Siebel: update Siebel from a Jira issue
python main.py jira-to-siebel --issue PROJ-123

# Siebel → Jira: create/update Jira issue from a Siebel activity
python main.py siebel-to-jira --activity 1-XXXXXXX
```

---

## Dependencies

```
fastapi==0.133.1
uvicorn==0.41.0
requests==2.32.5
python-dotenv==1.2.1
pydantic==2.12.5
urllib3==2.6.3
```
