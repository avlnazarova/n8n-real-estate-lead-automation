# Real Estate Lead Capture, Qualification & CRM Handoff (n8n)

A production-style automation system for a real estate business, built entirely in [n8n](https://n8n.io) and developed with [Claude Code](https://claude.com/claude-code) using the [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) server for direct workflow management.

## What it does

1. **Captures leads** from Instagram/Facebook Lead Ads and website forms into Airtable (a staging database), deduplicating identity (Contacts) separately from individual inquiries (Leads) so a repeat customer's new inquiry never overwrites their history.
2. **Kicks off a WhatsApp conversation** the moment a lead lands, using Meta's official WhatsApp Business Cloud API (no third-party BSP).
3. **Qualifies the lead conversationally** with an AI agent that:
   - Answers property/neighborhood/company questions strictly grounded in a RAG knowledge base (Pinecone) — never guesses at facts like HOA fees or pricing.
   - Naturally extracts budget, timeline, and mortgage pre-approval status across the conversation via structured output.
   - Routes the lead to one of three deterministic outcomes — **Qualified**, **Nurture**, or continuing **Qualifying** — computed from the captured fields rather than trusted to a single LLM judgment call.
4. **Hands off to a human** (email alert to the territory-assigned agent) whenever the lead explicitly asks for one, with a fire-once-until-resolved guard so it doesn't spam on every follow-up message.
5. **Pushes qualified leads to Zoho CRM**, deduplicated per-inquiry (not per-person) via a custom field, with retry-on-failure and a fallback alert if the push still fails.
6. **Enrolls unqualified-for-now leads in a nurture sequence** with a scheduled drip follow-up.
7. **Catches and alerts on any workflow failure** system-wide via a shared Error Trigger workflow.

## Architecture

| Workflow | Role |
|---|---|
| `meta-lead-ads-intake` | Instagram/Facebook Lead Ads → normalized lead |
| `website-form-intake` | Website form webhook → normalized lead |
| `upsert-lead-to-airtable` | Shared sub-workflow: Contact + Lead upsert (identity vs. inquiry split) |
| `whatsapp-kickoff-conversation` | New Lead → first WhatsApp message |
| `qualification-agent` | The core AI agent: RAG Q&A, qualification, Nurture routing, human handoff, Zoho trigger |
| `push-qualified-lead-to-zoho-crm` | Zoho CRM lead creation/update sub-workflow |
| `enroll-lead-in-nurture` | Sets follow-up scheduling fields on Nurture entry |
| `nurture-drip-scheduler` | Cron-based scan for leads due a nurture touch |
| `rag-ingestion-real-estate-docs` | Google Drive → chunked, embedded, indexed into Pinecone (listings, neighborhood guides, company docs) |
| `error-trigger-system-alert` | Catch-all error notification, wired to every workflow above |

## Notable engineering decisions

- **Contacts vs. Leads schema split** — upserting by phone number alone would conflate a person's identity with a single inquiry, silently merging a second unrelated inquiry into the first. Contacts (identity, matched by phone) and Leads (one row per inquiry, matched by a generated ID) are kept separate.
- **RAG grounding, not RAG suggestion** — the agent's system prompt requires every factual claim about a property, fee, or policy to come from a tool call result; it's explicitly instructed to say "let me check" rather than estimate.
- **Deterministic status routing over LLM self-report** — qualification and Nurture status are computed from the structured fields the model already extracts (timeline, pre-approval), not from an additional independent judgment call, so the routing is auditable and can't silently drift between conversation turns.
- **Fire-once guards on every side-effecting branch** — Zoho pushes, handoff alerts, and Nurture enrollment all compare current vs. prior persisted state before firing, so a retried or duplicated execution can't create duplicate CRM leads or spam alert emails.
- **Per-inquiry CRM deduplication** — Zoho's upsert is matched on a custom field carrying the same per-inquiry ID used in Airtable, not email, so a customer's new inquiry a year later creates a new CRM lead instead of overwriting the old one.

## Status

Built and tested end-to-end against a live self-hosted n8n instance. A few items are intentionally left for future work: the Meta intake doesn't yet resolve territory from ad/form context, the nurture drip message uses a placeholder WhatsApp template pending Meta template approval, and the RAG ingestion trigger is left inactive pending a decision on continuous document sync.

## About this repo

The `workflows/` directory holds point-in-time JSON exports of each workflow — a rollback baseline, not the live system (which runs on n8n itself). This project was built interactively with Claude Code driving n8n via MCP tools: designing the architecture, wiring nodes, debugging real API/data issues, and iterating based on live test conversations.
