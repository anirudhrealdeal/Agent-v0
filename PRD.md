# Deal Sourcing & Pipeline Intelligence System — PRD v0.1

**Owner:** Anirudh (analyst)
**Date:** 2026-05-18
**Status:** v0.1 — locked for sprint kickoff

---

## 1. Executive Summary

A built-from-scratch internal platform that does three jobs for an early-stage Vertical AI VC firm in Healthcare, Life Sciences, and Financial Services:

1. **Sources** investment candidates from deep public-data ingestion, warm inbound, and thesis-led outbound — missing no public signal.
2. **Evaluates** them through a tiered AI pipeline (triage → enrichment → on-demand deep-dive) that produces structured investor-parameter data and, on demand, full bull/bear investment briefs.
3. **Prioritizes** them inside a purpose-built lightweight VC CRM so 1–2 analysts can work the pipeline and ~5–15 partners/stakeholders have read visibility.

The differentiator is the **AI sourcing & enrichment layer**, not the CRM mechanics. The CRM is intentionally narrow in v1.

## 2. Goals & Non-Goals

**Goals (v1)**
- Comprehensive ingestion across all named public sources; zero source omitted.
- A maintained set of sub-vertical theses against which incoming candidates are tagged and routed.
- An LLM triage layer that kills ≥70% of inbound before human review.
- A structured enrichment packet (investor-parameter schema) generated automatically for triage survivors.
- An on-demand deep-dive that produces a bull/bear investment brief per company.
- A lean web CRM (companies, people, pipeline stages, notes, reminders) with Editor vs Viewer roles.
- Designed for 50–500 candidates/week with 2× headroom.

**Non-goals (v1)**
- Paid database integration (PitchBook, Crunchbase, CB Insights) — v2.
- Relationship/network graph and reporting dashboards — v2.
- Gmail/Calendar sync — v2.
- Mobile app — v2+.
- Multi-tenant / external-LP-facing portal — out of scope.

## 3. Users & Roles

| Role | Headcount | Capabilities |
|---|---|---|
| **Editor (Analyst)** | 1–2 | Triage, enrich, deep-dive, edit any row, manage theses, manage stages, take notes, set reminders. |
| **Viewer (Partner / IC member / Stakeholder)** | 5–15 | Read everything, comment on rows, flag rows for deep-dive. Cannot edit pipeline state or notes. |

Auth: Google SSO via Supabase. RBAC enforced at the API and row level (RLS in Postgres).

## 4. Vertical & Thesis Model

Three top-level verticals are always in scope: **Healthcare**, **Life Sciences**, **Financial Services**.

Within each, Editors maintain an active list of sub-vertical theses. Each thesis is:

```
thesis_id, vertical, title, description, keywords[], must_have[], must_not[],
champion, status (active|paused|retired), last_reviewed_at, next_review_at
```

Theses drive (a) targeted outbound search, (b) triage routing, (c) the analyst's daily work queue. The starter list is in `theses.seed.json` — 12 candidates pre-drafted; the team keeps 6–8 in a Phase 0 workshop.

## 5. End-to-End Workflow

```
[ Ingestion ] → [ Triage (LLM) ] → [ Enrichment (LLM) ] → [ CRM pipeline ]
                                                              │
                                                  on-demand deep-dive
                                                              │
                                                      [ Bull/Bear memo ]
```

1. **Ingestion** runs on schedule and pushes raw candidates into a queue, deduped by (domain, normalized-name).
2. **Triage** (Haiku-class model) decides keep/kill in <2s and tags with matching thesis_ids. Kills are logged with reason.
3. **Enrichment** (Sonnet-class) fans out to source-specific extractors and produces a structured investor-parameter packet (§6).
4. The candidate lands in the CRM at stage `Sourced`. Editors advance it through stages.
5. When an Editor or Viewer flags a row, the deep-dive pipeline runs: bull agent + bear agent in parallel → reconciler → verify-citations → memo attached to the company record.

## 6. Investor-Parameter Schema (per company)

Schema flexes for sparse pre-seed vs rich Series A data. Required fields are minimal; everything else is nullable and confidence-scored.

```
company {
  id, legal_name, dba, website, hq_location, founded_year,
  vertical[], sub_vertical_tags[], thesis_matches[],
  one_liner, long_description,
  stage (pre-seed|seed|series_a|unknown),
  last_round { amount, date, lead, participants[], post_money },
  investment_sought { amount, target_use_of_funds },
  team [ { name, role, linkedin, prior_companies[], notable_signals[] } ],
  traction { arr?, customers_named[], pilots[], regulatory_milestones[] },
  defensibility { tech_moat_notes, ip_or_patents[], data_assets[], model_eval_links[] },
  vertical_fit_score (0-100, agent-computed, explainable),
  conviction (1-5, human-assigned),
  evidence [ { source_url, source_type, claim, fetched_at, agent_confidence } ],
  status, stage_owner, last_activity_at
}
```

