# Alex McLaren: GTM Engineering & RevOps Portfolio

RevOps and GTM engineering work at a B2B SaaS company: CRM engineering, data operations, AI
automation and systems implementation. Claude is my build agent throughout. Every entry follows
**problem → approach → result**.

> Employer, customer, people and system specifics are intentionally left out. Figures are rounded or
> relative. Architecture write-ups and runnable templates for several of these are available on request.

---

## Highlights

- **Cumulative coverage KPI in production.** Turned "accounts reached this year" from a drifting
  rolling snapshot into a true running total that only rises. It reached about two-thirds of a
  five-figure account goal, backfilled across thousands of accounts.
- **Territory realignments without downtime.** Re-cut five-figure account books twice, and found and
  fixed three silent routing bugs, one of which had stranded 2,000+ accounts.
- **AI classification at scale.** Classified 100K+ prospect accounts into an industry taxonomy with AI,
  loaded in waves at 99%+ success, with dry runs and rollback files on every push.
- **Website rebuild and cutover, zero lost leads.** Ran the program to move the marketing site off a
  legacy CMS and marketing automation onto a static edge stack. The switch takes one route with a
  < 5-minute rollback, and mobile performance roughly doubled.
- **Unattended automation.** Systems with 400+ production runs: meeting-intelligence notes, a daily
  briefing, and transcript archiving.
- **Found the gap that mattered.** Discovered that **100% of the top-tier best-fit accounts** were
  missing from the paid-ad audience, and redirected spend to a focused pilot.
- **Cost control.** Found ~80% of an outreach-tool bill was unused seats (thousands a year recovered).
- **Stood up the first GTM engineer function:** onboarding program, tooling architecture and a reusable
  AI skills library.

