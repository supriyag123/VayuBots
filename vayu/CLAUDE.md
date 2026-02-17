# CLAUDE.md — Vayu Platform: Standing Instructions for Claude Code

> This file is read automatically by Claude Code on every session.
> Do not remove or modify without architectural review.
> Last updated: February 2026 | Branch: vayu2

---

## 1. What This Project Is

**Vayu** is the codebase for a **Human-Managed AI Workforce Agency** — a platform that runs
operational workflows on behalf of SME clients. We do not build SaaS tools. We run work.

The platform takes operational responsibility for outcomes. AI drafts. Humans approve. Nothing
executes without an approval gate.

---

## 2. Current State (vayu / main) — What Actually Exists

### Airtable Tables (the current "database")
- **Clients** — firm config, brand voice, auth tokens (FB/IG/LinkedIn), approval mode, WhatsApp phone
- **Ideas** — content ideas per client. Fields: Headline, Summary, Source Type, Priority, Status, Quality Score, Curation Notes, Embedding, Image URL
- **Posts** — drafted social posts. Fields: Caption, Hashtags, CTA, Channel, image_url, link_url, Approval Status, Publish Status, Scheduled At, Likes, Shares, Comments, Embedding
- **Analytics** — post performance data
- **Jobs** — background job tracking (status, errors, result summaries)

### Three CrewAI Agents
1. **idea_agent.py** — Content Idea Curator. Uses OpenAI embeddings (text-embedding-3-small) for
   semantic similarity against post history. Tools: fetch ideas, get brand info, get performance
   history, compare idea to history, update idea score. LLM: gpt-4o-mini.

2. **post_agent.py** — Post Creator. Creates 3 variants per idea (emotional, informational, FOMO),
   evaluates each, picks winner. Gets images (scrape then DALL-E fallback). Saves to Airtable.
   Creates Facebook + Instagram posts per idea. LLM: gpt-4o-mini.

3. **publisher_agent.py** — Publisher. Fetches approved posts, checks scheduled time, calls
   social APIs (FB/IG/LinkedIn) directly, marks published in Airtable. Has surrogate emoji
   handling, bad image detection with AI fallback. LLM: gpt-4o-mini.

### Workflow (karna.py — KarnaMarketingCrew)
```
run_idea_curation()    → Crew([idea_agent], [curation_task])
run_post_creation()    → Crew([post_agent], [post_task])
run_publishing()       → Crew([publisher_agent], [publishing_task])
run_full_workflow()    → curation → post creation → publishing (sequential)
```
Also supports: multi-client batch runs across all active clients.

### Approval Flow (WhatsApp — whatsapp_router.py)
This IS a human-in-the-loop system already, but implemented as a stateful WhatsApp chatbot:
- State machine: menu → awaiting_idea → awaiting_image → curating → show_posts → post_selected → update_pending
- **In-memory state only** (PENDING_IDEAS dict — lost on restart, not persisted)
- GPT-4o-mini used as intent parser for unrecognised commands
- Background threads (threading.Thread) for slow post creation — no retry, no observability
- Twilio API for sending async follow-up messages
- Commands: show, all, new, report, analytics, approve N, update, publish

### FastAPI Server (server/main.py)
Twilio webhook at `/whatsapp`. Also exposes:
- `/api/karna/full_workflow` — sync
- `/api/karna/full_workflow_async` — background task
- `/api/karna/create_posts_all_async`, `/publish_all_async`, `/curate_all_async` — all clients
- Job status tracked in Airtable Jobs table

### karna_flow.py — Public API Layer
Wrapper functions used by WhatsApp router, web forms, and CLI:
`curate_only`, `create_posts_only`, `publish_only`, `full_workflow`, `submit_client_input`,
`list_top_posts`, `list_all_pending_posts`, `approve_and_publish_post`,
`update_post_caption`, `update_post_image_url`, `get_post_by_id`

### Known Tech Debt in v1
- WhatsApp state is in-memory (PENDING_IDEAS dict) — lost on server restart
- Background threads — no retry, no persistence, no observability
- Airtable doing too many jobs: task store, config store, job tracker, analytics
- No approval_id concept — approval is just an Airtable field status change
- Direct social API calls in publisher_agent (no connector bus abstraction)
- OpenAI hardcoded throughout — no LLM abstraction layer
- Embeddings stored as comma-separated strings in Airtable (fragile)
- Unreachable code after `return result` in `run_post_creation`

---