Every claim cites an `evidence` row. The final verify-citations pass re-fetches each URL before any memo is shared.

## 7. Data Sources (v1 — Comprehensive, No Omissions)

**Regulatory & filings**
- SEC EDGAR (S-1, 10-K, 8-K, Form D)
- FDA 510(k), De Novo, PMA, Drug Approvals
- EMA / NICE / Health Canada feeds
- ClinicalTrials.gov
- USPTO (patents, applications)
- FinCEN / OCC / FINRA enforcement actions
- Federal Register (BIS export controls, HHS, CFPB)

**Company web & product**
- Company sites (sitemap crawl, blog/news/changelog)
- Product Hunt, Hacker News launches
- GitHub (org/repo creation, release velocity, star deltas)
- HuggingFace (model + dataset releases)
- arXiv / bioRxiv / medRxiv / SSRN (papers + authors → affiliations)

**Talent & hiring**
- LinkedIn job posts (via permitted feeds / aggregators)
- AngelList / Wellfound, YC Work-at-a-Startup
- Founder/exec LinkedIn changes (where permitted)

**News & social**
- Google News, Bing News
- Industry trades: STAT News, Endpoints, FierceBiotech, MedCity News, American Banker, PYMNTS, Risk.net
- Reddit (r/medicine, r/datascience, r/fintech, r/MachineLearning, etc.)
- Hacker News, Lobsters
- StockTwits, X/Twitter via permitted APIs/lists

**Accelerator & competition signal**
- YC, Techstars, NVIDIA Inception, AI Grant, Neo, South Park Commons cohorts
- Industry awards / pitch competitions

**Warm inbound capture**
- Forwarding mailbox (`deals@firm.com`) parsed by an agent into draft candidate rows for Editor approval.
- Webhook form on the firm site.

**Thesis-led outbound**
- Per active thesis, a scheduled agent runs structured web search + targeted source queries against the thesis's `must_have` / `must_not` constraints.

**Paid databases (v2):** PitchBook, Crunchbase, CB Insights, Tracxn, Dealroom, Specter.

## 8. System Architecture

```
┌────────────────────────────────────────────────────────────────┐
│  Frontend (Next.js on Cloudflare Pages)                        │
│  - Editor app: Kanban, row detail, notes, reminders, theses    │
│  - Viewer app: read-only views + comment + flag-for-deep-dive  │
└──────────────────────────┬─────────────────────────────────────┘
                           │ HTTPS / RPC
┌──────────────────────────▼─────────────────────────────────────┐
│  API (Cloudflare Workers + Hono)                               │
│  - Auth (Supabase / Google SSO) + RBAC                         │
│  - CRM CRUD                                                    │
│  - Pipeline orchestration endpoints                            │
└──────┬───────────────┬───────────────┬───────────────┬─────────┘
       │               │               │               │
       ▼               ▼               ▼               ▼
  ┌────────┐    ┌────────────┐  ┌──────────────┐  ┌──────────┐
  │Supabase│    │ CF Queues  │  │ Workers      │  │ R2       │
  │Postgres│    │ ingest /   │  │ ingestion +  │  │ memos,   │
  │+ Auth  │    │ triage /   │  │ triage /     │  │ decks,   │
  │        │    │ enrich /   │  │ enrich /     │  │ PDFs     │
  │        │    │ deepdive   │  │ deepdive     │  │          │
  └────────┘    └────────────┘  └──────┬───────┘  └──────────┘
                                       │
                                       ▼
                              ┌────────────────────┐
                              │ Anthropic Claude   │
                              │ Haiku  → triage    │
                              │ Sonnet → enrich    │
                              │ Opus   → deep-dive │
                              └────────────────────┘
                                       │
                                       ▼
                              ┌────────────────────┐
                              │ CF Vectorize       │
                              │ thesis ↔ candidate │
                              │ similarity         │
                              └────────────────────┘
```

**Scheduling:** Cloudflare Cron Triggers fire scheduled ingestion workers. Workers push to Queues; consumer workers do the LLM work and write to Postgres + R2.

**Observability:** Cloudflare Logs + Sentry + a lightweight internal pipeline-health view in the Editor app.