**Jump to:** [CRM & data](#1-crm-engineering--data-operations) ·
[Automation & AI](#2-automation--ai-systems) · [Integrations](#3-integrations--implementation) ·
[GTM strategy](#4-gtm-strategy-analysis--cost-control) · [Dashboards](#5-dashboards--decision-tools) ·
[Practices & stack](#practices--stack)

---

## 1. CRM engineering & data operations

### Cumulative account-coverage tracking (production)
**Problem:** the "accounts reached" metric was a rolling 90-day number, so it went down as ads aged out.
**Approach:** a write-once date field stamped the first time an account is reached. A scheduled Flow
stamps daily, a one-time backfill comes from the ad platform's native report, and a nightly Apex batch
maintains rep-facing fields. Reports and a dashboard sit on top. Deployment was sandbox-first, and the
schedule was moved overnight to keep downstream territory automation out of business hours.
**Result:** a true cumulative KPI at about two-thirds of goal. Territory side-effects were validated at
zero, and Apex tests pass 100%.

### Territory realignments
**Problem:** dissolve and redistribute territories across five-figure account and lead books without
breaking routing.
**Approach:** rewrote the routing formula and production flows. Exported books via CLI, built a
Python transform that produces loader-ready files with owner-reassignment logic, and wrote an
impact-audit doc with a rollback plan and rep comms.
**Result:** found 3 latent bugs: a routing branch dead for months because of a spelling mismatch, a
state missing from its territory (the root cause of 2,000+ stuck accounts), and double-mapped states.
A later cutover moved the org to a new territory model with a routing version and an overnight
owner-flip check.

### AI industry-taxonomy classification and bulk loads
**Problem:** the prospect database had no reliable industry segmentation.
**Approach:** a reusable AI-classification template (crosswalk + second-stage review + consolidation
rules), a two-field model (ICP picklist + finer-grained ID), and wave-based bulk loads with dry runs,
holds lists and backups.
**Result:** 100K+ records classified with 94%+ coverage and 99%+ load success. It also produced a
durable SOP for picklist renames: both the label and the API name must change, or bulk loads fail.

### Target-list import and reconciliation
**Problem:** an outside target list had to land in the CRM without duplicates, and there was a
dispute that "we're a few hundred short".
**Approach:** domain-first matching with documented manual-review methods, a diff against the master
sheet, and a contact insert that excluded existing contacts and opt-outs.
**Result:** 99.7% loaded. The count dispute was settled with data (the lists were identical), and no
enrichment credits were wasted.

### Revenue-data remediation program
**Problem:** tens of thousands of accounts had round-number placeholder revenue and broken domains.
**Approach:** domain cleanup → parent/subsidiary hierarchy collapse (subsidiaries inherit revenue at
no cost) → tiered enrichment of what's left (primary + fallback vendor) → snapshot-then-writeback.
**Result:** a credit-efficient program, piloted on one segment and handed off with a full project SOP
so a teammate could run it independently.

### Safe bulk changes
- Bulk ownership transfers in the five figures, with deduped verified files, before-state rollback
  snapshots, and documented cascade risks (child records, sharing recalcs, assignment rules).
- Contact enrichment pipelines: vetted lists → enrichment waterfall → dedupe → CRM upsert, loaded in
  batches of thousands.
- Data detective work: surfaced unlinked subsidiaries using parent IDs already in the CRM, and screened
  the customer base by industry to build a reference shortlist for a live pitch.

## 2. Automation & AI systems

### Transcript-driven agent framework
The call transcript is treated as the source of truth and routed to purpose-built agents: document
generation, discovery call → demo build spec, CRM field assist, and forecast next-step updates.

### Meeting-intelligence pipeline (350+ runs)
A scheduled job turns every recorded meeting into a structured knowledge-base note (attendees, recap,
decisions, action items, linked notes). It is stateless, using the filesystem as state: it dedupes by
filename, never overwrites, never writes stubs on connector errors, and retries until AI summaries finish.

### Daily briefing (40+ runs)
A morning digest that cross-references chat (unanswered DMs and mentions) and meetings (recaps,
decisions, action items). If a connector fails, only its section degrades.

### Transcript archive
A daily job with an overlapping lookback for missed-run recovery, filename dedupe, chunked fetching
and a per-run cap. Correct no-op behavior was verified.

### Voice-of-customer and competitive-intel dashboards
Mined dozens of call transcripts into exec briefings: churn signals, displacement trends, competitor
frequency, and a field audit to fix competitor capture in the CRM.

### Self-verifying automation
When enabling a call-to-CRM sync, scheduled a follow-up task that re-checked the configuration an hour
later. Automation that validates automation.

## 3. Integrations & implementation

### Call-recording platform implementation
Took a rollout from the discovery call to live production sync: a phased SOP, sandbox test plan,
managed package install, custom activity fields and export-as-tasks. Every recorded call now lands on
the CRM record. Also diagnosed a tenant-level calendar-disconnect issue.

### Note-taker vendor lifecycle
Feasibility (API and signed webhooks), a zero-infrastructure architecture, security approval, seat-cost
modeling, a per-rep rollout playbook, and an **AI ↔ CRM field-sync spec**: 12+ AI-editable fields with
extraction prompts and anti-hallucination clauses, plus guardrails that keep AI away from forecast,
CPQ and finance fields.

### Website rebuild and cutover (program owner)
Scoping, page and security audits, baselines, a 30-row live-first form test matrix, a test-lead
convention with same-day cleanup, redirects, and a T-7 → T+30 runbook with rollback triggers. Then a
legacy-site security cleanup and a marketing-automation exit plan using shadow-mode lead capture.

### AI tooling layer for the GTM stack
Org-level AI ↔ outreach-tool connectors with least-privilege access, key-security hygiene, and a
reusable AI skills library: a safe CRM data-change workflow, placeholder-revenue detection, an
enrichment pilot flow, campaign criteria and comms conventions.

## 4. GTM strategy, analysis & cost control
- **ABM targeting audit:** quantified the tier funnel across a ~50K-account universe and found zero
  top-tier accounts in the ad audience. Redirected to a low-cost, high-fit test phase and cut the
  enrichment scope from the whole universe to a few-hundred-account pilot.
- **SaaS spend audit:** checked an invoice against live workspace data; ~80% of the bill was unused seats.
- **Sales engagement platform evaluation:** ranked options on multichannel fit and cost, ran it with
  the SDR team, and negotiated a free trial.
- **Outbound engine, phase 1:** reconciled a cross-system count discrepancy (an undocumented ICP
  filter), approved the pilot segment, and defined the CRM → automation → enrichment webhook architecture.
- **Event lead capture:** a booth badge-scanner app → enrichment → CRM-ready import.

## 5. Dashboards & decision tools
- Per-rep pipeline dashboards, per-SDR account lists and a leadership "sold last 12 months" view.
- Rep coverage dashboard (native CRM) plus a leadership board fed by a JSON export.
- Customer-success command-center pattern: rules decide, AI writes, CTA cockpit, live CRM overlay.
- AI ops "cockpit" HUD driven by voice, with spoken permission prompts.

---

## Practices & stack

**Practices:** sandbox first, with explicit target orgs · dry-run/validate before every write ·
before-state snapshots and rollback files on every bulk change · small batches with confirmation ·
idempotent jobs (dedupe, overlap windows, no-op correctness) · least-privilege integration users ·
signed webhooks · AI guardrails on CRM writes ("rules decide, AI writes", figure checks) · change-impact
audits before metadata changes · a `CLAUDE.md` project SOP for every initiative so a teammate can pick it up.

**Platforms:** Salesforce (SOQL, Flows, Apex, CLI, Data Loader, Reports/Dashboards) · HubSpot · Gong ·
ZoomInfo · Clay · lemlist · Slack · Zoom · Google Workspace · Microsoft 365 · Google Tag Manager ·
Cloudflare Workers · Astro · Python · Claude (Code, MCP connectors, artifacts, scheduled tasks)