## 3. Target State (vayu2 branch — active refactor)

Same capabilities. New infrastructure. Same Karna.

### What Changes
| v1 (current) | v2 (target) |
|---|---|
| CrewAI `idea_agent.py` | Krishna playbook: `playbooks/karna/content_ideas_v1.yaml` |
| CrewAI `post_agent.py` | Krishna playbook: `playbooks/karna/draft_post_v1.yaml` |
| CrewAI `publisher_agent.py` | Brahma connector call (after approval) |
| `tasks.py` prompt text | Becomes the reasoning steps in YAML playbooks |
| `karna_flow.py` | Brahma task engine + RQ workers |
| `tools/airtable_utils.py` | PostgreSQL via SQLAlchemy (same function signatures where possible) |
| `tools/social_publishers.py` | `app/connectors/facebook.py`, `instagram.py`, `linkedin.py` |
| `handlers/whatsapp_*.py` | Brahma approval workflow (persisted, not in-memory) |
| `jobs/karna_jobs.py` | Redis + RQ workers (persisted, observable) |
| `server/main.py` | `app/main.py` (restructured routers) |
| Airtable | PostgreSQL (same data model, proper schema) |
| threading.Thread | Redis RQ workers |
| In-memory state (PENDING_IDEAS) | PostgreSQL sessions table |
| OpenAI gpt-4o-mini | Claude (primary) via Krishna gateway |

### What Stays
- FastAPI framework
- Twilio/WhatsApp interface (approval channel, backed by proper state)
- Social API integrations (FB, IG, LinkedIn — same APIs, wrapped in connector bus)
- Tone matching, variant creation, image scraping/generation logic
- Multi-client support
- The 3-step workflow: curate → create → publish

---

## 4. The Platform Architecture (Non-Negotiable)

```
Layer 5  — Industry Solutions       (config only — playbooks + tone guides)
Layer 4  — Workforce Modules        (end-to-end workflows e.g. Karna social module)
Layer 3  — Reusable Core Services   (Brahma task engine, Krishna AI gateway, connectors)
Layer 2  — AI Reasoning Layer       (YAML playbooks, prompt chains, output schemas)
Layer 1  — Platform Layer           (FastAPI, PostgreSQL, Redis/RQ, S3, Auth)
Layer 0  — Foundation               (security, multi-tenancy, cost control)
```

---

## 5. Two Core Agents (Platform Infrastructure)

### Brahma — Workforce Orchestration Layer
- Owns the **task engine** (state machine — replaces Airtable status field updates)
- Owns the **approval workflow** (replaces WhatsApp in-memory state + Airtable approval fields)
- Owns the **connector bus** (all social API calls go through Brahma — never direct)
- Owns the **audit log** (replaces print() statements and Airtable Jobs table)
- Owns **multi-tenancy** (firm_id on everything — replaces Airtable client_id)
- Location: `app/services/task_engine.py`, `app/services/approval_workflow.py`,
  `app/routers/tasks.py`, `app/routers/approvals.py`, `app/routers/connectors.py`

### Krishna — AI Reasoning Engine
- Owns the **AI Gateway** (LLM abstraction — replaces direct openai SDK calls)
- Owns the **Playbook Executor** (loads + runs YAML playbooks — replaces CrewAI)
- Owns the **Output Validator** (schema validation before returning to Brahma)
- Owns **cost tracking** per firm per task (currently zero cost tracking in v1)
- Location: `app/services/ai_gateway.py`, `app/services/playbook_loader.py`,
  `app/services/cost_tracker.py`, `app/routers/ai.py`

---

## 6. Absolute Rules — Never Violate These

```
RULE 1: AI never executes actions directly.
        Krishna produces drafts. Brahma gates them. Humans approve. Then connectors execute.
        publisher_agent calling social APIs directly must be eliminated in Phase 5.

RULE 2: firm_id on every database table. No exceptions.
        Every query must filter by firm_id first.
        The Airtable client_id becomes firm_id in PostgreSQL.

RULE 3: Agents never call external APIs directly.
        All connector calls (LinkedIn, Facebook, Instagram) go through Brahma's
        connector bus. A valid approval_id is required before any connector executes.
        publish_to_facebook / publish_to_instagram must be wrapped, not called directly.

RULE 4: No direct database writes from agents or Krishna.
        Krishna returns structured output to Brahma. Brahma writes to the database.

RULE 5: Every state change produces an audit log entry.
        Replaces current print() statements and Airtable status field mutations.

RULE 6: Playbooks are YAML config, not Python code.
        The task descriptions in tasks.py (the multi-paragraph prompts) become
        reasoning steps in YAML playbooks. Logic can be updated without deployment.

RULE 7: Cost must always be attributed.
        Every LLM call logs: firm_id, task_id, model, input_tokens, output_tokens, cost_usd.
        v1 has zero cost tracking — this must be added in Phase 3.

RULE 8: State must be persisted. Never in-memory only.
        Replace PENDING_IDEAS dict and threading.Thread with PostgreSQL + RQ workers.
        Server restarts must not lose pending work.
```

