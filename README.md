# Hi, I'm Akash 👋

**Revenue Operations Engineer @ Mentimeter · Stockholm**

Since 2022 I've designed and built the **revenue architecture** behind a product-led SaaS company:
the data model, the routing and territory engine, GTM segmentation, the ARR model, and the
lifecycle automation that moves every customer from first signup to renewal. I've also built the
**CRM DevOps** platform that ships all of it safely.

> I build GTM systems as one loop: **capture the signal → decide who acts → act on time → measure and learn.**

---

## 🏗 Architecture I own

<p align="center">
  <img src="assets/revenue-architecture.svg" alt="Revenue architecture: signals, data foundation, intelligence, execution and outcomes, on a CRM DevOps platform" width="100%">
</p>

| Domain | What I designed | Patterns |
|--------|-----------------|----------|
| **Lead-to-account (L2A) & PLG** | Matches every lead to its account hierarchy; turns product users into scored leads (PQL) | Service + Queueable + nightly reconcile batch |
| **Account hierarchy** | Three-level Main → Regional → Local model built from product workspace clusters, with dedup, merge and repair | Guard classes, self-healing repair batch, LWC merge wizard |
| **Routing, territory & capacity** | Weighted round-robin by seniority tier, region resolution, versioned rep profiles synced from HR, self-service capacity pause | Config-as-data (custom objects + metadata), SCD-style versioning |
| **GTM segmentation & ICP** | Motion, segment and account potential computed from firmographics on every account | Scoring matrix, scheduled assignment + cleanup batches |
| **ARR & forecast data model** | Sold and Net Added ARR, TCV roll-ups, forecast fields; contributor to the Current ARR rollout in the quote-to-cash program | Scheduled roll-up batches, calculation on deal close |
| **Lifecycle & coverage** | Account recycling, day-90 AE → AM handoff, scaled (tech-touch) GTM coverage, collaborator stamping, renewal creation | Scheduled batches with SLA tracking |
| **Integrations & signals** | Clay, ZoomInfo/Cognism, Salesloft, Intercom, Slack, Planhat, activity roll-ups | Outbound webhooks, idempotent sync jobs |
| **Compliance & access** | Sanctioned-country blocks, family-wide do-not-contact, profiles → permission sets, assignments as code | Least privilege, declarative policy in git |
| **CRM DevOps & observability** | Trigger framework, PR-only delta deploys, fast-track, nightly regression, CRM health cockpit with AI fix prompts | CI/CD, test selection, DORA metrics |

---

## 📈 Impact (production, Dec 2026)

| Area | Result |
|------|--------|
| **Lead routing & speed-to-lead** | **~1.9k leads/quarter routed touchlessly**, **routing accuracy 97%+** |
| **Opportunity routing** | **47%** of new opportunities assigned with no manual triage |
| **Customer lifecycle handoffs** | **99%+ handoff SLA attainment**; 650+ accounts moved to Account Managers for expansion |
| **GTM coverage** | **5k+ accounts** covered by automation; **99.9%** have a named owner |
| **GTM segmentation & ICP** | **40k accounts** segmented; **95–98% match** with the data warehouse model |
| **Territory & capacity** | **0 duplicate profiles**; empty re-versions cut from **38% → 1%** |
| **CRM DevOps** | Apex test suite **57% faster** (36 → 16 min); weekly releases through `feature → uat → main` |

<sub>Numbers are from read-only production queries. Company code is private, so this page links to patterns, not source.</sub>

---

## 🧭 The RevOps KPIs I engineer for

| KPI | Business outcome |
|-----|------------------|
| **Speed-to-lead** and **routing accuracy** | Higher lead-to-opportunity conversion and **pipeline velocity** |
| **Automation (touchless) rate** | More selling time per rep, lower **cost-to-serve** and **CAC** |
| **Handoff SLA attainment** | No coverage gaps after the sale → higher **GRR / NRR** and expansion |
| **CRM data quality** (match rate vs the warehouse) | Trustworthy **forecast accuracy** and territory planning |
| **Deployment frequency** and **change failure rate** | Ship GTM changes weekly without breaking the revenue engine |

---

## 🔭 Next: RevOps metrics as code

Today these KPIs come from production queries I run by hand. Next, I'm moving them into the data warehouse so they refresh themselves:

- **One tested definition per KPI** (speed-to-lead, routing accuracy, touchless rate, handoff SLA, CRM-vs-warehouse match), written as dbt models with tests.
- **Daily refresh and one dashboard**, so RevOps, Sales and Finance read the same number.
- **Alerts on drift:** when a KPI crosses its threshold, the RevOps agent posts it with a link to the records behind it.
- **Why it matters:** numbers you can audit and trust, no one-off spreadsheets, and every routing or lifecycle change measured before and after.

---

## 🪜 How the architecture evolved

- **2022–23 · Automate:** declarative flows for opportunity status, lead queues, renewals and invoice reminders.
- **2024 · Code:** first Apex for region assignment, ARR calculation, activity roll-ups and account recycling.
- **2025 · Platform:** trigger framework, enrichment and sales-tool integrations, routing engine v1, compliance controls.
- **2026 · Architecture:** account hierarchy, L2A, territory model, GTM scoring, ARR data model, git-based CI/CD, RevOps control apps and AI ops tooling.


---

## 📂 Open-source patterns

Generic, company-free versions of what I run in production, with Apex code, tests and write-ups:

| Pattern | What it shows |
|---------|---------------|
| [Weighted round-robin routing](https://github.com/akashbaktavachalam/salesforce-patterns/blob/main/docs/03-weighted-round-robin-routing.md) | A deterministic decision engine: target weights, capacity, fallbacks, explainable decisions |
| [Versioned configuration records](https://github.com/akashbaktavachalam/salesforce-patterns/blob/main/docs/04-versioned-configuration-records.md) | SCD Type 2 history for territories and rep profiles, versioned only on material change |
| [Engineering handbook](https://github.com/akashbaktavachalam/salesforce-patterns/blob/main/ROADMAP.md) | Principles I apply across every build |

---

## 🧰 Stack

Salesforce (Apex, Flow, SOQL, LWC) · TypeScript · SQL / dbt · Python · GitHub Actions · n8n · Claude Code / Cursor agents

---

## 🌍 Connect

[LinkedIn](https://www.linkedin.com/in/akash-b-3724a4204/)
