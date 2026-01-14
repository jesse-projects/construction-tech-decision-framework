---
schema: cc.md.v1
title: Construction Tech Decision Framework - Questions to Complete
type: plan
status: active
owner: jesse
created: 2026/01/08
updated: 2026/01/08
tags: [questions, completion-guide, construction, decision-framework]
---

# Questions to Complete This Repo

To flesh out this repository with real-world examples and make it truly useful for LinkedIn portfolio showcase, answer these questions based on your actual consulting experience.

---

## 1. Platform Comparison Dimensions

**Question:** What are the top 10-15 dimensions that matter most when comparing construction project management platforms?

**Context:** You've evaluated Monday.com, ClickUp, BuilderTrend for OnSite Pros. What categories did you actually compare them on?

**Suggested dimensions to include:**
- Financial rollups (job costing, margin tracking)
- Guest/viewer access costs
- Multi-site project management
- Integration capabilities (QBO, ERP)
- Custom numbering/auto-increment
- Subcontractor portal features
- Document management
- Mobile app capabilities
- Reporting and dashboards
- User adoption (ease of use for field teams)
- Scale limits (items, projects, users)
- Support quality (SLA, account manager)

**Your task:** List your actual comparison dimensions, define what each means, and explain why it matters for construction companies.

---

## 2. Deal-Breaker Criteria

**Question:** What are the 3-5 absolute deal-breakers that disqualify a platform immediately?

**Examples from OSP evaluation:**
- BuilderTrend: Can't handle 200+ locations per project
- Guest access costs $500-1500/month for 200 subcontractors
- No bidirectional QBO integration

**Your task:** Define your standard deal-breaker list. What kills a platform evaluation in the first demo?

---

## 3. Cost Comparison Template

**Question:** What cost categories do construction companies often forget when evaluating platforms?

**Hidden costs to include:**
- Guest user fees (subcontractors, clients)
- Add-on integrations (Zapier, Make, n8n hosting)
- Implementation/onboarding costs
- Training time (internal hours × hourly rate)
- Data migration costs
- Custom development for gaps
- Annual price increases (typical 3-5%)

**Your task:** Create a comprehensive TCO (Total Cost of Ownership) checklist with realistic cost ranges for each category.

---

## 4. Vendor Demo Questions

**Question:** What are the specific questions you ask during vendor demos to uncover limitations?

**Examples from OSP demos:**
- "Can you show me how financial rollups work with 500 child items?"
- "What's the cost for 200 read-only users?"
- "Can I see the API documentation for QuickBooks integration?"
- "What happens when we hit the item limit? What's the migration path?"

**Your task:** List your top 20-25 vendor demo questions, organized by category (scale, cost, integrations, limitations).

---

## 5. Stakeholder Buy-In Strategy

**Question:** How do you build consensus when different stakeholders want different platforms?

**Common conflicts:**
- Field teams want simple mobile apps
- Office teams want robust reporting
- Finance wants QBO integration
- Executives want lowest price

**Your task:** Document your approach to stakeholder alignment. How do you weight different perspectives? How do you facilitate decision meetings?

---

## 6. Implementation Risk Assessment

**Question:** What are the common implementation risks for construction tech rollouts?

