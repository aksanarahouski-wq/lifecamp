# Multi-Tenant System Estimate
## Lifecamp CMS Expansion

**Date:** January 16, 2026
**Prepared for:** Lifecamp / Erica Ford
**Prepared by:** ORSIS Development Team

---

## Executive Summary

We cannot provide a fixed-price estimate for the multi-tenant system at this time due to critical unknowns. However, we can provide:

1. **A phased approach** with estimate for Phase 1 (Discovery)
2. **Range estimates** for Phase 2 (Development) based on different scenarios
3. **Clear breakdown** of what drives costs up or down
4. **Recommendation** for how to proceed to get accurate pricing

**Bottom Line:** We need 4-6 weeks of discovery work ($25,000-$40,000) to provide an accurate fixed-price estimate for the multi-tenant build.

---

## The Challenge: Why We Can't Estimate Accurately Yet

From the meetings, we know:
- ✅ You want 5 pilot sites (potentially 20+ later)
- ✅ Each org owns their data (complete isolation)
- ✅ Life Camp acts as "landlord" managing the system
- ✅ Sites should start fresh (no data migration)
- ✅ City receives exported reports (doesn't pull directly)

But we DON'T know:
- ❌ What do the other 4 sites actually need? (Beyond Life Camp model)
- ❌ What integrations are required? (Salesforce for BRAG, what else?)
- ❌ How different are their workflows from Life Camp?
- ❌ What is the multi-tenancy architecture? (Affects scalability and cost)
- ❌ What level of customization per tenant? (Standard vs. custom)
- ❌ What are the city's exact reporting requirements?
- ❌ Who will manage tenant onboarding and support?

**Estimation Risk:** Without answers to these questions, any estimate could be off by 2-5x.

---

## Recommended Approach: Phased Estimation

### Phase 1: Discovery & Requirements (Fixed Price)
**Scope:** Answer the unknowns so we can provide accurate Phase 2 estimate

**Activities:**
1. **Pilot Site Discovery Sessions** (5 sessions × 2 hours each)
   - Interview each pilot site individually
   - Understand current processes, data, and tools
   - Document requirements beyond Life Camp model
   - Identify integration needs
   - Assess technical readiness and training needs
   - Deliverable: Requirements document per site

2. **City Stakeholder Discovery** (2-3 sessions × 2 hours)
   - Interview Cliff, Brian Kepler, and other city representatives
   - Define city's reporting requirements
   - Clarify governance and ownership model
   - Understand compliance and security requirements
   - Deliverable: City requirements document

3. **Initial Group Demo** (1 session × 3 hours)
   - Present Life Camp system to all pilot sites
   - Walk through functionality and vision
   - Gather initial reactions and concerns
   - Deliverable: Demo feedback report

4. **Architecture Design** (40-60 hours)
   - Design multi-tenant architecture based on discovery findings
   - Define data isolation model
   - Plan for scalability (5 sites now, 20+ later)
   - Design integration architecture
   - Deliverable: Technical architecture document with diagrams

5. **Requirements Analysis & Gap Assessment** (30-40 hours)
   - Analyze all site requirements vs. Life Camp baseline
   - Identify common requirements across sites
   - Identify site-specific customizations needed
   - Assess feasibility and complexity
   - Deliverable: Gap analysis and feature prioritization

6. **Cost Estimation & Project Planning** (20-30 hours)
   - Create detailed SOW for Phase 2 (multi-tenant build)
   - Provide fixed-price estimate with clear scope
   - Define timeline with milestones
   - Identify risks and dependencies
   - Deliverable: Phase 2 SOW with fixed-price estimate

**Timeline:** 4-6 weeks

**Cost:** $25,000 - $40,000
- Includes: Aksana (lead), Hyun (PM), potential technical architect
- Does NOT include: Travel expenses (if in-person sessions required)
- Does NOT include: Life Camp team time

**Deliverables:**
- Individual site requirements documents (5)
- City requirements document
- Technical architecture design
- Gap analysis and feature prioritization
- **Fixed-price SOW for Phase 2 development**

**Value:** This investment gives you:
- Accurate pricing for Phase 2 (no surprises)
- Clear scope and requirements (reduces risk)
- Validated architecture (ensures scalability)
- Buy-in from all stakeholders (they've been heard)
- Ability to secure funding with confidence (detailed budget)

---

## Phase 2: Multi-Tenant Development (Range Estimate)

**Note:** These are RANGE estimates based on assumptions. Actual cost depends on Phase 1 findings.

### Scenario A: "Minimal Multi-Tenant"
**Assumptions:**
- All 5 sites can use Life Camp model as-is (no customization)
- Simple tenant isolation (shared database with tenant_id filtering)
- No complex integrations (export-only functionality)
- Standard onboarding process (same for all sites)
- Self-service admin capabilities minimal

**Estimated Scope:**
- Multi-tenant architecture implementation: 120-160 hours
- Tenant management (create/configure tenants): 60-80 hours
- Data isolation and access control: 80-100 hours
- Tenant-specific branding/configuration: 40-60 hours
- Admin dashboard for Life Camp "landlord": 60-80 hours
- Testing across multiple tenants: 60-80 hours
- Documentation and training materials: 40-60 hours
- Onboarding support for 5 pilot sites: 60-80 hours

**Total Estimated Hours:** 520-700 hours

**Estimated Cost:** $78,000 - $105,000

**Timeline:** 3-4 months

**Risk:** LOW if assumptions hold, VERY HIGH if they don't

---

### Scenario B: "Standard Multi-Tenant" (Most Likely)
**Assumptions:**
- 5 sites need 80% Life Camp model + 20% customization each
- Moderate tenant isolation (separate schemas per tenant)
- 1-2 integrations required (Salesforce export/import)
- Some site-specific fields and workflows
- City reporting dashboard/export functionality
- Robust admin tools for tenant management

**Estimated Scope:**
- Multi-tenant architecture implementation: 200-260 hours
- Tenant management system: 100-140 hours
- Data isolation (schema-per-tenant): 120-160 hours
- Tenant customization framework: 100-140 hours
- Integration with Salesforce: 80-120 hours
- Integration with 1 other system: 60-80 hours
- City reporting dashboard: 80-100 hours
- Admin tools and tenant configuration: 120-160 hours
- Site-specific customizations (5 sites × 40 hours avg): 200 hours
- Testing across multiple tenants and scenarios: 120-160 hours
- Documentation, training materials, videos: 80-100 hours
- Onboarding support and training (5 sites): 100-140 hours
- Bug fixes and iterations post-launch: 80-120 hours

**Total Estimated Hours:** 1,440-1,880 hours

**Estimated Cost:** $216,000 - $282,000

**Timeline:** 5-7 months

**Risk:** MODERATE - assumes reasonable customization requests

---

### Scenario C: "Complex Multi-Tenant"
**Assumptions:**
- Each site has significant differences (50% custom workflows)
- High-security tenant isolation (separate databases per tenant)
- Multiple complex integrations (Salesforce, hospital systems, etc.)
- Advanced city reporting with real-time dashboards
- Extensive customization per tenant
- Historical data migration for some sites (despite earlier decision)
- White-label branding per tenant

**Estimated Scope:**
- Enterprise multi-tenant architecture: 300-400 hours
- Separate database per tenant implementation: 200-280 hours
- Advanced tenant management system: 160-200 hours
- Customization framework with workflow builder: 200-280 hours
- Multiple integrations (3-5 systems): 240-360 hours
- Historical data migration tools and execution: 160-240 hours
- Advanced city reporting platform: 160-200 hours
- White-label branding system: 80-120 hours
- Site-specific development (5 sites × 80 hours avg): 400 hours
- Extensive testing and QA: 200-280 hours
- Documentation and training: 120-160 hours
- Onboarding and post-launch support: 160-200 hours

**Total Estimated Hours:** 2,380-3,200 hours

**Estimated Cost:** $357,000 - $480,000

**Timeline:** 8-12 months

**Risk:** HIGH - complex projects often exceed estimates

---

## What Drives Cost Up or Down?

### Cost Drivers: Higher Cost

1. **Customization per Site**
   - Each site wants their own fields, workflows, reports
   - Different naming conventions or terminology
   - Site-specific business rules
   - **Impact:** +$20k-$50k per site with significant customization

2. **Complex Integrations**
   - Two-way sync with Salesforce (vs. one-way export)
   - Hospital systems, police databases, other external systems
   - Real-time data sync (vs. batch/scheduled)
   - **Impact:** +$15k-$40k per complex integration

3. **Data Migration**
   - If sites change decision and want historical data imported
   - Data cleaning and transformation required
   - Multiple source formats (Salesforce, Excel, other databases)
   - **Impact:** +$10k-$30k per site with data migration

4. **Advanced Features**
   - Real-time city dashboard (vs. export reports)
   - White-label branding per tenant
   - Advanced analytics and reporting
   - Mobile app per tenant
   - **Impact:** +$30k-$80k depending on features

5. **High Security Requirements**
   - HIPAA compliance
   - Advanced encryption
   - Extensive audit logging
   - Penetration testing and security audits
   - **Impact:** +$20k-$60k

6. **Scalability Requirements**
   - Building for 100+ tenants from day 1 (vs. 5 tenants)
   - High availability / load balancing
   - Advanced monitoring and alerting
   - **Impact:** +$30k-$70k

### Cost Drivers: Lower Cost

1. **Standardization**
   - All sites accept Life Camp model as-is
   - Minimal customization allowed
   - Take-it-or-leave-it approach
   - **Impact:** -$50k-$100k

2. **Export-Only Integrations**
   - No two-way sync, just export capabilities
   - Standard CSV/Excel exports
   - **Impact:** -$20k-$40k vs. complex integrations

3. **Self-Service Onboarding**
   - Sites train themselves using documentation
   - Minimal hand-holding
   - **Impact:** -$10k-$20k

4. **Incremental Rollout**
   - Start with 2 pilot sites, add others later
   - Learn and improve between rollouts
   - **Impact:** Spreads cost over time, reduces initial budget

5. **Leverage Existing Life Camp System**
   - Multi-tenant features added to working system
   - Don't rebuild from scratch
   - **Impact:** -$30k-$60k

---

## Recommended Estimate to Present

Given the unknowns, we recommend presenting a **range with phases**:

### Budget Summary

| Phase | Description | Cost Range | Timeline |
|-------|-------------|------------|----------|
| **Phase 1** | Discovery & Requirements Definition | **$25,000 - $40,000** | 4-6 weeks |
| **Phase 2A** | Multi-Tenant Core Development | **$150,000 - $220,000** | 3-5 months |
| **Phase 2B** | Site Customizations & Onboarding | **$40,000 - $80,000** | 1-2 months |
| **Phase 2C** | Integration Development (if needed) | **$30,000 - $80,000** | 1-3 months |
| **Phase 3** | Post-Launch Support (6 months) | **$30,000 - $50,000** | 6 months |

**Total Project Range: $275,000 - $470,000**

**Most Likely Scenario: $325,000 - $380,000**

### What This Includes:
✅ Complete multi-tenant architecture (5 pilot sites, architected for 20+)
✅ Tenant isolation and data security
✅ Tenant management and configuration system
✅ Life Camp admin dashboard ("landlord" tools)
✅ Basic customization per site (fields, dropdowns, basic workflows)
✅ 1-2 standard integrations (e.g., Salesforce export)
✅ City reporting export functionality
✅ Onboarding and training for 5 pilot sites
✅ Documentation and training materials
✅ 6 months post-launch support and bug fixes

### What This Does NOT Include:
❌ Life Camp system completion (existing SOW)
❌ Complex data migration from legacy systems
❌ Advanced real-time integrations (beyond standard exports)
❌ White-label branding per tenant
❌ Mobile app development
❌ HIPAA compliance consulting
❌ Ongoing hosting and infrastructure costs (separate operational budget)
❌ Life Camp data team salaries (client responsibility)
❌ Support beyond 6 months (separate maintenance agreement)

---

## How to Proceed

### Option 1: Start with Discovery (RECOMMENDED)

**Investment:** $25,000 - $40,000
**Timeline:** 4-6 weeks
**Outcome:** Accurate fixed-price estimate for development

**Why This is Best:**
- Removes guesswork and reduces risk
- Gets stakeholder buy-in before committing large budget
- Identifies potential issues early
- Provides detailed scope for funding applications
- Ensures you're building the right thing

**Next Steps:**
1. Approve Phase 1 discovery SOW
2. Schedule pilot site demos and discovery sessions
3. Complete discovery and receive detailed Phase 2 estimate
4. Make go/no-go decision with accurate information
5. Secure funding based on real numbers
6. Execute Phase 2 development

---

### Option 2: Fixed Price with Strict Scope

**Investment:** $280,000 (fixed)
**Timeline:** 6 months
**Scope:** Scenario B assumptions (documented in detail)

**Conditions:**
- All 5 sites must accept Life Camp model with ONLY minor customizations
- Maximum 20 hours customization per site (fields and dropdowns only)
- Export-only integrations (no complex two-way sync)
- No data migration beyond basic client import template
- Sites responsible for their own training after initial onboarding
- Change requests require separate SOW and budget

**Risks:**
- ⚠️ If any site needs more than minor customization, it's out of scope
- ⚠️ If complex integration needed, additional cost
- ⚠️ If city requirements change, additional cost
- ⚠️ May result in unhappy stakeholders if expectations don't align

**This option saves discovery time but has HIGH RISK of scope creep and conflict.**

---

### Option 3: Time & Materials (Not Recommended)

**Investment:** $150/hour for development, pay as you go
**Timeline:** Unknown
**Risk:** VERY HIGH

**Why We Don't Recommend:**
- Open-ended budget with no cap
- Difficult to secure funding without fixed cost
- Prone to scope creep
- No accountability on timeline
- Could easily exceed $500k

**Only consider this if:**
- You have unlimited budget
- You want maximum flexibility to change scope constantly
- You can't wait for discovery phase

---

## Our Recommendation

**START WITH PHASE 1 DISCOVERY ($25k-$40k)**

Here's why:
1. **Protects Your Investment:** $30k to save potentially $100k+ in rework
2. **Enables Accurate Funding:** City and foundations want detailed budgets
3. **Reduces Risk:** Know what you're buying before you buy it
4. **Ensures Success:** Build what stakeholders actually need, not what we guess
5. **Builds Consensus:** Sites feel heard and invested in the outcome

**Timeline:**
- **January:** Approve Phase 1, schedule discovery sessions
- **February-March:** Conduct discovery, design architecture
- **Late March:** Receive Phase 2 fixed-price estimate
- **April:** Secure funding, approve Phase 2
- **May-October:** Phase 2 development
- **July 1:** City budget cycle begins (supports operational costs)

This timeline aligns with your city funding cycle and gives confidence in the numbers.

---

## Comparison to Life Camp System

For context, the Life Camp single-tenant system:
- **Cost:** ~$150,000-$200,000 (estimated based on 75% complete)
- **Timeline:** ~12 months (with gaps)
- **Complexity:** Single organization, defined workflows

Multi-tenant adds:
- **Complexity:** 5x organizations, governance, isolation, integrations
- **Cost:** 1.5x-2.5x the single-tenant system
- **Timeline:** Similar (6-8 months) if well-planned

**This is reasonable:** Multi-tenant is not 5x the cost because:
- Core system already exists (Life Camp)
- Common infrastructure shared across tenants
- Standardization reduces per-tenant cost

---

## Questions to Help Refine Estimate

Before we can narrow the range, we need answers to:

### Technical Questions
1. Can all sites use Life Camp workflows, or do they need custom workflows?
2. What integrations are absolutely required vs. nice-to-have?
3. Will sites accept starting fresh (no historical data)?
4. What level of self-service do tenants need (vs. asking Life Camp to configure)?

### Business Questions
5. What is the total available budget?
6. Is July 1 a hard deadline or aspirational?
7. Can this be phased (2 sites first, then 3 more later)?
8. Who will handle ongoing tenant support (Life Camp or ORSIS)?

### Governance Questions
9. What happens when sites have conflicting requirements?
10. Who has final say on feature prioritization?
11. What is the minimum viable multi-tenant product?
12. What can be deferred to Phase 3?

**Answers to these questions will move the estimate from $275k-$470k range to a +/- 15% fixed price.**

---

## Next Steps

**To move forward, we need:**

1. **Decision:** Which option do you want to pursue?
   - [ ] Option 1: Start with Discovery (RECOMMENDED)
   - [ ] Option 2: Fixed price with strict scope
   - [ ] Option 3: Time & materials (not recommended)

2. **If Option 1 (Discovery):**
   - Approve Phase 1 SOW ($25k-$40k)
   - Provide list of pilot site contacts
   - Schedule initial demo (late January)
   - Identify city stakeholders for interviews

3. **If Option 2 (Fixed Price):**
   - Review and approve strict scope document
   - Confirm all 5 sites agree to constraints
   - Approve $280k SOW
   - Accept risks of scope limitations

4. **Schedule Planning Meeting:**
   - Review this estimate in detail
   - Answer clarifying questions
   - Discuss with city stakeholders
   - Make go/no-go decision

---

## Appendix: Cost Breakdown Assumptions

### Hourly Rates (Blended)
- Senior Developer: $150-$180/hour
- Project Manager: $150-$170/hour
- Architect/Technical Lead: $170-$200/hour
- QA/Testing: $100-$130/hour
- Designer (if needed): $120-$150/hour

### Team Composition (Scenario B - Standard Multi-Tenant)
- Project Manager (Hyun): 200 hours
- Lead Developer (Aksana): 600 hours
- Additional Developers: 800 hours
- QA/Testing: 150 hours
- Discovery/Requirements: 130 hours

**Total:** ~1,880 hours × $150/hour average = $282,000

### Hosting & Infrastructure (Annual - Separate from Development)
- Cloud hosting (AWS/Azure): $500-$1,200/month
- Database hosting: $300-$800/month
- Backup and storage: $100-$300/month
- Monitoring and logging: $100-$200/month
- SSL certificates and security: $50-$150/month

**Estimated Annual Hosting:** $12,000-$30,000/year
- Per tenant (5 sites): $2,400-$6,000/site/year

**Note:** Hosting costs are operational expenses, not included in development estimate.

---

## Summary - One Page

**CLIENT REQUEST:** Estimate for multi-tenant system expansion

**OUR ANSWER:** We need discovery phase first, but here's what we know:

| Approach | Investment | Timeline | Risk Level |
|----------|-----------|----------|------------|
| **Discovery First** ✅ | $25k-$40k then $250k-$350k | 4-6 weeks + 6-8 months | LOW |
| Fixed Price Now | $280k | 6 months | HIGH |
| Time & Materials | $??-$500k+ | Unknown | VERY HIGH |

**RECOMMENDED: Discovery First**
- Small upfront investment ($25k-$40k)
- Accurate pricing after discovery
- Reduces risk dramatically
- Aligns with July 1 city funding cycle

**EXPECTED TOTAL: $325k-$380k** for complete multi-tenant system with 5 pilot sites

**INCLUDES:**
- Multi-tenant architecture
- 5 pilot site onboarding
- Basic integrations
- City reporting
- 6 months support

**NEXT STEP:** Approve Phase 1 discovery to get accurate Phase 2 estimate

---

**Questions?** Let's schedule a call to review this estimate and discuss the best path forward.