## 9. Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Compute / API / agents | Cloudflare Workers | Cheap, globally distributed, sub-100ms cold starts, ideal for many small agent + ingestion functions. |
| Job queue & fan-out | Cloudflare Queues | Native pairing with Workers; durable; cheap. |
| Scheduled crawling | Cloudflare Cron Triggers | Built-in scheduler; no separate cron infra. |
| Object storage | Cloudflare R2 | S3-compatible, zero egress fees. |
| Vector search | Cloudflare Vectorize | Native; powers thesis ↔ candidate matching. |
| Frontend hosting | Cloudflare Pages | Co-located with Workers; simple deploy. |
| Frontend framework | Next.js + Tailwind + shadcn/ui | Fast iteration, strong component ecosystem. |
| Database | Supabase (managed Postgres) + Supabase Auth | Relational schema fits CRM; bundled Google SSO + RLS for Editor/Viewer split. |
| LLM | Anthropic Claude API directly | Tiered: Haiku 4.5 triage → Sonnet 4.6 enrichment → Opus 4.7 deep-dive. Prompt caching keeps cost down. |
| Email ingestion | Cloudflare Email Routing → Worker | Native, free, parses forwarded founder emails into draft rows. |

**Verdict on Cloudflare:** Strong fit. Cloudflare Workers + Queues + R2 + Vectorize + Pages + Cron + Email Routing give ~80% of the platform on one vendor. Pair with Supabase for the relational DB.

**Verdict on Genspark:** Not a foundation for this system. Genspark is a consumer-facing AI super-agent for ad-hoc research; it lacks the structured-API, observability, and replay properties required for an investment-decision system. Optional future use: the agent layer could call Genspark as one of several search tools for thesis-led outbound discovery, but not as the primary engine.

## 10. CRM v1 Surface

- **Pipeline board (Kanban):** stages `Sourced → Triage Survivor → Enriched → First Meeting → Diligence → IC → Pass | Invested`. Drag-and-drop. Filter by thesis, vertical, owner.
- **Company detail view:** investor-parameter schema rendered as sections, with evidence links; people; notes timeline; reminders; attached memos.
- **Notes:** Markdown freeform + automatic activity events.
- **Reminders:** per-row, with email + in-app notification.
- **Theses manager:** Editor-only screen to add/edit/retire theses; live count of matching active candidates per thesis.
- **Viewer comment & flag:** Viewers can comment and click "Request deep-dive" — triggers the bull/bear pipeline.
- **Global search:** keyword + semantic (via Vectorize) over descriptions, notes, memos.

## 11. Rollout

### 11.0 Pre-Sprint Checklist — DO BEFORE DAY 1

These will block a fast deploy if not in place when the sprint starts:

- [ ] Cloudflare account (free tier OK to start; upgrade Workers Paid $5/mo for Queues + Cron)
- [ ] Supabase account + new project (free tier OK for prototype)
- [ ] Anthropic API key with billing attached
- [ ] Google Cloud project with OAuth 2.0 client ID/secret (for Supabase Google SSO) — *budget 30–60 min if you've never done this*
- [ ] GitHub repo created (private)
- [ ] `wrangler` CLI installed and `wrangler login` completed
- [ ] Node 20+ and `pnpm` (or npm) installed
- [ ] Decide on a default vertical to focus the prototype's first ingestion query (recommend: Healthcare — most public-data signal)
- [ ] Skip for now: custom domain (use `*.pages.dev`), email forwarding, Sentry, paid services

### 11.1 — 3-to-5 Day Sprint (Prototype) — PRIMARY FOCUS

Target: a deployed URL where you log in, an automated ingestion + triage loop drops fresh AI-vertical candidates onto a Kanban board, and you can manually move rows through stages. Editor-only, single user, no enrichment yet.

**Day 1 — Foundation (~3–4 hrs)**
- `pnpm create next-app` → push to GitHub.
- Supabase project: tables `companies`, `theses`, `triage_decisions`, `evidence`, RLS off for now (single-user prototype).
- Supabase Auth wired to Google SSO; one Editor account works.
- Cloudflare Pages connected to GitHub for auto-deploy.
- Empty Kanban renders at the deployed URL.
- *Done = you log into the live app with Google and see an empty board.*

**Day 2 — Ingestion worker (~3–4 hrs)**
- One Cloudflare Worker, scheduled via Cron, pulls Google News RSS for queries like `"AI" healthcare site:*.com when:7d` (RSS endpoint: `https://news.google.com/rss/search?q=...`).
- Worker parses RSS, dedupes by URL, writes new items to a `raw_inbox` table.
- Cloudflare Queue (`triage-queue`) receives a message per new item.
- *Done = within an hour of deploying, new rows appear in `raw_inbox`.*