**Examples:**
- User adoption failure (field teams don't use it)
- Data migration issues (legacy data doesn't import cleanly)
- Integration gaps (promised features don't work as expected)
- Scale problems (system slows down with real data volume)

**Your task:** Create a risk assessment checklist with mitigation strategies for each risk category.

---

## 7. Real-World Example

**Question:** Can you provide a detailed, anonymized example of a platform evaluation you've done?

**What to include:**
- Client industry and use case (anonymized)
- Platforms evaluated
- Evaluation criteria and scoring
- Key findings for each platform
- Final recommendation and rationale
- Implementation outcomes (if completed)

**Your task:** Anonymize the OnSite Pros evaluation and include it as `example-evaluation/` folder. Remove client name, specific pricing (use ranges), and any proprietary details.

---

## 8. Scoring Matrix Design

**Question:** How do you weight different evaluation criteria?

**Example weighting:**
- Must-have features: 40%
- Cost (3-year TCO): 25%
- User adoption risk: 20%
- Integration capabilities: 10%
- Support/scalability: 5%

**Your task:** Document your scoring methodology. How do you assign weights? How do you avoid bias toward one platform?

---

## 9. Common Platform Gotchas

**Question:** What are the platform-specific gotchas you've encountered?

**Examples:**
- Monday.com: Item limits on Work Management boards (not CRM boards)
- ClickUp: No native custom numbering, requires workarounds
- BuilderTrend: Poor multi-site support, designed for single-location projects
- Procore: Expensive for small GCs, overkill for <$50M annual revenue

**Your task:** Create a "Platform Gotchas" reference with specific limitations and workarounds for common construction platforms.

---

## 10. Decision Timeline Template

**Question:** What's a realistic timeline for platform evaluation and implementation?

**Example timeline:**
- Week 1-2: Requirements gathering, workflow mapping
- Week 3-4: Vendor demos (2-3 platforms)
- Week 5: Internal evaluation, scoring, stakeholder meetings
- Week 6: Final decision, contract negotiation
- Week 7-14: Implementation (8 weeks typical)

**Your task:** Document your recommended evaluation timeline with key milestones and deliverables for each phase.

---

## 11. Workflow Mapping Integration

**Question:** How do you integrate workflow mapping into the decision framework?

**Context:** Your philosophy is "workflow before tools." How do you operationalize that in a platform evaluation?

**Your task:** Create a mini-guide on workflow mapping as a prerequisite to platform selection. Include a simple example (RFP to Invoice, or similar).

---

## 12. Post-Decision Actions

**Question:** What happens after the decision is made but before implementation starts?

**Checklist items:**
- Contract negotiation (pricing, terms, SLA)
- SOW development (scope, timeline, deliverables)
- Stakeholder communication (announcement, training schedule)
- Data migration planning
- Integration planning (n8n workflows, API access)
- Pilot group selection

**Your task:** Create a "Post-Decision Checklist" to bridge the gap between selection and go-live.

---

## 13. Construction-Specific Requirements

**Question:** What requirements are unique to construction vs. generic project management?

**Examples:**
- Job costing (cost codes, change orders, budget vs. actual)
- Multi-site coordination (GC managing 200+ subcontracted locations)
- Document control (submittals, RFIs, drawings with revisions)
- Compliance tracking (COI, licenses, safety certifications)
- Daily reports (field conditions, work performed, issues)

**Your task:** Create a "Construction-Specific Requirements Checklist" that ensures construction needs aren't overlooked during generic PM tool evaluations.

---

## 14. Integration Architecture Planning

**Question:** When do you recommend native integrations vs. middleware (n8n, Make, Zapier)?

**Decision criteria:**
- If native exists and covers 80%+ of use case → Use native
- If native is limited or one-way only → Add middleware
- If no native exists → Build with middleware or API

**Your task:** Document your integration decision framework. When to DIY with n8n vs. pay for Zapier vs. use native?

---

## 15. User Adoption Indicators

**Question:** What are the early warning signs that user adoption is failing?

**Indicators:**
- Field teams still using spreadsheets/paper after 30 days
- Data entry is inconsistent or incomplete
- Reports show <50% active user rate
- Support tickets about "how do I..." are increasing

**Your task:** Create a "User Adoption Red Flags" checklist with intervention strategies for each.

---

## Next Steps

1. Answer questions 1-7 first (core framework)
2. Create example-evaluation/ folder with anonymized OSP case study
3. Build cost-comparison-template.xlsx based on OSP cost model
4. Answer questions 8-15 (advanced topics)
5. Test the framework by running through a hypothetical evaluation

## Estimated Time to Complete

- Core framework (Q1-7): 4-6 hours
- Example evaluation: 2-3 hours
- Cost template: 1-2 hours
- Advanced topics (Q8-15): 4-6 hours

**Total: 11-17 hours to create comprehensive, portfolio-ready repo**

---

## Priority Order

**Phase 1 (Portfolio Ready):**
- Q7: Real-world example (highest value for LinkedIn showcase)
- Q1: Platform comparison dimensions
- Q4: Vendor demo questions
- Q3: Cost comparison template

**Phase 2 (Depth):**
- Q2: Deal-breaker criteria
- Q9: Platform gotchas
- Q13: Construction-specific requirements

**Phase 3 (Polish):**
- Q5: Stakeholder buy-in
- Q6: Implementation risks
- Q8: Scoring matrix
- Q10-15: Supporting methodologies
