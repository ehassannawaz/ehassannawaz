### Hi, I'm Hassan.

I take apps built fast with AI tools (Lovable, Bolt, Replit, Base44, Claude), or left half-done by a developer, live and safe: logins, payments, database rules, hosting and monitoring. I also build production Claude systems and full-stack SaaS. Live products, not prototypes.

Right now I'm the AI Automation Engineer at [OPT Link Hub](https://www.optlinkhub.com), on-site in Lahore, building the analytics platform, automations and AI tooling for a US ground-transportation company. Based in Pakistan, working US EST / PST hours.

---

### What I've shipped

**[ScripturePath.ai](https://scripturepath.ai).** Live subscription SaaS that generates full 10-section personalized Bible studies from any scripture passage. Multi-phase LLM pipeline with model tiering (Claude Opus for doctrinal reasoning, Sonnet for metadata, Haiku for utility sections), 4 parallel Anthropic API calls per generation streamed to the client as NDJSON. Nine hard-coded theological guardrails baked into every prompt with regex-checked outputs. Study result caching with normalized cache keys. Prompt caching for the static rules block at 10% input cost. Full Stripe subscription billing with trial support. Verified-source scripture retrieval from vendored KJV (never model-generated). Caught and patched a pre-launch RLS vulnerability that would have let any authenticated user grant themselves unlimited credits.
*Stack: Next.js 16, React 19, TypeScript, Tailwind v4, Supabase (Postgres + RLS), Anthropic SDK, Stripe, Resend, Vercel.*

**Gated M&A marketplace for a Canadian M&A advisory firm.** Live gated B2B acquisition marketplace connecting qualified buyers with confidential M&A deals. Three-tier freemium model (public pipeline, then verified buyer, then a paid premium tier with early access). Digital NDA signature capture with in-portal PDF generation, 6-step buyer intake form, admin moderation queues, bi-directional Zoho CRM sync via OAuth edge functions. Multi-layered RBAC via Supabase RLS with BEFORE-triggers preventing privilege escalation, a public "blind columns" view separated from confidential data at the database layer, and full Stripe subscription billing with webhook-driven tier changes. Real-time admin notification feed with per-admin read state.
*Stack: React 19, Vite, TypeScript, Tailwind v4, Supabase (Postgres + RLS + storage + edge functions), Stripe, Zoho CRM, Resend, react-signature-canvas, jspdf.*

**Analytics platform for a US ground-transportation company.** A production business-intelligence app that I built and run as the sole engineer, used by the C-suite, finance, marketing and operations. 8 executive dashboards and 4 data reports, reusable data grids with a filter builder, saved views and formula columns, and an export engine that streams 100,000+ rows to Excel, CSV and PDF. A near-real-time sync from a production MongoDB into the reporting database, with every financial figure reconciled to the cent by independent SQL audits. Role-based access at page, section, column and data-scope level, enforced on the server. A remote MCP server with OAuth 2.1 so Claude, ChatGPT and Cursor can query live figures read-only, by role. 111 versioned releases in about 11 weeks, with 1,000+ automated tests run on three database engines. First built on Next.js and Supabase, then migrated to a Laravel JSON API and a React SPA with parity proven field by field. The detail is under NDA, and I am happy to walk through the approach on a call.
*Stack: Laravel (PHP), React 19, TypeScript, Tailwind v4, MySQL and MariaDB, MongoDB, Pest, Vitest. First version: Next.js 16, Supabase, Upstash Redis, Vercel.*

**Automations for the same company.** 8 production n8n workflows across a payment gateway, CRM, telephony and uptime monitoring, with a backup before every change, pinned-data tests and approval gates for anything that touches customers or money.

**Back-office automations for a Canadian M&A advisory firm.** A bookkeeping bot in Zoho Cliq on QuickBooks Online that records owner-approved receipts straight into the live books, a read-only month-end close pack built around what the QuickBooks API cannot do, a sale briefing generator where Claude turns a company website and an industry deck into a finished deck, and a Cliq bot for the team's meeting history, with the meeting capture moved off n8n and proven row for row by a test.
*Stack: Supabase Edge Functions (Deno, TypeScript), QuickBooks Online API, Zoho Cliq and CRM, Claude API, Google Sheets and Slides APIs, pg_cron.*

**[CV screening agent](https://github.com/ehassannawaz/cv-screening-agent).** Public n8n workflow: a resume PDF and a job description go in, Gemini returns a structured verdict, and guards on both sides of the model stop unreadable files and invalid scores before anything is saved.
*Stack: n8n, Gemini structured output.*

**[StellaFlo](https://stellaflo.com).** My own studio. I finish, fix and run apps founders built fast with AI tools, so they hold up with real users. It starts with a 3-day Production Check: a plain-English report of every security gap, broken flow and launch blocker, ranked by risk, with a fixed price to fix them.

---

### Track record

Public and verifiable:

- **Upwork.** Top Rated, Top 10% of Automation Talent, 100% Job Success. 3,614 hours across 90+ projects. [upwork.com/freelancers/ehassannawaz](https://www.upwork.com/freelancers/ehassannawaz)
- **Contra.** 5.00 rating. [contra.com/ehassannawaz](https://contra.com/ehassannawaz)
- **LinkedIn.** Named recommendations from Scott Duke and Eve Duke at a Canadian M&A advisory firm. [linkedin.com/in/ehassannawaz](https://www.linkedin.com/in/ehassannawaz)

Selected numbers from public portfolio work:

- Zoho CRM clean-up for an M&A advisory firm: about 100,000 records, roughly 20,000 duplicate, invalid and outdated records removed, unused fields retired.
- Roughly $50,000 in documented annual cost savings across client engagements.

---

### What clients have said

> "We would 100% work with Hassan again. He assisted us with programming an AI agent and was successful in doing so." (Upwork, Automation Developer engagement)

> "Hassan did an incredible job helping us implement lead tracking automations for our roofing company's ad campaign tracking, form fills on their landing page, and connecting the follow-up sequence." (Upwork, SB Pro Roofing)

> "Hassan is an incredibly talented and dependable addition to our team, with a strong ability to design and implement thoughtful automation solutions. He consistently delivers high-quality work and is a pleasure to collaborate with." (Scott Duke, a Canadian M&A advisory firm, LinkedIn recommendation)

---

### Deep-dive case studies

Public writeups of the engineering patterns behind the projects above. No client code, no client data, no proprietary business logic. Just architecture:

- **[Production Claude SaaS patterns](https://github.com/ehassannawaz/case-study-claude-saas-patterns)** covers multi-phase pipelines, non-overridable guardrails, verified-source retrieval, and human-in-the-loop review. Distilled from the ScripturePath.ai build.
- **[Claude + Google Workspace document automation](https://github.com/ehassannawaz/case-study-claude-document-automation)** covers the Google Sheets to Slides deck-generation pipeline: grounding contracts, prompt caching for 75% cost reduction, model tiering per output, chart re-linking as a Slides API workaround, stateful bot UX with background execution.
- **[Gated B2B marketplace on Supabase](https://github.com/ehassannawaz/case-study-gated-marketplace-supabase)** covers tiered RLS, column-level access via views, privilege-escalation triggers, in-portal NDA capture with PDF generation, Stripe subscription tiers driven by webhook, bi-directional Zoho CRM sync.
- **[MongoDB + Supabase operations dashboard](https://github.com/ehassannawaz/case-study-mongo-supabase-ops-dashboard)** covers custom incremental sync between MongoDB and Postgres, admin-defined custom columns via jsonb expression indexes, Redis-cached hot-path lookups, RBAC as data, and RBAC-safe CSV export.
- **[n8n and CRM production patterns](https://github.com/ehassannawaz/case-study-n8n-crm-patterns)** covers the reliability patterns behind the automations apps depend on, from 3,614 hours of Upwork production work: Zapier-to-n8n migrations, stage-derived pipeline automation, idempotent webhooks, credential hygiene, monitoring against silent failures.
- **[AI receipt bookkeeping on QuickBooks Online](https://github.com/ehassannawaz/case-study-ai-bookkeeping-quickbooks)** covers an assistant that reads receipts in a team chat and records them only after a person says yes: what the QuickBooks API cannot do, read-only first, idempotent creates, duplicates from many sides, never overwriting a person's edit, and cost limits in code.

---

### Why the repo list here is short

Most of my production code lives in client GitHub organizations, not this account. That's on purpose.

When a client hires me to build production systems, the code belongs in their org so their business continuity isn't tied to my availability. It's standard for senior contract work and non-negotiable under most NDAs.

For technical evaluation I run architecture walk-throughs live on a call with screen-share into the actual client repos (with the client's written read-only permission). That gives a much sharper read than static repo browsing anyway. Happy to walk through decisions, tradeoffs, and code quality on any of the projects above.

---

### Stack I ship on daily

**AI:** Claude Code (daily driver for architecture and pair-programming), Anthropic SDK direct, Claude Agent SDK, Claude Skills, prompt caching, prompt engineering, anti-hallucination guardrail design, structured LLM output with JSON schema validation, streaming responses (NDJSON), human-in-the-loop review patterns

**Frontend:** React 19, Next.js 15/16, TypeScript, Tailwind v4, Vite, shadcn/ui, Radix UI, Recharts, TanStack Query, TanStack Table

**Backend:** Supabase (Auth, Postgres with RLS, storage, Edge Functions, Realtime), MongoDB, Deno, Node.js

**Payments and email:** Stripe (subscriptions, trials, webhooks, customer portal), Resend

**Infrastructure:** Vercel, Netlify, GitHub Actions, Upstash Redis

**Automation:** n8n (primary), Zapier, Make, Zoho Flow, Pipedream

**CRM:** Zoho, HubSpot, GoHighLevel, Salesforce (mid-market)

---

### Where I don't ship

Native iOS / Android publishing and Apple App Store / Google Play submissions are the one lane I don't take on solo. Web and PWA on Vercel or Netlify I ship end-to-end. For projects that need a native mobile front-end, I pair with a mobile specialist who owns the native side while I stay on web, Supabase, Claude, and API integrations. HealthKit and Health Connect at the API level are fine either way (backend / edge function side).

---

### Currently

Full-time at OPT Link Hub, an ongoing contract with a Canadian M&A advisory firm (since August 2025), and [StellaFlo](https://stellaflo.com), where I take two launch projects a month.

**Book a 30-minute intro call:** [calendly.com/ehassannawaz/intro-call](https://calendly.com/ehassannawaz/intro-call)

### Get in touch

- **Book a call:** [30-minute intro call](https://calendly.com/ehassannawaz/intro-call)
- Website: [stellaflo.com](https://stellaflo.com)
- LinkedIn: [linkedin.com/in/ehassannawaz](https://www.linkedin.com/in/ehassannawaz)
- Upwork: [upwork.com/freelancers/ehassannawaz](https://www.upwork.com/freelancers/ehassannawaz)
- Contra: [contra.com/ehassannawaz](https://contra.com/ehassannawaz)
- Email: ehassannawaz@gmail.com
