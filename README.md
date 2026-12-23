# Hi, I'm Akash 👋

**Revenue Systems Architect · Revenue Operations Engineer @ Mentimeter · Stockholm**

Since 2022 I've designed and built the **revenue architecture** behind a product-led SaaS company:
the data model, the routing and territory engine, GTM segmentation, the ARR model, and the
lifecycle automation that moves every customer from first signup to renewal. I've also built the
**CRM DevOps** platform that ships all of it safely.

`48 flows` · `~90 Apex classes` · `13 triggers` · `380+ fields on core objects` · `8 custom objects` · `15+ LWC` · `260+ merged PRs`

---

## 🏗 Architecture I own

```mermaid
flowchart LR
  subgraph Sources
    P[Product sign-ups<br/>PLG / PQL]
    M[Marketing & inbound]
    E[Enrichment<br/>Clay · ZoomInfo · Cognism]
  end
  subgraph Core["Salesforce revenue core"]
    L2A[Lead-to-account<br/>matching]
    H[Account hierarchy<br/>Main → Regional → Local]
    G[GTM segmentation<br/>& ICP scoring]
    R[Routing & territory<br/>engine]
    A[ARR & forecast<br/>data model]
    LC[Lifecycle & coverage<br/>handoffs · renewals]
  end
  subgraph Consumers
    S[Sales & CS reps]
    O[RevOps control apps<br/>MentOS]
    W[Data warehouse / BI]
    X[Slack · Salesloft · Planhat]
  end
  P & M & E --> L2A --> H --> G --> R --> S
  H --> A --> W
  G --> LC --> S
  O <--> R
  LC --> X
```

| Domain | What I designed | Patterns |
|--------|-----------------|----------|
| **Lead-to-account (L2A) & PLG** | Matches every lead to its account hierarchy; turns product users into scored leads (PQL) | Service + Queueable + nightly reconcile batch |
| **Account hierarchy** | Three-level Main → Regional → Local model built from product workspace clusters, with dedup, merge and repair | Guard classes, self-healing repair batch, LWC merge wizard |
| **Routing, territory & capacity** | Weighted round-robin by seniority tier, region resolution, versioned rep profiles synced from HR, self-service capacity pause | Config-as-data (custom objects + metadata), SCD-style versioning |
| **GTM segmentation & ICP** | Motion, segment and account potential computed from firmographics on every account | Scoring matrix, scheduled assignment + cleanup batches |
| **ARR & forecast data model** | Sold / Current / Net Added ARR, TCV roll-ups, forecast fields | Formula → stored field migration in place, backfills |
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

## 🪜 How the architecture evolved

- **2022–23 · Automate:** declarative flows for opportunity status, lead queues, renewals and invoice reminders.
- **2024 · Code:** first Apex for region assignment, ARR calculation, activity roll-ups and account recycling.
- **2025 · Platform:** trigger framework, enrichment and sales-tool integrations, routing engine v1, compliance controls.
- **2026 · Architecture:** account hierarchy, L2A, territory model, GTM scoring, ARR data model, git-based CI/CD, RevOps control apps and AI ops tooling.

Public: [salesforce-patterns](https://github.com/akashbaktavachalam/salesforce-patterns) – generic, company-free versions of these patterns.

---

## 🧰 Stack

Salesforce (Apex, Flow, SOQL, LWC) · TypeScript · SQL / dbt · Python · GitHub Actions · n8n · Claude Code / Cursor agents

---

## 🌍 Connect

[LinkedIn](https://www.linkedin.com/in/akash-b-3724a4204/)
