# Multi-Tenant System Analysis for Lifecamp CMS

## Executive Summary

Based on two stakeholder meetings, Lifecamp is transitioning from building a single-organization case management system to creating a multi-tenant platform for Crisis Management System (CMS) providers across NYC's five boroughs. This analysis defines known requirements, identifies critical unknowns, and outlines what needs to be discovered.

---

## KNOWNS: What We Understand

### 1. Current State

**System Development Status**
- Lifecamp case management system is ~75% complete
- Built modules: Client management, Incident management, Event management, Tree of Life
- Incomplete: Mobile/Peace Mobile, Work logs (spreadsheets pending from Kheperah)
- System has NOT been properly UAT tested - only 5 logins over 2 months
- No production data exists in the system yet

**Technical Foundation**
- Built as single-tenant (single-family home architecture)
- Needs conversion to multi-tenant (apartment building/condo model)
- Current system built for Lifecamp-specific workflows

### 2. Stakeholders & Pilot Sites

**Primary Stakeholders**
- Life Camp (Queens) - Lead organization, system originator
- BRAG/David Cava (Location TBD) - Uses Salesforce, 10 years of data
- True to Life (Staten Island)
- Elite Learners (Brooklyn)
- Save in Harlem (Harlem)

**Additional Parties**
- NYC Office of Neighborhood Safety (ONS) / DYCD / MOCH
- City administration (new mayor, deputy mayor meetings planned)
- Potential for 20+ sites in future expansion
- Hospital partners (mentioned but not immediate priority)

**Key Personnel**
- Erica Ford (Life Camp) - Visionary leader, driving multi-tenant expansion
- Kheperah Kearse (Life Camp) - Data architect, workflow designer
- Tiffany Lamela (Life Camp) - Operations
- Cliff (City) - Data person liaison
- Brian Kepler (City administration)

### 3. Business Model & Ownership

**Current Understanding**
- Life Camp will initially own/manage the system
- City of New York will provide funding (starting July 1 budget cycle)
- Each organization will "own their own data" - co-op/condo model
- Life Camp will act as "landlord/super" - responsible for:
  - System maintenance
  - Onboarding new sites
  - Training and support
  - Being primary interface with ORSIS (development team)

**Funding Model**
- City funding will come through collective CMS budget (~$3M mentioned as example)
- Portion allocated to "data department" (like wellness department)
- Each site expected to contribute something (even symbolic $10) for co-ownership
- Foundation grants being pursued: Ford Foundation, Laura Arnold Foundation, Robert Woods Foundation
- Timeline: New budget cycle begins July 1, 2026

### 4. Data & Privacy Requirements

