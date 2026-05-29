# 🧭 GRC Assurance Platform — Case Study

> Built for a **governance, risk & compliance (GRC) consulting client**. **Full source is private (NDA); client details anonymized.** Sanitized architecture write-up.

A multi-tenant compliance-management platform that turns fragmented security controls into a **unified assurance framework**. Its core idea: **one piece of evidence can satisfy many framework requirements at once**.

## The problem
Compliance teams re-collect the same evidence separately for every framework (ISO 27001, ISO 27701, SOC 2, HIPAA, PCI-DSS, and privacy regs). It's duplicated, expensive work. The platform maps a single control/evidence item to **all the requirements it satisfies across 6 frameworks simultaneously** — collect once, comply many.

## My role
Full-stack engineer — data model, multi-tenant architecture, both UIs, and the cross-framework mapping engine.

## Architecture
```
Two front-ends, one backend:
  • Consultant workspace (firm-side, dark)   → manage clients, controls, evidence
  • Branded client portal (light, per-tenant) → clients upload & track their own evidence

Next.js (App Router) ── Prisma ── relational DB
        │
        ├─ Multi-tenant model: firm ▸ clients ▸ controls ▸ evidence
        ├─ Cross-framework mapping: 1 evidence item → N requirements (6 frameworks)
        └─ Role-based access: firm admin · client admin · client contributor
```

## Highlights
- **Multi-tenant by design.** A single consulting firm manages many client organizations, each with an isolated, branded portal — strict data separation between tenants.
- **The "collect once, comply many" engine.** The data model maps evidence → requirements across ISO 27001, ISO 27701, SOC 2, HIPAA, PCI-DSS, and a privacy regulation — so one quarterly access review can close out 6 obligations at once.
- **Two audiences, one source of truth.** A dense consultant workspace and a simplified, branded client portal read from the same backend.
- **Seeded, demo-ready.** Reproducible seed of clients, controls, and a live "hero" mapping for stakeholder demos.

## Stack
Next.js (App Router) · TypeScript · Prisma · relational DB · role-based access control

## Outcomes
- Demonstrated the firm's core value prop — fragmented controls → unified assurance — as a clickable product.
- _Controls/frameworks coverage and evidence-reuse metrics available on request._

## Domains demonstrated
Multi-tenant SaaS architecture · complex relational data modeling · RBAC · GRC/compliance domain · full-stack product delivery