**Day 3 — Triage worker (~3–4 hrs)**
- Consumer Worker reads from `triage-queue`, calls Anthropic Claude Haiku with a structured prompt:
  - Inputs: article title, snippet, URL, and the seeded thesis list (loaded from `theses.seed.json`).
  - Output (JSON): `{ keep: bool, company_name, website, one_liner, vertical, thesis_matches[], kill_reason? }`.
- On `keep: true`: upsert `companies` row at stage `Sourced`, link an `evidence` row, link `thesis_matches`.
- On `keep: false`: write to `triage_decisions` with `kill_reason`.
- *Done = real candidates appear on the Kanban with thesis tags and a source-article link.*

**Day 4 — UX polish + seed (~3–4 hrs)**
- Load the 12-thesis seed (`theses.seed.json`) into the `theses` table.
- Company detail page: shows triage reasoning, thesis matches, evidence article, ability to move stages (button-based; drag-drop is v1).
- Filter on the board by vertical and thesis.
- A "Flag for follow-up" button that just routes the row to a high-priority stage (no deep-dive agent yet).
- *Done = you can demo a real end-to-end flow.*

**Day 5 — Demo prep + buffer (~2–3 hrs)**
- One end-to-end test from RSS pull to staged candidate.
- Triage prompt iteration on 10 real examples — tune for precision.
- README with env vars, deploy steps, and known limitations.
- *Done = shareable URL + a 5-minute demo script.*

**Total: ~15–18 hours over 5 evenings.**

### 11.2 — Path from Prototype to v1 (next ~3 months, part-time)

Once the prototype is live, layer in:

1. **Multi-user + Editor/Viewer roles** (Supabase RLS, invite flow).
2. **People records** (founders) + linkage to companies.
3. **Notes + reminders + comments.**
4. **More ingestion sources**: GitHub, FDA (or SEC EDGAR), HuggingFace, arXiv/bioRxiv, ClinicalTrials.gov, accelerator feeds, industry trades, Reddit/HN, hiring.
5. **Enrichment layer**: Sonnet prompt per-source produces the full investor-parameter packet on triage survivors. Vectorize for semantic thesis matching.
6. **Email forwarding inbox** for warm inbound.
7. **Thesis manager UI** (replace static seed).

### 11.3 — v1.5 (Deep-Dive Pipeline)

- Bull / bear / reconciler / verify-citations chain mirroring your existing equities `/thesis` flow.
- Memos stored in R2 and rendered in the company detail view.
- "Request deep-dive" button replaces "Flag for follow-up."

### 11.4 — v2

Network graph, reporting dashboards, Gmail/Calendar sync, paid databases (PitchBook/Crunchbase/Tracxn), Slack app, mobile read view.

## 12. Success Metrics (post-v1)

- **Coverage:** % of "discovered post-hoc" deals the system would have surfaced — sampled monthly audit.
- **Triage precision:** ≥60% of survivors are agreed by Editor to be worth enrichment.
- **Triage recall:** ≥95% of kills are confirmed correct by sampled human review.
- **Analyst leverage:** median time from candidate-arrival to Editor decision ≤5 min (kill) / ≤30 min (first-meeting decision).
- **Time-to-memo:** median wall-clock for a flagged deep-dive ≤15 min.
- **Stakeholder visibility:** weekly active Viewer sessions ≥80% of seat count.

## 13. Risks & Open Questions

| Item | Status / Action |
|---|---|
| LLM cost at 500/week | Strict model tiering, prompt caching, monitored via Worker that alerts on monthly burn. |
| TOS / scraping risk | Prefer permitted APIs/aggregators; never scrape behind login; Google News *RSS* is fine for prototype. |
| Hallucinated claims | Evidence ledger + verify-citations pass before any memo is shared. |
| Sparse pre-seed data | Schema is nullable + confidence-scored; UI distinguishes "unknown" from "absent." |
| Stale theses | Theses have `status` + quarterly review reminder. |
| Sub-vertical theses for v1 | Pre-drafted in `theses.seed.json`; Phase 0 workshop trims to 6–8. |
| Monthly cost ceiling | Recommended soft $750 / hard $1,500 with Slack alert on overage. Prototype runs at <$50/mo. |
| Data residency / IT compliance | Confirm hosting region, vendor SOC2 attestations, and PII handling stance with IT before v1 launch (prototype OK). |

## 14. v2 Roadmap

- Network graph (portfolio CEOs, advisors, LPs → warm intros per candidate).
- Reporting dashboards (stage, vertical, thesis, owner; conversion; aged deals).
- Gmail + Calendar sync for auto-logging.
- Paid database integration (PitchBook / Crunchbase / Tracxn).
- Slack app for digest + flag-from-Slack.
- Mobile read view for Viewers.