---

## 7. Airtable → PostgreSQL Data Model Mapping

Use these Airtable field names as reference when building PostgreSQL models.

```
Airtable: Clients         → PostgreSQL: firms
  id                      → id (UUID)
  Name                    → name
  Status                  → status
  Tone/Style              → brand_voice
  Instructions            → instructions
  Channels                → preferred_channels (JSONB array)
  Approval Mode           → approval_mode ('auto' | 'manager')
  Owner Email             → approver_email
  WhatsApp Phone          → whatsapp_phone
  Auth (JSON field)       → social_auth (JSONB) — FB/IG/LinkedIn tokens

Airtable: Ideas           → PostgreSQL: content_ideas
  id                      → id (UUID)
  Client (linked record)  → firm_id (FK → firms)
  Headline                → headline
  Summary                 → summary
  Source Type             → source_type
  Status                  → status ('new'|'curated'|'processed')
  Priority                → priority ('high'|'medium'|'low')
  Quality Score           → quality_score (INT)
  Curation Notes          → curation_notes
  Embedding               → embedding (JSONB for now — vector DB in Phase 4)
  Image URL               → image_url
  Source URL              → source_url

Airtable: Posts           → PostgreSQL: tasks (module='social_post')
  id                      → id (UUID)
  Client (linked)         → firm_id (FK → firms)
  Idea (linked)           → idea_id (FK → content_ideas)
  Caption                 → metadata->>'caption'
  Hashtags                → metadata->>'hashtags'
  CTA                     → metadata->>'cta'
  Channel                 → metadata->>'channel'
  image_url               → metadata->>'image_url'
  link_url                → metadata->>'link_url'
  Approval Status         → state (maps to task states)
  Publish Status          → state (maps to task states)
  Scheduled At            → due_at (TIMESTAMPTZ)
  Quality Score           → metadata->>'quality_score'
  Likes/Shares/Comments   → metadata->>'engagement' (JSONB)
  Platform Post ID        → metadata->>'platform_post_id'

Airtable: Jobs            → PostgreSQL: tasks + task_events
  Already maps cleanly — the Jobs table is replaced by the task audit trail
```

---

## 8. Refactor Phases (Do Not Skip Ahead)

Complete each phase fully before starting the next. Each phase must be deployable.

```
PHASE 1 — Data Layer (replace Airtable with PostgreSQL)
  Goal: Same Karna behaviour, different data store.
  - Build SQLAlchemy models: firms, content_ideas, tasks, approvals, audit_log
  - Build Alembic migrations
  - Write db_utils.py to replace airtable_utils.py (same function signatures)
  - Swap pyairtable calls for SQLAlchemy queries throughout
  - firm_id on every table, every query
  - Keep CrewAI agents completely untouched in this phase
  ✓ Done when: airtable_utils.py is no longer imported anywhere in the codebase

PHASE 2 — Task Engine (introduce Brahma)
  Goal: Work flows through a state machine, not Airtable field updates.
  - Build task_engine.py (states: created→assigned→in_progress→awaiting_approval→completed/escalated)
  - Build approval_workflow.py (replaces Approval Status field logic)
  - Replace threading.Thread background jobs with Redis + RQ workers
  - Replace in-memory PENDING_IDEAS dict with PostgreSQL sessions table
  - Replace Airtable Jobs table with task_events audit log
  ✓ Done when: no threading.Thread anywhere, no in-memory-only state

PHASE 3 — AI Layer (introduce Krishna)
  Goal: All LLM calls go through Krishna gateway.
  - Build ai_gateway.py (Claude primary, GPT-4 fallback, structured output)
  - Build playbook_loader.py (loads YAML from playbooks/ at runtime)
  - Convert tasks.py prompt text into YAML playbooks in playbooks/karna/
  - Replace CrewAI agents with playbook-driven Krishna calls
  - Add cost tracking per firm per task
  ✓ Done when: no crewai, no langchain, no direct openai SDK calls anywhere

PHASE 4 — Approval Layer (formalise human-in-the-loop)
  Goal: No social post publishes without a valid approval_id.
  - Persist WhatsApp approval flow state in PostgreSQL (not in-memory)
  - Approval records stored in approvals table
  - Publisher can only execute with a confirmed approval_id
  ✓ Done when: publisher is blocked without approval_id; WhatsApp state survives restart

PHASE 5 — Connector Bus (wrap all social API calls)
  Goal: No direct social API calls outside app/connectors/
  - Wrap publish_to_facebook, publish_to_instagram, publish_to_linkedin into connector classes
  - All connector calls require: task_id, firm_id, approval_id
  - All connector calls produce audit log entries
  ✓ Done when: social_publishers.py is deleted, all calls go through app/connectors/
```