**Data Ownership & Privacy**
- Each organization owns their data completely
- No cross-organization visibility (Life Camp cannot see BRAG's data, etc.)
- Data privacy is critical concern - history of city taking/misusing data
- Client names may be coded/anonymized (numbers, not names)

**Data Sharing with City**
- Organizations export reports to city (city doesn't pull data directly)
- City receives aggregate data only
- Same naming conventions and data points across all sites
- City makes citywide reports from aggregated submissions
- Organizations responsible for their own reporting schedules

**Historical Data Migration**
- **Decision made: Start fresh - no historical data migration for initial pilot**
- Exception: Updated client information only (basic demographics, current status)
- Rationale:
  - City administrations don't want previous administration's data
  - Different sites track different metrics (data would be imbalanced)
  - Standard practice when new systems roll out
  - Reduces complexity and cost
- Future consideration: Organizations may keep parallel systems for their own historical reference

### 5. System Requirements

**Core Functionality (from Lifecamp model)**
- Client/participant management
- Incident tracking and reporting
- De-escalation and intervention logging
- Event management
- Tree of Life (relationship mapping)
- Peace Mobile integration
- Work logs
- Vicarious trauma tracking
- Various reporting capabilities

**Multi-Tenant Requirements**
- Data isolation between organizations
- Shared system infrastructure
- Common naming conventions and data structures
- Standardized reporting formats
- Organization-specific customization capability (TBD extent)

**Integration Needs**
- Salesforce integration (David Cava/BRAG uses this)
- Potential other system integrations (each site may have existing tools)
- Export capabilities for grant reporting, city reporting, federal reporting

### 6. Deployment Timeline Expectations

**Immediate Next Steps (January 2026)**
- Complete Kheperah's spreadsheet documentation (workflow/data model)
- Resume Life Camp system development based on updated specs
- Schedule demo for 4-5 pilot sites (late January suggested)
- Conduct individual discovery sessions with each pilot site

**Mid-term (Before July 1, 2026)**
- Complete Life Camp system build and testing
- Conduct pilot site demos and gather feedback
- Define multi-tenant architecture and requirements
- Develop cost estimates and SOW for multi-tenant expansion
- Secure funding commitments from city/foundations

**Long-term (Post July 1, 2026)**
- New city budget begins with data department funding
- Hire data team (possibly including current city data person)
- Begin multi-tenant development
- Pilot site onboarding
- Training and rollout

---

## UNKNOWNS: Critical Questions to Answer

### 1. Architectural & Technical Unknowns

**Multi-Tenancy Model**
- [ ] What is the exact tenant isolation model?
  - Separate databases per tenant?
  - Shared database with tenant_id filtering?
  - Schema-per-tenant approach?
- [ ] How is tenant data separated at the application level?
- [ ] What happens if Life Camp wants to update the system - how do changes roll out to all tenants?
- [ ] Can individual tenants customize fields, workflows, dropdowns without affecting others?
- [ ] What is the disaster recovery/backup strategy per tenant?

**System Ownership & Administration**
- [ ] Who has super-admin access to see across all tenants (if anyone)?
- [ ] How is the "Life Camp as landlord" role technically implemented?
- [ ] Who can create new tenants/organizations?
- [ ] What level of system configuration can each tenant control?
- [ ] How are system updates/upgrades managed across tenants?

**Integration Architecture**
- [ ] What is the integration pattern for Salesforce and other systems?
- [ ] Is integration one-way (export only) or two-way (sync)?
- [ ] What is the data transformation/mapping strategy?
- [ ] How often does data need to sync with external systems?
- [ ] What happens when integration fails - who is notified, what is the fallback?

### 2. Operational Unknowns

**Onboarding Process**
- [ ] What is the step-by-step onboarding process for a new site?
- [ ] How long does onboarding take?
- [ ] What training is required and who delivers it?
- [ ] What data setup is needed (users, permissions, configurations)?
- [ ] What is the cost per new site to onboard?

**Support & Maintenance**
- [ ] What is the escalation path: Site � Life Camp Data Person � ORSIS?
- [ ] What constitutes a support request vs. a development request?
- [ ] What are the SLAs (response time, resolution time)?
- [ ] How are bugs vs. feature requests prioritized across tenants?
- [ ] Who pays for ongoing maintenance and support?

**Data Management**
- [ ] What is the data retention policy per organization?
- [ ] How do organizations export their data if they leave?
- [ ] What happens to a tenant's data if they stop using the system?
- [ ] What are the backup and recovery procedures per tenant?
- [ ] Who owns the data if Life Camp is no longer the landlord?

### 3. Governance & Legal Unknowns

**Ownership & Control**
- [ ] What happens if city administration changes and pulls funding?
- [ ] What legal agreements are needed between Life Camp and each site?
- [ ] What legal agreements are needed between Life Camp and the city?
- [ ] Can Life Camp transfer ownership to the city or a collective entity later?
- [ ] What are the liability implications for Life Camp as "system owner"?

**Data Privacy & Compliance**
- [ ] What are the specific HIPAA/PHI implications (if any)?
- [ ] What are NYC data privacy requirements?
- [ ] What consent is needed from clients whose data is in the system?
- [ ] Who is liable if there's a data breach at one tenant?
- [ ] What audit trails are required for data access?

**Intellectual Property**
- [ ] Who owns the code/system IP - Life Camp, ORSIS, or shared?
- [ ] Can the system be sold or licensed to other cities?
- [ ] What rights do pilot sites have to the system they're helping design?

### 4. Business Model Unknowns

**Pricing & Cost Structure**
- [ ] What is the total cost to build multi-tenant system?
- [ ] What is the cost per additional tenant?
- [ ] What is the annual maintenance/hosting cost per tenant?
- [ ] How are costs split between sites (equal split, or based on usage/size)?
- [ ] What happens if a site can't pay their portion?

**Scope & Customization**
- [ ] To what extent can the Life Camp model be modified for other sites?
- [ ] What is the process for requesting new features or changes?
- [ ] How are conflicting requirements from different sites resolved?
- [ ] Is there a "standard" vs. "custom" tier of service?
- [ ] What is too custom to include (where do we draw the line)?

### 5. Stakeholder-Specific Unknowns

**Pilot Site Needs Assessment** (Must discover through interviews)
For each pilot site, we need to understand:

- [ ] Current data collection methods (spreadsheets, databases, systems)
- [ ] Current data volume (clients, incidents, events per month/year)
- [ ] Number of users who will need access
- [ ] Specific workflows unique to their organization
- [ ] Required fields/data points beyond Life Camp model
- [ ] Reporting requirements (grants, city, funders)
- [ ] Integration needs with existing systems
- [ ] Training capacity and technical literacy of staff
- [ ] Decision-making authority and timeline
- [ ] Budget/funding sources for their portion
- [ ] Privacy/security concerns specific to their work

**City Requirements** (Must discover through city meetings)
- [ ] What specific metrics does the city need to track citywide?
- [ ] What reporting frequency and format does the city require?
- [ ] What is the city's role in system governance?
- [ ] Will the city eventually take full ownership?
- [ ] What are the city's data security and compliance requirements?
- [ ] Who at the city has authority to make decisions about this system?

### 6. Project Management Unknowns

**Scope Definition**
- [ ] Is multi-tenant expansion Phase 2 or a separate project?
- [ ] What is included in "multi-tenant" - just 5 pilot sites or architecting for 100+?
- [ ] What is the minimum viable multi-tenant product (MVP)?
- [ ] What features can be deferred to future phases?

**Team & Resources**
- [ ] When will Life Camp hire their internal data person?
- [ ] What level of involvement is expected from ORSIS vs. Life Camp team?
- [ ] Will there be a dedicated project manager for multi-tenant expansion?
- [ ] What is Kheperah's ongoing role (data architect, trainer, support)?

---

## WHAT WE NEED TO FIND OUT: Discovery Plan

### Phase 1: Complete Life Camp System (Immediate - January 2026)

**Priority 1: Finalize Requirements**
1. Receive and review Kheperah's complete spreadsheet documentation
2. Identify gaps between current system and documented requirements
3. Estimate rework and new development needed
4. Create updated project plan and budget for Life Camp completion

**Priority 2: Enable UAT Testing**
1. Get Life Camp team to actively use the system daily
2. Focus on client management module first (foundational)
3. Collect feedback systematically (what works, what doesn't, what's missing)
4. Iterate quickly on issues found

### Phase 2: Multi-Tenant Discovery (Late January - February 2026)

**Activity 1: Initial Demo Presentation**
- Audience: 4-5 pilot sites + city representatives
- Location: DYCD or MOCH (centrally located, in-person)
- Content: High-level system walkthrough, Life Camp use case, vision for multi-tenant
- Goals:
  - Generate excitement and buy-in
  - Surface major concerns or objections
  - Identify which sites are truly committed
- Deliverable: Document of questions, concerns, and initial feedback

**Activity 2: Individual Site Discovery Sessions** (1-2 hours each)
For each pilot site, conduct structured interviews to understand:

*Current State*
- What tools/systems do you use today?
- What works well? What doesn't?
- What data do you currently track?
- How many staff members manage data?

*Requirements*
- What do you need that Life Camp model doesn't show?
- What Life Camp features don't apply to you?
- What reports do you need to generate?
- Who do you report to (funders, city, etc.)?

*Integration & Migration*
- Do you have existing data systems?
- Do you need to integrate with other tools?
- What historical data matters to you?

*Operational Readiness*
- How many users will need access?
- What is your team's technical comfort level?
- Who will be the point person for this system?
- What training/support do you need?

*Decision Making*
- Who has authority to commit your organization?
- What is your budget/funding situation?
- What are your concerns or hesitations?

**Activity 3: City Stakeholder Discovery**
Meet with Cliff, Brian Kepler, and other city representatives:
- What are the city's goals for this system?
- What data does the city need to collect?
- What is the governance structure?
- What is the funding mechanism and timeline?
- What are the city's compliance/security requirements?
- Who owns the system long-term?

### Phase 3: Multi-Tenant Architecture & Planning (March - April 2026)

**Based on discovery findings, define:**

1. **Technical Architecture**
   - Tenant isolation model
   - Data model adjustments for multi-tenancy
   - Integration architecture
   - Hosting and infrastructure approach
   - Security and access control model

2. **Operational Model**
   - Onboarding process and timeline
   - Support and escalation model
   - Training approach
   - Governance structure

3. **Cost & Pricing**
   - Development cost for multi-tenant conversion
   - Cost per site to onboard
   - Annual maintenance and hosting costs
   - Pricing model (equal split, tiered, usage-based)

4. **Project Plan**
   - Detailed SOW for multi-tenant development
   - Timeline with milestones
   - Deliverables
   - Assumptions and dependencies
   - Risks and mitigation strategies

5. **Legal & Governance**
   - Ownership structure
   - Data privacy agreements
   - Terms of service per tenant
   - Liability and insurance considerations

### Phase 4: Secure Funding & Approvals (May - June 2026)

- Finalize cost estimates and budget
- Present to city for July 1 budget inclusion
- Pursue foundation grants
- Execute agreements with pilot sites
- Hire Life Camp data team

---

## Key Risks & Considerations

### Risk 1: Life Camp System Not Proven
**Issue:** Building multi-tenant architecture on top of an untested foundation is risky. If fundamental workflow issues emerge during UAT, it will require rework across all tenants.

**Mitigation:**
- Pause multi-tenant planning until Life Camp system is in production use
- Require 30-60 days of real usage before finalizing multi-tenant plans
- Treat Life Camp completion as prerequisite, not parallel track

### Risk 2: Unclear Ownership & Governance
**Issue:** "Life Camp owns it" vs. "City owns it" vs. "Co-op model" is unresolved. This affects legal liability, decision-making authority, and long-term sustainability.

**Mitigation:**
- Conduct legal consultation on ownership models
- Define clear governance structure before multi-tenant development
- Create operating agreement between Life Camp, city, and pilot sites

### Risk 3: Scope Creep from Multiple Stakeholders
**Issue:** Each site will have opinions, customization requests, and "must-haves." Without clear boundaries, scope will balloon.

**Mitigation:**
- Define non-negotiable "core" features vs. "nice to haves"
- Establish change request process with impact assessment
- Set expectations that v1.0 follows Life Camp model, customization comes later
- Use data from discovery to identify common requirements only

### Risk 4: Integration Complexity
**Issue:** Integrating with Salesforce and unknown other systems could be significantly more complex and expensive than anticipated.

**Mitigation:**
- Clarify integration requirements early (one-way export vs. two-way sync)
- Consider integration as optional "add-on" per site, not core feature
- Price integration separately
- Start with export-only (simplest), add imports later if needed

### Risk 5: Funding & Timeline Uncertainty
**Issue:** July 1 budget deadline is aggressive given unknowns. If funding doesn't materialize, project stalls.

**Mitigation:**
- Create phased funding approach (pilot phase, expansion phase)
- Pursue multiple funding sources (city, foundations, site contributions)
- Define minimum viable multi-tenant product that fits realistic budget
- Have contingency if city funding delayed

### Risk 6: Life Camp as Single Point of Failure
**Issue:** If Life Camp is the landlord, their operational capacity becomes the bottleneck. They're already stretched thin.

**Mitigation:**
- Hiring data team is critical dependency - must happen early
- ORSIS needs direct relationship with data team, not just Life Camp leadership
- Document everything so knowledge isn't siloed
- Build self-service capabilities into system (user guides, admin tools)

---

## Recommended Approach

### Treat as Two Separate Projects

**Project 1: Life Camp Case Management System**
- SOW: Existing agreement
- Scope: Complete the Life Camp-specific system (remaining 25%)
- Timeline: Jan-April 2026
- Deliverable: Production-ready system with Life Camp data and users
- Budget: Existing SOW budget

**Project 2: Multi-Tenant Expansion**
- SOW: New time & materials agreement for discovery and planning
- Scope:
  - Phase A (Discovery): Site interviews, requirements gathering, architecture planning
  - Phase B (Development): Multi-tenant conversion and pilot site onboarding
- Timeline:
  - Phase A: Feb-April 2026
  - Phase B: May-September 2026 (depends on funding)
- Deliverable:
  - Phase A: Requirements document, architecture design, detailed SOW/budget for Phase B
  - Phase B: Multi-tenant system with 4-5 pilot sites live
- Budget: TBD based on discovery findings

### Why This Approach?

1. **Reduces Risk:** Prove Life Camp system works before scaling
2. **Provides Clarity:** Discovery phase answers unknowns before committing to large development
3. **Manages Expectations:** Clear phase gates prevent "while we're at it" scope creep
4. **Enables Accurate Pricing:** Can't price what we don't understand yet
5. **Allows for Funding Cycles:** Discovery can proceed while securing funding for build

---

## Rationale for Separate SOWs: Life Camp Database System and Multi-Tenant Expansion

### Distinct Project Phases and Complexity

#### 1. Life Camp Initial Development Phase

**Focused Scope**: Currently building a foundational case management system

**Current Status:**
- Approximately 75% complete
- Requires detailed UAT (User Acceptance Testing)
- Needs comprehensive feedback and refinement from Life Camp team
- Kheperah's spreadsheet documentation in final stages - critical for completing remaining 25%
- System must be proven and validated with real Life Camp usage before replication

**Development Characteristics:**
- Single organization with known workflows
- Deep collaboration with established stakeholders (Erica, Kheperah, Tiffany)
- Iterative refinement of specific features (Client management, Incident tracking, Peace Mobile, Work logs)
- Focus on perfecting the "model home" before building the apartment complex
- Room-by-room system development with detailed feedback loops

#### 2. Multi-Tenant Expansion Phase

**Strategic Objectives:**
- Develop a scalable system for multiple organizations across NYC's five boroughs
- Create integration capabilities (Salesforce, potential hospital systems, city databases)
- Establish data sharing and privacy protocols (tenant isolation, co-op ownership model)
- Build "landlord" administrative capabilities for Life Camp to manage multiple tenants

**Development Characteristics:**
- Multi-stakeholder engagement (5 pilot sites + city administration)
- Strategic architectural decisions (database-per-tenant vs. shared schemas)
- Complex governance and ownership considerations
- Integration framework requiring compatibility with diverse external systems
- Scalability planning for potential 20+ organizations

### Compelling Reasons for Separate SOWs

#### 1. Different Engagement Levels

**Life Camp SOW:**
- **Intensive, hands-on development** with daily/weekly collaboration
- Deep dive into Life Camp's specific processes and needs
- Requires intimate understanding of their workflows (de-escalation, Tree of Life, vicarious trauma tracking)
- Focus on perfecting initial system architecture with existing known stakeholders
- Detailed room-by-room system development (client module, incident module, etc.)
- Heavy involvement in UAT testing and feedback incorporation
- Building the foundation that everything else depends on

**Multi-Tenant SOW:**
- **Strategic planning and discovery-driven** approach
- Broader stakeholder engagement across multiple organizations with different cultures
- Complex integration considerations requiring research and vendor coordination
- Interviewing multiple sites about their specific needs (what do they track? what systems do they use?)
- Balancing competing requirements from different organizations
- Architectural decisions that affect system scalability and long-term viability
- Less coding, more planning, negotiation, and consensus-building
- Discovery work to understand: Does BRAG need Salesforce integration? What does Elite Learners track that Life Camp doesn't?

#### 2. Distinct Resource Allocation

**Different Team Compositions Required:**

*Life Camp SOW:*
- Developers (building features)
- Kheperah (domain expert, workflow designer)
- Life Camp team (UAT testing, feedback)
- Focus: Heads-down development

*Multi-Tenant SOW:*
- Project Manager/Business Analyst (stakeholder interviews, requirements gathering)
- System Architect (designing multi-tenant infrastructure)
- Integration Specialist (Salesforce, external systems)
- Developers (implementing multi-tenant architecture)
- Multiple pilot site representatives (discovery sessions)
- City stakeholders (governance, reporting requirements)
- Focus: Discovery, architecture, and stakeholder management

**Varied Skill Sets Needed:**
- Life Camp: Deep technical development, iterative feature building
- Multi-Tenant: Strategic planning, integration architecture, stakeholder facilitation, governance design

**Separate Budgeting and Cost Tracking:**
- Life Camp: Fixed scope based on known requirements (remaining 25%)
- Multi-Tenant: Discovery phase to determine actual scope, then fixed-price development based on findings
- Clearer accountability: "Where did the budget go?" can be answered precisely for each project
- Funding sources may differ: Life Camp from current contracts, Multi-Tenant from city budget (July 1) + foundations

#### 3. Risk Management

**Allows for Clear Milestone Tracking:**
- Life Camp milestones: Complete client module, complete incident tracking, complete Peace Mobile, UAT completion, production launch
- Multi-Tenant milestones: Discovery complete, architecture approved, first pilot site onboarded, all sites live
- Can measure progress independently without confusion

**Enables Independent Progress Evaluation:**
- Life Camp can succeed (be production-ready and in use) even if Multi-Tenant is delayed
- Multi-Tenant funding delays don't block Life Camp completion
- Can demonstrate ROI from Life Camp system before investing in expansion
- Pilot sites see working system before committing their organizations

**Provides Flexibility in Scaling and Adaptation:**
- If discovery reveals multi-tenant is more complex than expected, can adjust without impacting Life Camp
- If Life Camp needs more refinement, doesn't delay multi-tenant planning
- Can pause multi-tenant if funding doesn't materialize on July 1
- Can add/remove pilot sites based on discovery findings without renegotiating entire SOW
- Allows for phased rollout: Start with 2 sites, validate approach, then add remaining 3

**Risk Mitigation:**
- **Building on unproven foundation:** If Life Camp system has fundamental issues, fixing them before multi-tenant prevents 5x rework
- **Scope creep:** Each pilot site will have requests. Separate SOW allows controlled change management without impacting Life Camp budget
- **Stakeholder conflicts:** When BRAG wants Salesforce integration but Elite Learners wants different features, separate SOW clarifies: "That's multi-tenant scope, not Life Camp scope"

#### 4. Different Success Criteria

**Life Camp SOW Success:**
- System is in daily production use at Life Camp
- Staff can manage clients, track incidents, generate reports
- Data integrity and workflow validation complete
- Team trained and comfortable with system
- Measurable: "Life Camp stopped using spreadsheets and now uses the system exclusively"

**Multi-Tenant SOW Success:**
- 5 pilot sites successfully onboarded with isolated data
- Each organization owns and manages their data
- Life Camp can act as "landlord" managing tenants
- City receives standardized reports from all sites
- Integration with Salesforce (and other systems) functioning
- Scalable architecture proven (can add more sites without architectural changes)
- Measurable: "5 sites using system, zero cross-tenant data leaks, city getting monthly reports"

### Key Multi-Tenant Considerations

Based on meeting discussions, these critical multi-tenant challenges warrant a separate SOW:

**Data Integration Complexities:**
- Salesforce integration for BRAG (10 years of historical data in their system)
- Potential hospital system integrations (mentioned but not immediate)
- Police database connections (for verification/incident coordination)
- Each site may have different existing systems requiring custom integration logic
- One-way export vs. two-way sync decisions per integration
- Data transformation and mapping (BRAG's "intervention" may be Life Camp's "de-escalation")

**Tenant Data Visibility and Access Controls:**
- Life Camp cannot see BRAG's data (and vice versa)
- City can receive aggregate reports but not access raw tenant data
- Life Camp as "landlord" needs maintenance access without data visibility
- Role-based access control across tenant boundaries
- Audit logging: Who accessed what data from which tenant?
- Super-admin role definition: Does anyone have cross-tenant visibility?

**Potential Varying Data Migration Needs:**
- Current decision: No historical data migration (start fresh)
- Exception: Basic client information (demographics, current status)
- But: Some sites may change their mind (Reverend Wendy mentioned wanting historical cross-reference)
- Risk: If 1 of 5 sites needs migration, affects architecture and timeline
- Each site's data is in different format (Salesforce, Excel, Google Sheets, paper)
- Data cleaning and validation required before import
- This complexity needs separate budget allocation and timeline

**Scalability and Performance:**
- Architecting for 5 sites now, but 20+ sites later
- Database strategy: Separate database per tenant vs. shared database with tenant filtering
- Performance impact: Can system handle 20 organizations with 100 users each?
- Backup and recovery: Per-tenant backups or system-wide?
- Hosting costs: How does cost scale with number of tenants?

**Governance and Ownership:**
- Who decides when a feature request gets implemented across all tenants?
- What happens when pilot sites have conflicting requirements?
- How are system updates rolled out without disrupting all tenants?
- What if Life Camp wants to add a feature other sites don't need (or vice versa)?
- Legal agreements between Life Camp and each pilot site
- Data ownership documentation and compliance

### Recommended SOW Approach

#### Life Camp SOW (Current - Complete First)

**Focus:** Current system refinement and validation

**Key Activities:**
1. **Detailed UAT and Feedback Incorporation**
   - Receive and analyze Kheperah's complete spreadsheet documentation
   - Identify gaps between current system and documented requirements
   - Prioritize and implement missing features (Peace Mobile, Work logs)
   - Iterative testing with Life Camp team
   - Bug fixes and refinement based on real usage

2. **Prepare for Initial Deployment**
   - Data migration: Import Life Camp's existing client data
   - User training for Life Camp staff
   - Documentation and user guides
   - Production deployment and go-live support
   - Post-launch support and stabilization

**Deliverable:** Production-ready, validated system in daily use at Life Camp

**Timeline:** 2-3 months (January-March 2026)

**Budget:** Remaining budget from existing SOW

**Success Metric:** Life Camp staff using system daily for all case management activities

#### Multi-Tenant Expansion SOW (Start After Life Camp Validation)

**Focus:** Strategic planning, architecture design, and multi-tenant development

**Phase A: Discovery and Planning (4-6 weeks)**

**Key Activities:**
1. **Site Needs Assessment**
   - Individual discovery sessions with each of 5 pilot sites
   - Document requirements, workflows, and integration needs
   - Identify commonalities and differences across sites
   - Assess technical readiness and training needs

2. **City Stakeholder Engagement**
   - Interview city representatives (Cliff, Brian Kepler, others)
   - Define city's reporting requirements and governance model
   - Clarify compliance and security requirements
   - Confirm funding and timeline commitments

3. **Integration Framework Development Planning**
   - Assessment of Salesforce integration requirements (BRAG)
   - Identify other integration needs across pilot sites
   - Design integration architecture (APIs, data mapping, sync frequency)
   - Cost estimation for each integration

4. **Scalability Considerations**
   - Multi-tenant architecture design (tenant isolation model)
   - Database strategy (separate vs. shared, performance implications)
   - Hosting and infrastructure planning (costs scale with tenant count)
   - Admin tools for "landlord" role (tenant management, monitoring)

**Deliverables:**
- Requirements document for each pilot site
- City requirements and governance document
- Multi-tenant architecture design
- Integration specifications
- Detailed SOW and fixed-price estimate for Phase B

**Budget:** $25,000-$40,000

**Phase B: Development and Onboarding (5-7 months)**

**Key Activities:**
1. **Multi-Tenant Architecture Implementation**
   - Convert single-tenant to multi-tenant infrastructure
   - Implement tenant isolation and data security
   - Build admin dashboard for Life Camp "landlord" role
   - Develop tenant configuration and management tools

2. **Integration Development**
   - Salesforce integration for BRAG
   - Any other integrations identified in discovery
   - Testing and validation of data flows

3. **Site-Specific Customizations**
   - Implement common requirements across all sites
   - Handle site-specific customizations within defined limits
   - Balance standardization with necessary flexibility

4. **Pilot Site Onboarding**
   - Onboard 5 pilot sites in phases (validate with 2, then add 3)
   - Training and documentation for each site
   - Data setup and user provisioning
   - Go-live support per site

5. **City Reporting and Governance**
   - Implement city reporting export capabilities
   - Set up governance workflows
   - Document operational procedures

**Deliverables:**
- Multi-tenant system with 5 pilot sites live
- Integration with external systems operational
- City receiving reports from all sites
- Life Camp managing system as "landlord"
- Documentation and training materials

**Budget:** $250,000-$350,000 (based on discovery findings)

**Timeline:** May-October 2026 (aligns with July 1 city budget)

### Financial and Operational Benefits of Separate SOWs

#### Clear Budget Allocation
- **Life Camp:** $X for completing known scope (remaining 25%)
- **Multi-Tenant Discovery:** $25k-$40k for answering unknowns
- **Multi-Tenant Build:** $250k-$350k for development based on validated requirements
- Total project visibility: Know exactly where money is going at each stage

#### Transparent Cost Tracking
- Can report: "Life Camp SOW: 90% complete, on budget"
- Separately: "Multi-Tenant Discovery: 50% complete, 3 of 5 site interviews done"
- No confusion about which costs belong to which initiative
- Foundation and city funders can see clear ROI per dollar invested

#### Ability to Adjust Scope Independently
- If Life Camp needs additional feature (e.g., enhanced Tree of Life visualization), doesn't require renegotiating multi-tenant SOW
- If pilot site drops out during discovery, can adjust multi-tenant scope without affecting Life Camp budget
- Change requests are scoped to specific SOW: "That's a multi-tenant feature, here's the impact to that SOW"

#### Reduced Financial Risk
- **Life Camp risk:** Low - known scope, existing relationships, 75% complete already
- **Multi-Tenant risk:** Higher - many unknowns, multiple stakeholders, complex integrations
- By separating SOWs, Life Camp investment is protected even if multi-tenant faces challenges
- Can pause multi-tenant if funding delayed without abandoning completed Life Camp system
- Discovery phase ($25k-$40k) de-risks the larger investment ($250k-$350k) by validating assumptions first

#### Enables Phased Funding
- Life Camp: Current funding sources
- Multi-Tenant Discovery: Can be funded from current budget or small grant
- Multi-Tenant Build: Requires larger funding (city budget starting July 1, foundation grants)
- Timing flexibility: Don't need all funding at once, can match funding cycles

#### Better Stakeholder Management
- Life Camp team knows their SOW and can focus on UAT without distraction
- Pilot sites understand they're part of separate initiative with own timeline
- City stakeholders see clear separation: "We're funding the multi-tenant expansion, not the Life Camp base system"
- Easier to communicate progress: "Life Camp system is live and working, multi-tenant expansion is in discovery phase"

### Conclusion

Separate SOWs provide the necessary flexibility, clarity, and strategic focus to successfully develop this innovative, city-wide database system.

**Key Benefits:**
1. **Risk Management:** Validate Life Camp system before scaling to 5 organizations
2. **Financial Clarity:** Clear budget tracking and cost allocation per initiative
3. **Stakeholder Alignment:** Each group knows their role and timeline
4. **Flexibility:** Can adjust one SOW without impacting the other
5. **Success Measurement:** Clear milestones and deliverables per project
6. **Funding Strategy:** Match SOW phases to funding availability cycles

**This approach transforms a complex, risky initiative into manageable, sequential projects with clear gates and deliverables at each stage.**

By treating these as separate SOWs, we:
- Build on proven foundation (Life Camp system validated before replication)
- Reduce financial risk (invest in discovery before committing to large build)
- Manage stakeholder expectations (clear scope per phase)
- Enable accurate pricing (answer unknowns before estimating)
- Align with funding cycles (discovery now, build when July 1 budget available)

**The result:** Higher probability of success, lower risk of cost overruns, and clearer path to sustainable, scalable multi-tenant system serving NYC's crisis management community.

---

## Success Criteria

**For Multi-Tenant System to be Successful:**

1. **Technical Success**
   - System supports 5 pilot sites with complete data isolation
   - Each site can manage their own users, data, and reports
   - System is stable, secure, and performant
   - Integration with external systems works reliably

2. **Operational Success**
   - Sites are actively using the system daily
   - Support requests are manageable and addressed promptly
   - Training and onboarding processes are smooth
   - Life Camp data team can manage without constant ORSIS involvement

3. **Business Success**
   - Funding is secured for ongoing maintenance
   - All pilot sites are contributing their share
   - City is receiving the data they need in the format they need
   - Model is sustainable and can scale to 20+ sites

4. **User Success**
   - Staff at each site find system valuable and usable
   - System saves time vs. previous manual processes
   - Data quality is high (not just garbage in/garbage out)
   - Organizations feel ownership and trust in the system

---

## Next Steps - Summary

**Immediate (This Week)**
1. Receive Kheperah's completed spreadsheet documentation
2. Review and identify gaps in current Life Camp system
3. Create updated estimate for Life Camp completion

**Short Term (Next 2-4 Weeks)**
1. Schedule and conduct demo for pilot sites + city
2. Schedule individual discovery sessions with each pilot site
3. Draft separate SOW for multi-tenant discovery phase

**Medium Term (Next 2-3 Months)**
1. Complete discovery interviews
2. Document findings and requirements
3. Design multi-tenant architecture
4. Create detailed SOW and budget for multi-tenant build
5. Support funding applications and proposals

**Long Term (Post-Discovery)**
1. Secure funding commitments
2. Execute multi-tenant build SOW
3. Develop multi-tenant system
4. Onboard pilot sites
5. Iterate based on feedback

---

## Open Questions for Client

1. **Budget:** What is the total available/expected budget for multi-tenant expansion?

2. **Timeline:** Is July 1 budget cycle a hard deadline, or can multi-tenant rollout happen in phases over longer period?

3. **Ownership:** Does Life Camp want to be the long-term owner/operator, or is the goal to transition to city or collective ownership?

4. **Scope:** Is the goal to architect for 5 sites or 100+ sites? This significantly impacts architecture decisions.

5. **Priorities:** If we must choose, is it better to:
   - Build multi-tenant quickly with fewer features?
   - Perfect Life Camp system first, multi-tenant later?
   - Balance both but accept longer timeline?

6. **Decision Making:** Who has final authority on feature prioritization when sites disagree?

7. **Funding:** What is Plan B if city funding doesn't come through on July 1?

---

**Document Version:** 1.0
**Date:** January 16, 2026
**Author:** Analysis based on Meeting 1 and Meeting 2 transcripts