---

## 9. Target Directory Structure (vayu2)

```
vayu/
  app/
    main.py                          # FastAPI entrypoint
    routers/
      tasks.py                       # Brahma task API
      approvals.py                   # Approval workflow API
      ai.py                          # Krishna AI gateway API
      connectors.py                  # Connector bus API
      audit.py                       # Audit trail API
      whatsapp.py                    # Twilio webhook (moved from server/main.py)
    services/
      task_engine.py                 # Brahma state machine
      policy_engine.py               # Guardrail enforcement
      ai_gateway.py                  # LLM abstraction (Claude primary)
      playbook_loader.py             # Loads YAML playbooks at runtime
      cost_tracker.py                # Per-firm cost attribution
      approval_workflow.py           # Human review queue management
    connectors/
      facebook.py                    # Replaces publish_to_facebook()
      instagram.py                   # Replaces publish_to_instagram()
      linkedin.py                    # Replaces publish_to_linkedin()
      google_business.py
    models/
      firm.py                        # firms table (replaces Clients in Airtable)
      content_idea.py                # content_ideas table (replaces Ideas)
      task.py                        # tasks table (replaces Posts + Jobs)
      approval.py                    # approvals table
      audit.py                       # audit_log table
      session.py                     # sessions table (replaces PENDING_IDEAS dict)
    workers/
      karna_worker.py                # RQ worker (replaces threading.Thread)
  playbooks/
    karna/
      content_ideas_v1.yaml          # Replaces idea_agent task description
      draft_post_v1.yaml             # Replaces post_agent task description
      engagement_response_v1.yaml
      schedule_content_v1.yaml
    generic/
      classify_inbound_v1.yaml
      escalation_detect_v1.yaml
  migrations/                        # Alembic DB migrations
  tests/
  docker-compose.yml
  requirements.txt
  .env.example
```

---

## 10. Tech Stack

| Component | v1 (remove) | v2 (target) |
|---|---|---|
| API Backend | FastAPI (keep) | FastAPI (restructured) |
| Database | Airtable via pyairtable | PostgreSQL via SQLAlchemy + Alembic |
| Job Queue | threading.Thread | Redis + RQ |
| Primary LLM | OpenAI gpt-4o-mini | Claude (Anthropic) via Krishna |
| Secondary LLM | — | GPT-4 (configurable fallback) |
| Orchestration | CrewAI + LangChain | YAML playbooks via Krishna |
| Embeddings | OpenAI text-embedding-3-small | Keep for now — revisit in Phase 4 |
| WhatsApp State | In-memory PENDING_IDEAS | PostgreSQL sessions table |
| Social APIs | Direct calls in publisher_agent | Via connector bus only |
| Deployment | Render | Render (unchanged) |

### Packages to Remove
- crewai, crewai-tools
- langchain, langchain-core, langchain-community, langchain-openai, langsmith
- pyairtable

### Packages to Add
- anthropic
- sqlalchemy, alembic, psycopg2-binary
- redis, rq
- pyyaml

---

## 11. How to Work With This Codebase

- **Before writing any new file:** check which layer it belongs to
- **Before calling any external API:** route it through the connector bus
- **Before any LLM call:** use the AI gateway — never call Anthropic/OpenAI SDK directly
- **Before writing any record:** ensure firm_id is present
- **Before publishing anything:** ensure a valid approval_id exists
- **When touching airtable_utils.py:** you are in Phase 1 — replace, do not extend
- **When in doubt:** refer back to this file

---

*This file is the source of truth for build decisions in this repo.
If a decision contradicts this file, this file wins unless explicitly updated.*
