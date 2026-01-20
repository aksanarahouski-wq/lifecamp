# Mobile Optimization - Jira Backlog
**Project:** LifeCamp - Client Case Management System
**Epic:** Mobile Optimization Initiative
**Created:** 2025-12-01
**Total Estimated Effort:** 71-96 hours (9-12 developer days)
**Timeline:** 7-8 weeks

---

## Executive Summary

This backlog contains **20 recommended Jira tickets** to implement mobile optimization across 18 tables and 10 modals in the LifeCamp application. The work is organized into 7 phases, prioritizing critical workflow blockers first.

### Impact
- **Current State:** Field staff cannot effectively use mobile devices for enrollment management and case work
- **Target State:** Full mobile optimization enabling 100% of workflows on mobile devices
- **Business Value:** Increased field staff productivity, faster client service delivery, reduced support requests

### Components Affected
- **18 Tables:** Main list pages + client detail tabs
- **10 Modals:** Enrollment modals, detail views, visualization modals
- **Total:** 28 components requiring optimization

---

## Table of Contents
1. [Epic Structure](#epic-structure)
2. [Phase 1: Critical Enrollment Modals (2 tickets)](#phase-1-critical-enrollment-modals)
3. [Phase 2: High-Priority Main Pages (4 tickets)](#phase-2-high-priority-main-pages)
4. [Phase 3: Client Detail Tabs - Activity & Services (4 tickets)](#phase-3-client-detail-tabs---activity--services)
5. [Phase 4: Client Detail Tabs - Programs & Needs (2 tickets)](#phase-4-client-detail-tabs---programs--needs)
6. [Phase 5: Justice Tab + Modals (3 tickets)](#phase-5-justice-tab--modals)
7. [Phase 6: Detail View Modals Quick Fixes (1 ticket)](#phase-6-detail-view-modals-quick-fixes)
8. [Phase 7: Remaining Admin Pages (2 tickets)](#phase-7-remaining-admin-pages)
9. [Phase 8: Optional Enhancements (2 tickets)](#phase-8-optional-enhancements)
10. [Dependencies & Technical Notes](#dependencies--technical-notes)

---

## Epic Structure

### Epic: Mobile Optimization Initiative
**Epic Key:** LIFE-XXX
**Priority:** High
**Labels:** mobile, optimization, UX, field-staff

**Epic Description:**
Implement comprehensive mobile optimization across the LifeCamp application to enable field staff to perform all workflows on mobile devices. This includes optimizing 18 tables with mobile card views and fixing 10 modals for proper mobile display.

**Success Criteria:**
- Zero horizontal scrolling on mobile devices
- All touch targets ≥ 44x44px
- Field staff can complete enrollment workflows on mobile
- 100% of tables have mobile optimization
- Support tickets for mobile issues reduced by 80%

**References:**
- Technical Specification: `/Planning/COMPLETE-MOBILE-OPTIMIZATION-AUDIT.md`
- Implementation Guide: `/Planning/mobile-optimization-implementation-plan.md`
- Reference Pattern: `/components/client/ClientCard.vue`

---

## Phase 1: Critical Enrollment Modals

**Phase Duration:** Week 1-2
**Phase Priority:** CRITICAL - Workflow Blocker
**Phase Effort:** 13-18 hours

### LIFE-001: Program Enrollment Requests - Full-Screen Mobile Page

**Type:** Story
**Priority:** Critical
**Labels:** mobile, enrollment, workflow-blocker, phase-1
**Estimated Effort:** 6-9 hours
**Sprint Points:** 8

**Description:**
Convert Program Enrollment Requests modal to use a full-screen page on mobile devices while maintaining the modal dialog on desktop. This enables case managers to review and approve/deny program enrollment requests on mobile devices.

**Current State:**
- Modal opens at 80vw width (= 300px on iPhone SE)
- Contains BrowseTable with 7 columns (~1,140px minimum width)
- Requires 3.8x horizontal scrolling on mobile
- Critical workflow blocker for field staff

**Solution:**
- Create full-screen page: `/admin/programs/[id]/enrollment-requests`
- Implement mobile detection in parent page
- Mobile (<768px): Navigate to full-screen page
- Desktop (≥768px): Continue using modal
- Create/reuse EnrollmentRequestMobileCard component

**Acceptance Criteria:**
- [ ] New page created at `/admin/programs/[id]/enrollment-requests`
- [ ] EnrollmentRequestMobileCard component created (if not exists)
- [ ] Mobile detection implemented in `pages/admin/programs/index.vue`
- [ ] Mobile: Clicking "View Requests" navigates to full-screen page
- [ ] Desktop: Modal opens as before
- [ ] Back button works correctly on mobile
- [ ] Summary cards use responsive grid (grid-cols-2)
- [ ] All enrollment data displayed in mobile cards
- [ ] Status dropdown (EnrollmentStatusSelect) works on mobile
- [ ] Status change confirmation dialogs work correctly
- [ ] Data refreshes after status updates
- [ ] No horizontal scrolling
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **New file:** `pages/admin/programs/[id]/enrollment-requests.vue`
- **New/updated component:** `components/admin/EnrollmentRequestMobileCard.vue`
- **File to update:** `pages/admin/programs/index.vue` (line 40-44)
- **Modal to preserve:** `components/admin/ProgramRequestsModal.vue` (desktop only)
- **Pattern:** Section 5.2 in implementation plan

**Implementation Notes:**
```vue
// Mobile detection logic
const isMobile = computed(() => window.innerWidth < 768);

const openRequestsModal = (program: Program) => {
  if (isMobile.value) {
    router.push(`/admin/programs/${program.id}/enrollment-requests`);
  } else {
    dialog.open(ProgramRequestsModal, { /* ... */ });
  }
};
```

**Testing Checklist:**
- [ ] Chrome DevTools device emulation (iPhone SE, iPhone 14, iPad)
- [ ] Real iOS device testing
- [ ] Real Android device testing
- [ ] Desktop modal still functions correctly
- [ ] Navigation flow: Programs → Requests → Back
- [ ] Status updates work and refresh data
- [ ] Confirmation dialogs appear correctly

**Dependencies:**
- EnrollmentRequestMobileCard component (may be shared with LIFE-002)

**Related Tickets:**
- LIFE-002 (Service Enrollment Requests - similar implementation)

---

### LIFE-002: Service Enrollment Requests - Full-Screen Mobile Page

**Type:** Story
**Priority:** Critical
**Labels:** mobile, enrollment, workflow-blocker, phase-1
**Estimated Effort:** 6-9 hours
**Sprint Points:** 8

**Description:**
Convert Service Enrollment Requests modal to use a full-screen page on mobile devices while maintaining the modal dialog on desktop. This enables case managers to review and approve/deny service enrollment requests on mobile devices.

**Current State:**
- Modal opens at 90vw width (= 337px on iPhone SE)
- Contains BrowseTable with 9 columns (~1,460px minimum width)
- Requires 4.3x horizontal scrolling on mobile
- Worse than Program Requests (2 additional columns)
- Critical workflow blocker for field staff

**Solution:**
- Create full-screen page: `/admin/services/[id]/enrollment-requests`
- Implement mobile detection in parent page
- Mobile (<768px): Navigate to full-screen page
- Desktop (≥768px): Continue using modal
- Reuse EnrollmentRequestMobileCard component from LIFE-001

**Acceptance Criteria:**
- [ ] New page created at `/admin/services/[id]/enrollment-requests`
- [ ] EnrollmentRequestMobileCard component reused/adapted for services
- [ ] Mobile detection implemented in `pages/admin/services/index.vue`
- [ ] Mobile: Clicking "View Requests" navigates to full-screen page
- [ ] Desktop: Modal opens as before
- [ ] Back button works correctly on mobile
- [ ] Summary cards use responsive grid (grid-cols-2)
- [ ] All service enrollment data displayed (including Outcomes, Date Completed)
- [ ] Status dropdown (EnrollmentStatusSelect) works on mobile
- [ ] Status change confirmation dialogs work correctly
- [ ] Data refreshes after status updates
- [ ] No horizontal scrolling
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **New file:** `pages/admin/services/[id]/enrollment-requests.vue`
- **Component to reuse:** `components/admin/EnrollmentRequestMobileCard.vue` (add type prop: 'program' | 'service')
- **File to update:** `pages/admin/services/index.vue` (line 33-37)
- **Modal to preserve:** `components/admin/ServiceRequestsModal.vue` (desktop only)
- **Pattern:** Section 5.2 in implementation plan

**Service-Specific Fields:**
- Date Completed
- Outcomes (text field)

**Implementation Notes:**
```vue
// EnrollmentRequestMobileCard should accept type prop
<EnrollmentRequestMobileCard
  :data="request"
  type="service"  // or "program"
  @update-status="updateStatus"
/>
```

**Testing Checklist:**
- [ ] Chrome DevTools device emulation (iPhone SE, iPhone 14, iPad)
- [ ] Real iOS device testing
- [ ] Real Android device testing
- [ ] Desktop modal still functions correctly
- [ ] Service-specific fields (Outcomes, Date Completed) display correctly
- [ ] Navigation flow: Services → Requests → Back
- [ ] Status updates work and refresh data

**Dependencies:**
- EnrollmentRequestMobileCard component from LIFE-001

**Related Tickets:**
- LIFE-001 (Program Enrollment Requests - same pattern)

---

## Phase 2: High-Priority Main Pages

**Phase Duration:** Week 3-4
**Phase Priority:** High - Frequently Accessed
**Phase Effort:** 15-21 hours

### LIFE-003: Admin Programs - Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, admin, tables, phase-2
**Estimated Effort:** 5-7 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Admin Programs page (Active and Closed Programs tables) using BrowseTable mobile-card slot pattern.

**Current State:**
- 2 tables: Active Programs + Closed Programs
- Active Programs: 10 columns with complex enrollment data
- Total minimum width: ~1,500px
- Multiple action buttons (5 total)
- Enrollment request status counts in multi-line display

**Solution:**
- Create ProgramMobileCard component
- Add mobile-card slot to both BrowseTable instances
- Use grid layout for enrollment stats
- Implement overflow menu for 5 actions

**Acceptance Criteria:**
- [ ] ProgramMobileCard component created at `components/admin/ProgramMobileCard.vue`
- [ ] mobile-card slot added to Active Programs table
- [ ] mobile-card slot added to Closed Programs table
- [ ] Desktop view remains unchanged
- [ ] All program data displayed in mobile cards:
  - [ ] Program name, partner name
  - [ ] Category, provider, slots filled
  - [ ] Start/end dates
  - [ ] Stipend indicator (icon)
  - [ ] Enrollment request counts (collapsed/expandable)
  - [ ] Status badge
- [ ] All 5 actions accessible (View Requests, View Details, Edit, Close, Delete)
- [ ] Enrollment stats displayed in compact grid (grid-cols-3)
- [ ] Closed programs have visual indicator (red border/background)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `pages/admin/programs/index.vue` (lines 177-465)
- **New component:** `components/admin/ProgramMobileCard.vue`
- **Tables:** 2 (Active Programs at lines 177-335, Closed Programs at lines 342-465)
- **Columns:** 10
- **Actions:** View Requests, View Details, Edit, Close, Delete
- **Complexity:** High
- **Pattern:** Section 4.1 in implementation plan

**Card Layout:**
```
┌─────────────────────────────────┐
│ Program Name          [Status]  │
│ Partner Name                    │
├─────────────────────────────────┤
│ Category: Education             │
│ Slots: 15/20      Stipend: ✓   │
│ Start: 2024-01-01               │
│ End: 2024-12-31                 │
├─────────────────────────────────┤
│ Enrollments:                    │
│ Pending: 2  Enrolled: 15        │
│ Completed: 8                    │
├─────────────────────────────────┤
│ Created: 2024-01-01 by John    │
├─────────────────────────────────┤
│ [View Details] [Edit] [...]    │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Both Active and Closed Programs tables work on mobile
- [ ] Enrollment statistics display correctly in compact format
- [ ] All 5 actions work on mobile
- [ ] Overflow menu works correctly
- [ ] Closed programs visually distinct
- [ ] Long program names wrap correctly
- [ ] Category breadcrumbs don't break layout

**Related Tickets:**
- LIFE-001, LIFE-002 (Enrollment request modals)

---

### LIFE-004: Admin Services - Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, admin, tables, phase-2
**Estimated Effort:** 4-5 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Admin Services page using BrowseTable mobile-card slot pattern.

**Current State:**
- 1 table with 7 columns
- Category column with min-width: 250px (full path + core items)
- Total minimum width: ~1,200px
- Enrollment request status counts
- 4 action buttons + Coverage button

**Solution:**
- Create ServiceMobileCard component
- Add mobile-card slot to BrowseTable
- Category displayed as collapsible/truncated
- Core items as secondary info

**Acceptance Criteria:**
- [ ] ServiceMobileCard component created at `components/admin/ServiceMobileCard.vue`
- [ ] mobile-card slot added to Services table
- [ ] Desktop view remains unchanged
- [ ] All service data displayed in mobile cards:
  - [ ] Service name, provider name
  - [ ] Category (with full path)
  - [ ] Core items display
  - [ ] Enrolled clients count
  - [ ] Status badge
  - [ ] Enrollment request counts
- [ ] All 5 actions accessible (Coverage, View Details, Edit, Close, Delete)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `pages/admin/services/index.vue` (lines 142-289)
- **New component:** `components/admin/ServiceMobileCard.vue`
- **Columns:** 7
- **Actions:** Coverage, View Details, Edit, Close, Delete
- **Complexity:** High (category complexity)
- **Pattern:** Similar to LIFE-003, Section 4.2 in implementation plan

**Special Considerations:**
- Category can be very long (full path + core items)
- Consider truncation or expandable section
- Core items should be visible but not dominate

**Testing Checklist:**
- [ ] Long category names don't break layout
- [ ] Core items display correctly
- [ ] Enrollment counts formatted properly
- [ ] Coverage button works on mobile

**Related Tickets:**
- LIFE-003 (Similar pattern for programs)

---

### LIFE-005: Community Events - Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, community, tables, field-staff, phase-2
**Estimated Effort:** 2-3 hours
**Sprint Points:** 3

**Description:**
Implement mobile-optimized card view for Community Events page using BrowseTable mobile-card slot pattern. This is critical for field staff who manage events on mobile devices.

**Current State:**
- 1 table with 7 columns
- Total minimum width: ~950px
- Date/time formatting with icons
- Staff list can be long
- Peace Mobile tag indicator

**Solution:**
- Create EventMobileCard component
- Add mobile-card slot to BrowseTable
- Date as primary header
- Location and staff as secondary info

**Acceptance Criteria:**
- [ ] EventMobileCard component created at `components/community/EventMobileCard.vue`
- [ ] mobile-card slot added to Events table
- [ ] Desktop view remains unchanged
- [ ] All event data displayed in mobile cards:
  - [ ] Event name
  - [ ] Event type
  - [ ] Date & time (formatted with icon)
  - [ ] Location
  - [ ] Staff list (condensed or count)
  - [ ] Peace Mobile tag (if applicable)
- [ ] All actions accessible (View, Edit, Delete)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `pages/community/events/index.vue` (lines 92-192)
- **New component:** `components/community/EventMobileCard.vue`
- **Columns:** 7
- **Actions:** View, Edit, Delete
- **Complexity:** Medium
- **Pattern:** Section 4.1 in implementation plan

**Card Layout:**
```
┌─────────────────────────────────┐
│ Event Name               [Type] │
├─────────────────────────────────┤
│ 📅 Jan 15, 2024 @ 2:00 PM      │
│ 📍 Community Center             │
├─────────────────────────────────┤
│ Staff: John, Jane, Bob          │
│ [Peace Mobile Badge]            │
├─────────────────────────────────┤
│ [View] [Edit] [Delete]          │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Date/time formatting displays correctly with icons
- [ ] Long staff lists don't break layout (truncate or show count)
- [ ] Peace Mobile tag displays correctly
- [ ] Location names wrap properly

**Related Tickets:**
- LIFE-006 (Incidents - similar pattern)

---

### LIFE-006: Community Incidents - Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, community, tables, field-staff, phase-2
**Estimated Effort:** 2-3 hours
**Sprint Points:** 3

**Description:**
Implement mobile-optimized card view for Community Incidents page using BrowseTable mobile-card slot pattern. This is critical for field staff who document incidents on mobile devices.

**Current State:**
- 1 table with 7 columns
- Total minimum width: ~910px
- Date/location heavy
- Client and staff counts
- Status indicators

**Solution:**
- Create IncidentMobileCard component
- Add mobile-card slot to BrowseTable
- Incident name as primary header
- Date/location/counts as grid

**Acceptance Criteria:**
- [ ] IncidentMobileCard component created at `components/community/IncidentMobileCard.vue`
- [ ] mobile-card slot added to Incidents table
- [ ] Desktop view remains unchanged
- [ ] All incident data displayed in mobile cards:
  - [ ] Incident name
  - [ ] Date (formatted)
  - [ ] Location
  - [ ] Clients count
  - [ ] Staff count
  - [ ] Status badge
  - [ ] Peace Mobile tag (if applicable)
- [ ] All actions accessible (View, Edit, Delete)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `pages/community/incidents/index.vue` (lines 92-205)
- **New component:** `components/community/IncidentMobileCard.vue`
- **Columns:** 7
- **Actions:** View, Edit, Delete
- **Complexity:** Medium
- **Pattern:** Similar to LIFE-005

**Card Layout:**
```
┌─────────────────────────────────┐
│ Incident Name         [Status]  │
├─────────────────────────────────┤
│ Date: Jan 15, 2024              │
│ Location: Main St & 5th Ave    │
├─────────────────────────────────┤
│ Clients: 3    Staff: 2          │
│ [Peace Mobile Badge]            │
├─────────────────────────────────┤
│ [View] [Edit] [Delete]          │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Date formatting displays correctly
- [ ] Location names wrap properly
- [ ] Counts display correctly (clients/staff)
- [ ] Status badge is visible

**Related Tickets:**
- LIFE-005 (Events - similar pattern)

---

## Phase 3: Client Detail Tabs - Activity & Services

**Phase Duration:** Week 5
**Phase Priority:** High - Core Case Management
**Phase Effort:** 12-16 hours

### LIFE-007: Activity Tab - Check-Ins Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, activity, phase-3
**Estimated Effort:** 3-4 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Check-Ins table in the Activity tab. This is the most frequently viewed client tab.

**Current State:**
- Component: `components/client/ActivityLogs.vue` (lines 109-190)
- 1 table with 7 columns
- Date/time fields, time spent calculation
- Service type association
- Staff attribution

**Solution:**
- Create CheckInMobileCard component
- Add mobile-card slot to BrowseTable
- Date as primary title, duration as subtitle
- Communication type as tag

**Acceptance Criteria:**
- [ ] CheckInMobileCard component created at `components/client/CheckInMobileCard.vue`
- [ ] mobile-card slot added to ActivityLogs BrowseTable
- [ ] Desktop view remains unchanged
- [ ] All check-in data displayed in mobile cards:
  - [ ] Occurred At date (formatted)
  - [ ] Time Spent (minutes, formatted as "X min" or "X hr Y min")
  - [ ] Communication Type (as tag/badge)
  - [ ] Service name (linked)
  - [ ] Staff display name
  - [ ] Created At with attribution (DateByWhom)
- [ ] All actions accessible (View, Edit, Delete)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `components/client/ActivityLogs.vue` (lines 109-190)
- **New component:** `components/client/CheckInMobileCard.vue`
- **Columns:** 7
- **Actions:** View, Edit, Delete
- **Complexity:** Medium
- **Pattern:** Section 4.5 in implementation plan

**Card Layout:**
```
┌─────────────────────────────────┐
│ Jan 15, 2024        [Comm Type] │
│ 45 minutes                      │
├─────────────────────────────────┤
│ Service: Job Training           │
│ Staff: John Doe                 │
├─────────────────────────────────┤
│ Created: Jan 15, 2024 by John  │
├─────────────────────────────────┤
│ [View] [Edit] [Delete]          │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Date/time formatting correct
- [ ] Time spent calculated and displayed correctly
- [ ] Service links work on mobile
- [ ] Communication type tag displays correctly
- [ ] Staff attribution shows correctly

**Related Tickets:**
- LIFE-008 (Activity - Events)
- LIFE-009 (Activity - Incidents)

---

### LIFE-008: Activity Tab - Events & Incidents (Simple Tables)

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, activity, inline-template, phase-3
**Estimated Effort:** 2-3 hours
**Sprint Points:** 3

**Description:**
Implement mobile-optimized inline card views for Events and Incidents tables in the Activity tab. These are simple 3-column tables that can use inline templates.

**Current State:**
- **Client Events:** `components/client/ClientEvents.vue` (lines 36-66)
  - 3 columns: Event Name, Event Date, Location
- **Client Incidents:** `components/client/ClientIncidents.vue` (lines 36-66)
  - 3 columns: Incident Name, Incident Date, Location

**Solution:**
- Use inline templates (no separate components needed)
- Simple card layouts with clickable cards
- Icons for visual interest

**Acceptance Criteria:**
- [ ] mobile-card slot added to ClientEvents BrowseTable (inline template)
- [ ] mobile-card slot added to ClientIncidents BrowseTable (inline template)
- [ ] Desktop views remain unchanged
- [ ] Events mobile cards display:
  - [ ] Event name (clickable)
  - [ ] Event date (with calendar icon)
  - [ ] Location (with location icon)
- [ ] Incidents mobile cards display:
  - [ ] Incident name (clickable)
  - [ ] Incident date (with calendar icon)
  - [ ] Location (with location icon)
- [ ] Cards navigate to detail view on tap
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **Files to modify:**
  - `components/client/ClientEvents.vue` (lines 36-66)
  - `components/client/ClientIncidents.vue` (lines 36-66)
- **New components:** None (inline templates)
- **Columns:** 3 each
- **Actions:** Navigation on card tap
- **Complexity:** Low
- **Pattern:** Section 4.6 in implementation plan

**Inline Template Example:**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3 cursor-pointer" @click="navigateToEvent(data)">
    <template #content>
      <div class="space-y-2">
        <div class="text-lg font-semibold text-primary">
          {{ data.event_name }}
        </div>
        <div class="flex justify-between text-sm text-gray-600">
          <div>
            <i class="pi pi-calendar mr-1" />
            {{ formatDate(data.event_date) }}
          </div>
          <div v-if="data.physical_location">
            <i class="pi pi-map-marker mr-1" />
            {{ data.physical_location }}
          </div>
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Testing Checklist:**
- [ ] Both tables work on mobile
- [ ] Card tap navigation works
- [ ] Icons display correctly
- [ ] Long location names wrap properly

**Related Tickets:**
- LIFE-007 (Check-ins - same Activity tab)

---

### LIFE-009: Client Services Tab - Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, services, phase-3
**Estimated Effort:** 5-6 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Services tab (Active Services and Past Services tables). Includes complex category display and expandable rows.

**Current State:**
- Component: `components/client/Services.vue`
- **Active Services** (lines 428-505): 7 columns with expander, related check-ins
- **Past Services** (lines 508-583): 7 columns
- Category column: min-width 250px (full path + core items)
- Multiple action buttons (4+ actions)

**Solution:**
- Create ClientServiceMobileCard component
- Add mobile-card slots to both tables
- Category as collapsible section
- Show related check-ins count (no expandable rows on mobile)

**Acceptance Criteria:**
- [ ] ClientServiceMobileCard component created at `components/client/ClientServiceMobileCard.vue`
- [ ] mobile-card slot added to Active Services table
- [ ] mobile-card slot added to Past Services table
- [ ] Desktop view remains unchanged
- [ ] All service data displayed in mobile cards:
  - [ ] Service name
  - [ ] Category (full path + core items)
  - [ ] Status badge
  - [ ] Provider
  - [ ] Enrolled Date
  - [ ] Completed Date (Past Services only)
  - [ ] Related check-ins count (Active Services)
- [ ] All actions accessible:
  - [ ] Active: Check-in, Service Details, View, Edit
  - [ ] Past: Service Details, View
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `components/client/Services.vue` (lines 428-583)
- **New component:** `components/client/ClientServiceMobileCard.vue`
- **Tables:** 2 (Active + Past)
- **Columns:** 7 each
- **Actions:** 4+ (varies by active/past)
- **Complexity:** High
- **Pattern:** Section 4.2 in implementation plan

**Special Considerations:**
- Expandable rows on desktop should NOT be replicated on mobile
- Instead, show check-ins count with optional link to view check-ins
- Category with core items needs special handling (collapsible or truncated)

**Card Layout:**
```
┌─────────────────────────────────┐
│ Service Name          [Status]  │
│ Provider Name                   │
├─────────────────────────────────┤
│ Category: Full > Path > Here    │
│ Core: Item1, Item2              │
├─────────────────────────────────┤
│ Enrolled: Jan 1, 2024           │
│ Related Check-ins: 12           │
├─────────────────────────────────┤
│ [Service] [Check-in] [View]     │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Both Active and Past Services work on mobile
- [ ] Long category paths don't break layout
- [ ] Core items display correctly
- [ ] Related check-ins count shows (Active only)
- [ ] All actions work correctly
- [ ] Completed date shows (Past only)

**Related Tickets:**
- LIFE-010 (Programs - similar pattern)

---

## Phase 4: Client Detail Tabs - Programs & Needs

**Phase Duration:** Week 6
**Phase Priority:** High - Case Management Workflows
**Phase Effort:** 11-13 hours

### LIFE-010: Client Programs Tab - Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, programs, phase-4
**Estimated Effort:** 5-6 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Programs tab (Active Programs and Past Programs tables). Similar to Services but includes stipend indicator and program closed indicator.

**Current State:**
- Component: `components/client/Programs.vue`
- **Active Programs** (lines 454-541): 8 columns with expander
- **Past Programs** (lines 544-617): 7 columns
- Stipend indicator (icon)
- Program closed indicator (red styling)

**Solution:**
- Create ClientProgramMobileCard component
- Add mobile-card slots to both tables
- Visual indicator for closed programs
- Stipend icon prominently displayed

**Acceptance Criteria:**
- [ ] ClientProgramMobileCard component created at `components/client/ClientProgramMobileCard.vue`
- [ ] mobile-card slot added to Active Programs table
- [ ] mobile-card slot added to Past Programs table
- [ ] Desktop view remains unchanged
- [ ] All program data displayed in mobile cards:
  - [ ] Program name
  - [ ] Category
  - [ ] Status badge
  - [ ] Provider
  - [ ] Stipend indicator (icon)
  - [ ] Enrolled Date
  - [ ] Completed Date (Past Programs only)
  - [ ] Program closed indicator (red border/background if program is closed)
- [ ] All actions accessible:
  - [ ] Active: Check-in, Program Details, View, Edit
  - [ ] Past: Program Details, View
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `components/client/Programs.vue` (lines 454-617)
- **New component:** `components/client/ClientProgramMobileCard.vue`
- **Tables:** 2 (Active + Past)
- **Columns:** 8 (Active), 7 (Past)
- **Actions:** 4+ (varies by active/past)
- **Complexity:** High
- **Pattern:** Similar to LIFE-009, Section 4.1 in implementation plan

**Special Considerations:**
- Program closed indicator: red background or border when `program.active === false`
- Stipend indicator should be prominent (green checkmark or dollar icon)

**Card Layout:**
```
┌─────────────────────────────────┐
│ Program Name          [Status]  │
│ Provider Name         $ Stipend │
├─────────────────────────────────┤
│ Category: Education             │
│ Enrolled: Jan 1, 2024           │
├─────────────────────────────────┤
│ ⚠️ Program Closed               │  (if closed)
├─────────────────────────────────┤
│ [Program] [Check-in] [View]     │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Both Active and Past Programs work on mobile
- [ ] Closed programs have visual indicator
- [ ] Stipend icon displays correctly
- [ ] All actions work correctly
- [ ] Completed date shows (Past only)

**Related Tickets:**
- LIFE-009 (Services - similar pattern)

---

### LIFE-011: Client Needs Tab - Mobile Optimization (Urgent Highlighting)

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, needs, urgent, phase-4
**Estimated Effort:** 4-5 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Needs tab (Active Needs and Closed Needs tables). **Critical:** Urgent needs must have prominent red highlighting on mobile.

**Current State:**
- Component: `components/client/Needs.vue`
- **Active Needs** (lines 191-256): 6 columns with expander, urgent highlighting
- **Closed Needs** (lines 259-317): 6 columns
- Urgent needs: Red background + exclamation icon
- Multiple core needs display

**Solution:**
- Create NeedMobileCard component
- Add mobile-card slots to both tables
- Urgent needs: Red border, background, icon
- Core needs as tags

**Acceptance Criteria:**
- [ ] NeedMobileCard component created at `components/client/NeedMobileCard.vue`
- [ ] mobile-card slot added to Active Needs table
- [ ] mobile-card slot added to Closed Needs table
- [ ] Desktop view remains unchanged
- [ ] All need data displayed in mobile cards:
  - [ ] Need Type (main category + sub category)
  - [ ] Core Needs (as tags)
  - [ ] Added date with attribution (DateByWhom)
  - [ ] Updated date with attribution
  - [ ] Closed date with attribution (Closed Needs only)
  - [ ] **URGENT indicator (if urgent):**
    - [ ] Red border (border-red-400)
    - [ ] Red background (bg-red-50)
    - [ ] Red accent border (border-l-4 border-l-red-600)
    - [ ] Exclamation icon
    - [ ] Title in red (text-red-800)
- [ ] All actions accessible:
  - [ ] Active: Check-in, View, Edit, Close
  - [ ] Closed: View
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `components/client/Needs.vue` (lines 191-317)
- **New component:** `components/client/NeedMobileCard.vue`
- **Tables:** 2 (Active + Closed)
- **Columns:** 6 each
- **Actions:** 4 (Active), 1 (Closed)
- **Complexity:** High (urgent highlighting critical)
- **Pattern:** Section 4.3 in implementation plan

**Urgent Highlighting - CRITICAL:**
```vue
<Card
  class="mb-3"
  :class="{
    'border-red-400 bg-red-50': data.urgent,
    'border-l-4 border-l-red-600': data.urgent
  }"
>
  <div v-if="data.urgent" class="flex items-center gap-2 text-red-600 font-semibold">
    <i class="pi pi-exclamation-triangle" />
    <span>URGENT NEED</span>
  </div>
  <!-- rest of card -->
</Card>
```

**Card Layout (Urgent):**
```
┌─────────────────────────────────┐
│ ⚠️ URGENT NEED                  │  (red, bold)
│ Housing - Emergency Shelter     │  (red text)
├─────────────────────────────────┤
│ Core Needs:                     │
│ [Food] [Shelter] [Safety]       │
├─────────────────────────────────┤
│ Added: Jan 1 by John            │
│ Updated: Jan 15 by Jane         │
├─────────────────────────────────┤
│ [View] [Edit] [Close]           │
└─────────────────────────────────┘
  (red border, red background)
```

**Testing Checklist:**
- [ ] Both Active and Closed Needs work on mobile
- [ ] Urgent needs have prominent red styling
- [ ] Non-urgent needs have normal styling
- [ ] Core needs tags display correctly
- [ ] Multiple core needs wrap properly
- [ ] All actions work correctly
- [ ] DateByWhom components display correctly

**Related Tickets:**
- LIFE-007, LIFE-009, LIFE-010 (Similar client detail patterns)

---

## Phase 5: Justice Tab + Modals

**Phase Duration:** Week 7
**Phase Priority:** High - Legal Data + Modal Optimization
**Phase Effort:** 13-18 hours

### LIFE-012: Justice Tab - Court Cases Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, justice, legal, phase-5
**Estimated Effort:** 3-4 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card view for Court Cases table in the Justice tab. Contains critical legal information with 10 columns.

**Current State:**
- Component: `components/client/CourtCases.vue` (lines 129-201)
- 10 columns (most complex table)
- Legal data: case name, court type, location, lawyer, dates
- "Referred by LIFE Camp" indicator (checkbox)
- Court dates count
- Expandable rows

**Solution:**
- Create CourtCaseMobileCard component
- Add mobile-card slot to BrowseTable
- 2x2 grid for key data
- LIFE Camp referral as icon with text

**Acceptance Criteria:**
- [ ] CourtCaseMobileCard component created at `components/client/CourtCaseMobileCard.vue`
- [ ] mobile-card slot added to Court Cases table
- [ ] Desktop view remains unchanged
- [ ] All court case data displayed in mobile cards:
  - [ ] Case name
  - [ ] Court type
  - [ ] Location
  - [ ] Status badge
  - [ ] Start date
  - [ ] Lawyer name
  - [ ] LIFE Camp referral indicator (icon + text if true)
  - [ ] Number of court dates
- [ ] All actions accessible (View, Edit, Delete)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `components/client/CourtCases.vue` (lines 129-201)
- **New component:** `components/client/CourtCaseMobileCard.vue`
- **Columns:** 10 (most complex)
- **Actions:** View, Edit, Delete
- **Complexity:** High
- **Pattern:** Section 4.4 in implementation plan

**Card Layout:**
```
┌─────────────────────────────────┐
│ Case Name             [Status]  │
│ Criminal Court                  │
├─────────────────────────────────┤
│ Location: Downtown Court        │
│ Start: Jan 1, 2024              │
│ Lawyer: John Smith, Esq.        │
│ Court Dates: 5                  │
├─────────────────────────────────┤
│ ✓ Lawyer referred by LIFE Camp  │  (if true)
├─────────────────────────────────┤
│ [View] [Edit] [Delete]          │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] All 10 columns of data visible
- [ ] Court type displays as subtitle
- [ ] LIFE Camp referral indicator works correctly
- [ ] Court dates count displays
- [ ] Status badge color-coded correctly
- [ ] Long lawyer names don't break layout

**Related Tickets:**
- LIFE-013 (Police Contacts)
- LIFE-015 (Court Case modal with nested table)

---

### LIFE-013: Justice Tab - Police Contacts & Incidents Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, client-detail, justice, safety, phase-5
**Estimated Effort:** 3-4 hours
**Sprint Points:** 5

**Description:**
Implement mobile-optimized card views for Police Contacts table and Client Incidents table (Justice tab). Critical safety and legal data.

**Current State:**
- **Police Contacts:** `components/client/PoliceContacts.vue` (lines 114-175)
  - 8 columns: Date/Time, Activity Type, Location, Arrested, Right to Counsel, Precinct, Officers, Actions
  - Checkbox icons for boolean fields
- **Client Incidents:** `components/client/Incidents.vue` (lines 110-154)
  - 4 columns: Date, Location, Details (truncated), Actions
  - Simple table

**Solution:**
- Create PoliceContactMobileCard component
- Use inline template for Client Incidents (simple)
- Add mobile-card slots to both tables
- Boolean fields as icons with labels

**Acceptance Criteria:**
- [ ] PoliceContactMobileCard component created at `components/client/PoliceContactMobileCard.vue`
- [ ] mobile-card slot added to Police Contacts table
- [ ] mobile-card slot added to Client Incidents table (inline template)
- [ ] Desktop views remain unchanged
- [ ] Police Contacts mobile cards display:
  - [ ] Date & Time (formatted)
  - [ ] Activity Type
  - [ ] Location
  - [ ] Arrested indicator (icon + label if true)
  - [ ] Right to Counsel indicator
  - [ ] Precinct
  - [ ] Officers list
  - [ ] All actions (View, Edit, Delete)
- [ ] Client Incidents mobile cards display:
  - [ ] Date
  - [ ] Location
  - [ ] Details (full text or expandable)
  - [ ] All actions (View, Edit, Delete)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **Files to modify:**
  - `components/client/PoliceContacts.vue` (lines 114-175)
  - `components/client/Incidents.vue` (lines 110-154)
- **New component:** `components/client/PoliceContactMobileCard.vue`
- **Inline template:** Client Incidents (simple)
- **Columns:** 8 (Police Contacts), 4 (Incidents)
- **Actions:** View, Edit, Delete (both)
- **Complexity:** Medium (Police Contacts), Low (Incidents)
- **Pattern:** Section 4.4 and 4.6 in implementation plan

**Police Contact Card Layout:**
```
┌─────────────────────────────────┐
│ Jan 15, 2024 @ 10:30 PM         │
│ [Activity Type Badge]           │
├─────────────────────────────────┤
│ Location: Main St & 5th Ave    │
│ Precinct: 25th Precinct         │
│ Officers: Smith, Johnson        │
├─────────────────────────────────┤
│ ⚠️ Arrested                     │  (if true)
│ ✓ Right to Counsel             │  (if true)
├─────────────────────────────────┤
│ [View] [Edit] [Delete]          │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Both tables work on mobile
- [ ] Date/time formatting correct (Police Contacts)
- [ ] Boolean indicators clear (arrested, right to counsel)
- [ ] Officer lists don't break layout
- [ ] Details text readable (Incidents)
- [ ] All actions work correctly

**Related Tickets:**
- LIFE-012 (Court Cases - same Justice tab)

---

### LIFE-014: Detail View Modals - Responsive Width Fixes (Batch)

**Type:** Story
**Priority:** High
**Labels:** mobile, modals, quick-fix, phase-5
**Estimated Effort:** 1.5-2 hours
**Sprint Points:** 2

**Description:**
Update all detail view modals to use responsive widths instead of fixed viewport units. This is a quick fix batch that improves mobile UX for 5 modals with minimal code changes.

**Current State:**
- **Program Detail:** `components/admin/Program.vue` - width: 60vw (= 225px mobile)
- **Service Detail:** `components/admin/Service.vue` - width: 60vw (= 225px mobile)
- **Need Detail:** `components/client/Need.vue` - width: 40vw (= 150px mobile) **SMALLEST**
- **ClientProgram Detail:** `components/client/ClientProgram.vue` - width: 60vw (estimated)
- **ClientService Detail:** `components/client/ClientService.vue` - width: 60vw (estimated)

All modals are extremely cramped on mobile devices.

**Solution:**
Update `dialog.open()` calls to use responsive width:
```vue
// Change from:
style: { width: '60vw' }

// To:
style: {
  width: 'min(95vw, 800px)',  // or appropriate max width
  maxHeight: '90vh'
}
```

**Acceptance Criteria:**
- [ ] Program Detail modal width updated to `min(95vw, 800px)`
- [ ] Service Detail modal width updated to `min(95vw, 800px)`
- [ ] Need Detail modal width updated to `min(95vw, 600px)` (smaller content)
- [ ] ClientProgram Detail modal width updated to `min(95vw, 800px)`
- [ ] ClientService Detail modal width updated to `min(95vw, 800px)`
- [ ] All modals have `maxHeight: '90vh'` added
- [ ] Desktop experience unchanged (respects max-width)
- [ ] Content displays well on mobile (no excessive whitespace)
- [ ] All cards/sections stack properly
- [ ] Long text wraps correctly
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **Files to update:** Wherever `dialog.open()` is called for these modals:
  - Program Detail: Check `pages/admin/programs/index.vue`
  - Service Detail: Check `pages/admin/services/index.vue`
  - Need Detail: Check `components/client/Needs.vue`
  - ClientProgram Detail: Check `components/client/Programs.vue`
  - ClientService Detail: Check `components/client/Services.vue`
- **No new files needed**
- **Change type:** Style property update only
- **Complexity:** Very Low (15 minutes per modal)
- **Pattern:** Section 5.3 in implementation plan

**Width Guidelines:**
| Modal | Current | New | Rationale |
|-------|---------|-----|-----------|
| Program Detail | 60vw (225px) | min(95vw, 800px) | Multiple cards with data |
| Service Detail | 60vw (225px) | min(95vw, 800px) | More cards than Program |
| Need Detail | 40vw (150px) | min(95vw, 600px) | Smaller content |
| ClientProgram | 60vw (225px) | min(95vw, 800px) | Similar to Program |
| ClientService | 60vw (225px) | min(95vw, 800px) | Similar to Service |

**Implementation Template:**
```vue
// Find all instances like this:
dialog.open(Program, {
  props: {
    header: 'Program Details',
    style: { width: '60vw' },  // OLD
    modal: true,
  },
  data: { program: program },
});

// Update to:
dialog.open(Program, {
  props: {
    header: 'Program Details',
    style: {                      // NEW
      width: 'min(95vw, 800px)',  // NEW
      maxHeight: '90vh',          // NEW
    },                            // NEW
    modal: true,
  },
  data: { program: program },
});
```

**Testing Checklist:**
- [ ] All 5 modals tested on mobile devices
- [ ] Content readable without zooming
- [ ] No horizontal scrolling
- [ ] Cards stack properly on mobile
- [ ] Desktop still looks good (respects max-width)
- [ ] DataText components responsive

**Related Tickets:**
- None - standalone quick fix

---

### LIFE-015: Court Case Modal - Nested Court Dates Table Mobile Optimization

**Type:** Story
**Priority:** High
**Labels:** mobile, modals, nested-table, legal, phase-5
**Estimated Effort:** 6-8 hours
**Sprint Points:** 5

**Description:**
Optimize the Court Case detail modal which contains a nested BrowseTable for court dates. Create mobile card view for the nested table and increase modal width for better mobile display.

**Current State:**
- Component: `components/client/CourtCase.vue`
- Modal width: 90vw (= 337px on mobile)
- 4 information cards + nested court dates table
- Nested table (lines 206-238): 3 columns (Date, Location, Purpose, Actions)
- Add Court Date button opens another dialog
- Total: ~600px min-width table in 337px modal

**Solution:**
- Create CourtDateCard component for nested table
- Add mobile-card slot to nested BrowseTable
- Increase modal width to `min(95vw, 1280px)`
- Ensure nested "Add Court Date" dialog works on mobile

**Acceptance Criteria:**
- [ ] CourtDateCard component created at `components/client/CourtDateCard.vue`
- [ ] mobile-card slot added to nested BrowseTable in CourtCase.vue (line 206)
- [ ] Court Case modal width updated to `min(95vw, 1280px)`
- [ ] Desktop view remains unchanged
- [ ] Court Date mobile cards display:
  - [ ] Court date (formatted, prominent)
  - [ ] Location
  - [ ] Purpose
  - [ ] Edit and Delete buttons (touch-friendly)
- [ ] All 4 information card sections display correctly on mobile
- [ ] "Add Court Date" button works on mobile
- [ ] Nested "Add Court Date" dialog displays correctly on mobile
- [ ] Court dates list is scrollable if many dates
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `components/client/CourtCase.vue` (lines 206-238)
- **New component:** `components/client/CourtDateCard.vue`
- **Modal width update:** Wherever CourtCase dialog.open() is called
- **Nested table columns:** 3
- **Complexity:** High (nested table + modal within modal)
- **Pattern:** Section 5.4 in implementation plan

**Court Date Card Layout:**
```
┌─────────────────────────────────┐
│ January 15, 2024      [Edit] ✕ │
│ 📍 Downtown Courthouse          │
├─────────────────────────────────┤
│ Purpose: Preliminary Hearing    │
└─────────────────────────────────┘
```

**Implementation Notes:**
```vue
<!-- In CourtCase.vue, around line 206 -->
<BrowseTable
  v-model="table"
  v-model:paginator-filters="tableFilters"
  title="Court Dates"
  :search="false"
>
  <!-- NEW: Mobile Card Slot -->
  <template #mobile-card="{ data }">
    <CourtDateCard
      :court-date="data"
      @edit="onEditCourtDate"
      @delete="deleteCourtDate"
    />
  </template>

  <!-- EXISTING: Desktop Columns -->
  <template #columns>
    <!-- existing columns -->
  </template>
</BrowseTable>
```

**Testing Checklist:**
- [ ] Modal opens correctly on mobile
- [ ] All 4 information card sections visible
- [ ] Court dates table works on mobile (card view)
- [ ] Desktop still shows table view for court dates
- [ ] Add Court Date button works
- [ ] Nested Add Court Date dialog works on mobile
- [ ] Edit/Delete actions work on mobile
- [ ] Long locations/purposes wrap correctly

**Related Tickets:**
- LIFE-012 (Court Cases table in Justice tab)

---

## Phase 6: Detail View Modals Quick Fixes

**Phase Duration:** Week 7 (concurrent with Phase 5)
**Phase Priority:** High - Quick Wins
**Phase Effort:** 1.5-2 hours

### LIFE-014: Detail View Modals - Responsive Width Fixes (Batch)

**Already documented in Phase 5 above**

---

## Phase 7: Remaining Admin Pages

**Phase Duration:** Week 8
**Phase Priority:** Medium - Admin Functions
**Phase Effort:** 5-8 hours

### LIFE-016: Admin Users - Mobile Optimization

**Type:** Story
**Priority:** Medium
**Labels:** mobile, admin, tables, phase-7
**Estimated Effort:** 2-3 hours
**Sprint Points:** 3

**Description:**
Implement mobile-optimized card view for Admin Users page using BrowseTable mobile-card slot pattern. Used by managers to view and manage users.

**Current State:**
- Component: `pages/admin/users/index.vue` (lines 87-172)
- 7 columns: Last Name, First Name, Email, Roles, Teams, Status, Actions
- Email addresses can be very long
- Multiple roles/teams displayed as tags/badges

**Solution:**
- Create UserMobileCard component
- Add mobile-card slot to BrowseTable
- Name as header, email as subtitle
- Roles and teams as wrapped tags

**Acceptance Criteria:**
- [ ] UserMobileCard component created at `components/admin/UserMobileCard.vue`
- [ ] mobile-card slot added to Users table
- [ ] Desktop view remains unchanged
- [ ] All user data displayed in mobile cards:
  - [ ] Full name (First + Last)
  - [ ] Email address (truncated if very long, expandable)
  - [ ] Roles (as tags, wrapped)
  - [ ] Teams (as badges, wrapped)
  - [ ] Status badge
- [ ] All actions accessible (View, Edit, Reset Password)
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to modify:** `pages/admin/users/index.vue` (lines 87-172)
- **New component:** `components/admin/UserMobileCard.vue`
- **Columns:** 7
- **Actions:** View, Edit, Reset Password
- **Complexity:** Medium
- **Pattern:** Section 4.1 in implementation plan

**Card Layout:**
```
┌─────────────────────────────────┐
│ John Doe              [Status]  │
│ john.doe@example.com            │
├─────────────────────────────────┤
│ Roles:                          │
│ [Admin] [Case Manager]          │
├─────────────────────────────────┤
│ Teams:                          │
│ [Team A] [Team B]               │
├─────────────────────────────────┤
│ [View] [Edit] [...]             │
└─────────────────────────────────┘
```

**Testing Checklist:**
- [ ] Long email addresses don't break layout
- [ ] Multiple roles wrap correctly
- [ ] Multiple teams wrap correctly
- [ ] Tags/badges are touch-friendly
- [ ] All actions work on mobile

**Related Tickets:**
- LIFE-017 (Simple admin pages)

---

### LIFE-017: Admin Teams & Roles - Mobile Optimization (Simple Tables)

**Type:** Story
**Priority:** Low
**Labels:** mobile, admin, tables, inline-template, phase-7
**Estimated Effort:** 2-3 hours
**Sprint Points:** 2

**Description:**
Implement mobile-optimized inline card views for Admin Teams and Admin Roles pages. These are simple tables with 2-4 columns that can use inline templates.

**Current State:**
- **Admin Teams:** `pages/admin/teams/index.vue` (lines 53-96)
  - 4 columns: Team Name, Abbreviation, Members (comma-separated list), Actions
  - Member list can be very wide with links
- **Admin Roles:** `pages/admin/roles/index.vue` (lines 20-44)
  - 2 columns: Role, Edit button
  - Very simple table

**Solution:**
- Use inline templates (no separate components needed)
- Simple card layouts
- Teams: Show member count instead of full list
- Roles: Minimal card with edit button

**Acceptance Criteria:**
- [ ] mobile-card slot added to Teams table (inline template)
- [ ] mobile-card slot added to Roles table (inline template)
- [ ] Desktop views remain unchanged
- [ ] Teams mobile cards display:
  - [ ] Team name
  - [ ] Abbreviation
  - [ ] Member count (e.g., "5 members") instead of full list
  - [ ] View and Edit actions
- [ ] Roles mobile cards display:
  - [ ] Role name
  - [ ] Edit button
- [ ] Touch targets ≥ 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **Files to modify:**
  - `pages/admin/teams/index.vue` (lines 53-96)
  - `pages/admin/roles/index.vue` (lines 20-44)
- **New components:** None (inline templates)
- **Columns:** 4 (Teams), 2 (Roles)
- **Actions:** View, Edit (Teams), Edit (Roles)
- **Complexity:** Low
- **Pattern:** Section 4.6 in implementation plan

**Inline Template Example (Teams):**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3">
    <template #content>
      <div class="flex justify-between items-start">
        <div class="flex-1">
          <div class="text-lg font-semibold">{{ data.name }}</div>
          <div class="text-sm text-gray-600">{{ data.abbreviation }}</div>
          <div class="text-xs text-gray-500 mt-2">
            {{ data.members?.length || 0 }} members
          </div>
        </div>
        <div class="flex gap-2">
          <Button icon="pi pi-eye" size="small" outlined @click="viewTeam(data)" />
          <Button icon="pi pi-pencil" size="small" @click="editTeam(data)" />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Inline Template Example (Roles):**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3">
    <template #content>
      <div class="flex justify-between items-center">
        <div class="text-lg font-semibold">{{ data.name }}</div>
        <NuxtLink :to="`/admin/roles/${data.id}`">
          <Button icon="pi pi-pencil" size="small" />
        </NuxtLink>
      </div>
    </template>
  </Card>
</template>
```

**Testing Checklist:**
- [ ] Both tables work on mobile
- [ ] Team member count displays correctly
- [ ] Actions work correctly
- [ ] Roles edit navigation works

**Related Tickets:**
- LIFE-016 (Admin Users)

---

## Phase 8: Optional Enhancements

**Phase Duration:** Optional
**Phase Priority:** Low - Nice to Have
**Phase Effort:** 4-6 hours

### LIFE-018: TreeOfLifeVisualization Modal - Mobile Optimization

**Type:** Story
**Priority:** Low
**Labels:** mobile, modals, visualization, optional, phase-8
**Estimated Effort:** 2-3 hours
**Sprint Points:** 2

**Description:**
Update TreeOfLifeVisualization modal to use responsive width and ensure grids stack properly on mobile. Used for service coverage analysis.

**Current State:**
- Component: `components/admin/TreeOfLifeVisualization.vue`
- Width: 80vw (= 300px on mobile)
- Coverage Summary Card with 3 stats (grid-cols-3)
- Categories with/without services (grid-cols-2)

**Solution:**
- Update modal width to `min(95vw, 1000px)`
- Verify grids use responsive breakpoints (grid-cols-1 sm:grid-cols-2 md:grid-cols-3)
- Ensure proper stacking on mobile

**Acceptance Criteria:**
- [ ] Modal width updated to `min(95vw, 1000px)`
- [ ] maxHeight added: `90vh`
- [ ] Coverage summary grid stacks: grid-cols-1 sm:grid-cols-3
- [ ] Category grids stack: grid-cols-1 sm:grid-cols-2
- [ ] All content readable on mobile
- [ ] No horizontal scrolling
- [ ] Green/red color coding remains clear
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to update:** Wherever TreeOfLifeVisualization dialog.open() is called
- **Component to verify:** `components/admin/TreeOfLifeVisualization.vue`
- **Changes:** Style update + verify responsive grid classes
- **Complexity:** Low
- **Pattern:** Section 5.6 in implementation plan

**Testing Checklist:**
- [ ] Modal opens at appropriate width on mobile
- [ ] Grids stack vertically on small screens
- [ ] Statistics readable
- [ ] Category lists don't overflow

**Related Tickets:**
- LIFE-019 (Program Coverage - similar)

---

### LIFE-019: ProgramCoverage Modal - Mobile Optimization

**Type:** Story
**Priority:** Low
**Labels:** mobile, modals, visualization, optional, phase-8
**Estimated Effort:** 2-3 hours
**Sprint Points:** 2

**Description:**
Update ProgramCoverage modal to use responsive width and ensure proper mobile display. Used for program coverage analysis.

**Current State:**
- Component: `components/admin/ProgramCoverage.vue`
- Width: 60vw (= 225px on mobile)
- Program Category Coverage List
- Coverage Summary Card (grid-cols-1 sm:grid-cols-3)

**Solution:**
- Update modal width to `min(95vw, 1000px)`
- Verify grids use responsive breakpoints
- Ensure category list items don't overflow

**Acceptance Criteria:**
- [ ] Modal width updated to `min(95vw, 1000px)`
- [ ] maxHeight added: `90vh`
- [ ] Coverage summary grid stacks properly
- [ ] Category list items stack on mobile
- [ ] Long category names wrap correctly
- [ ] Descriptions readable
- [ ] No horizontal scrolling
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

**Technical Details:**
- **File to update:** Wherever ProgramCoverage dialog.open() is called
- **Component to verify:** `components/admin/ProgramCoverage.vue`
- **Changes:** Style update + verify responsive classes
- **Complexity:** Low
- **Pattern:** Section 5.6 in implementation plan

**Testing Checklist:**
- [ ] Modal opens at appropriate width on mobile
- [ ] Coverage summary readable
- [ ] Category names don't overflow
- [ ] Counts display correctly

**Related Tickets:**
- LIFE-018 (TreeOfLife - similar)

---

## Dependencies & Technical Notes

### Component Dependencies

**Shared Components:**
- `EnrollmentRequestMobileCard` (LIFE-001 creates, LIFE-002 reuses)
- All mobile cards depend on `ClientCard` pattern as reference
- All use `BrowseTable` mobile-card slot feature

**Utility Components Used:**
- `TagStatus` - Status indicators
- `RiskLevelDisplay` - Risk level display
- `UserDisplay` - User information
- `DateByWhom` - Date with attribution
- `Tag` - PrimeVue tag component
- `Card` - PrimeVue card component
- `Button` - PrimeVue button component

### Technical Dependencies

**Required:**
- Nuxt 3 with Vue 3
- PrimeVue component library
- Tailwind CSS
- BrowseTable component (already has mobile support)

**Browser Support:**
- iOS Safari (primary mobile browser)
- Android Chrome (primary Android browser)
- Chrome DevTools for development

### Development Dependencies

**Recommended:**
- Real iOS device for testing
- Real Android device for testing
- Chrome DevTools Device Toolbar
- Network access for mobile device testing

### Critical Patterns to Follow

**All tickets MUST follow:**
1. **ClientCard Pattern** (`components/client/ClientCard.vue`) - Reference implementation
2. **Mobile Breakpoint:** 768px (< 768px = mobile)
3. **Touch Targets:** Minimum 44x44px (WCAG AAA)
4. **No Desktop Changes:** Desktop table view must remain unchanged
5. **TypeScript Types:** All props and emits must be typed
6. **Testing Required:** Test on iOS Safari and Android Chrome minimum

### File Naming Conventions

**Mobile Card Components:**
- Pattern: `[Entity]MobileCard.vue`
- Examples: `ProgramMobileCard.vue`, `CheckInMobileCard.vue`
- Location: Same directory as parent component or in appropriate domain folder

**Inline Templates:**
- No new files
- mobile-card slot added directly in parent component

### Testing Requirements

**Every ticket must include:**
- [ ] Chrome DevTools device emulation testing
- [ ] iOS Safari testing (real device preferred)
- [ ] Android Chrome testing (real device preferred)
- [ ] Touch target verification (44x44px minimum)
- [ ] No console errors
- [ ] Desktop view verification (unchanged)

**Device Testing Matrix:**
- iPhone SE (375px) - Smallest common iPhone
- iPhone 14 Pro (390px) - Current standard
- iPad Mini (768px) - Tablet breakpoint
- Android Small (360px) - Small Android
- Chrome DevTools: Test all above

### Code Review Checklist

**Before closing any ticket:**
- [ ] Follows ClientCard pattern
- [ ] TypeScript types complete
- [ ] Desktop view unchanged
- [ ] Touch targets verified
- [ ] Tested on real mobile devices
- [ ] No console errors
- [ ] Code is DRY (no duplication)
- [ ] Proper error handling
- [ ] Accessibility considerations
- [ ] Performance acceptable (scroll smoothness)

---

## Success Metrics

### Technical Success Criteria

**After all tickets completed:**
- [ ] 18/18 tables have mobile optimization
- [ ] 10/10 modals have mobile optimization
- [ ] Zero horizontal scrolling on mobile devices
- [ ] All touch targets ≥ 44x44px
- [ ] Mobile view activates at <768px
- [ ] Desktop views unchanged
- [ ] No console errors on mobile
- [ ] Performance: First Contentful Paint < 1.5s

### Business Success Criteria

**After Phase 1 (CRITICAL):**
- [ ] Field staff can manage enrollments on mobile
- [ ] Support tickets for enrollment issues = 0

**After all phases:**
- [ ] Mobile usage increases by 50%+
- [ ] Support tickets for mobile issues reduced by 80%
- [ ] Field staff satisfaction score improves
- [ ] Time to complete mobile workflows reduced by 60%

### User Acceptance Criteria

**Field Staff Can:**
- [ ] Approve/deny enrollment requests on mobile
- [ ] View and manage client services on mobile
- [ ] View and manage client programs on mobile
- [ ] Document check-ins on mobile
- [ ] View court cases and legal data on mobile
- [ ] Access all admin functions on mobile (managers)

---

## Timeline Summary

| Phase | Week | Tickets | Effort | Status |
|-------|------|---------|--------|--------|
| **Phase 1** | 1-2 | LIFE-001, LIFE-002 | 13-18h | Not Started |
| **Phase 2** | 3-4 | LIFE-003, LIFE-004, LIFE-005, LIFE-006 | 15-21h | Not Started |
| **Phase 3** | 5 | LIFE-007, LIFE-008, LIFE-009 | 12-16h | Not Started |
| **Phase 4** | 6 | LIFE-010, LIFE-011 | 11-13h | Not Started |
| **Phase 5** | 7 | LIFE-012, LIFE-013, LIFE-014, LIFE-015 | 13-18h | Not Started |
| **Phase 6** | 7 | (LIFE-014 in Phase 5) | 1.5-2h | Not Started |
| **Phase 7** | 8 | LIFE-016, LIFE-017 | 5-8h | Not Started |
| **Phase 8** | Optional | LIFE-018, LIFE-019 | 4-6h | Optional |
| **Total** | **7-8 weeks** | **19-20 tickets** | **71-96h** | |

---

## Priority Summary

### CRITICAL Priority (2 tickets)
- LIFE-001: Program Enrollment Requests
- LIFE-002: Service Enrollment Requests

### HIGH Priority (15 tickets)
- LIFE-003: Admin Programs
- LIFE-004: Admin Services
- LIFE-005: Community Events
- LIFE-006: Community Incidents
- LIFE-007: Activity - Check-Ins
- LIFE-008: Activity - Events & Incidents
- LIFE-009: Client Services
- LIFE-010: Client Programs
- LIFE-011: Client Needs (Urgent)
- LIFE-012: Court Cases
- LIFE-013: Police Contacts & Incidents
- LIFE-014: Detail View Modals (Batch)
- LIFE-015: Court Case Modal

### MEDIUM Priority (2 tickets)
- LIFE-016: Admin Users
- LIFE-017: Admin Teams & Roles

### LOW Priority (2 tickets - Optional)
- LIFE-018: TreeOfLife Visualization
- LIFE-019: Program Coverage

---

## Resources

### Documentation
- **Technical Audit:** `/Planning/COMPLETE-MOBILE-OPTIMIZATION-AUDIT.md`
- **Implementation Guide:** `/Planning/mobile-optimization-implementation-plan.md`
- **This Backlog:** `/Planning/JIRA-BACKLOG-MOBILE-OPTIMIZATION.md`

### Reference Code
- **Pattern Reference:** `/components/client/ClientCard.vue`
- **BrowseTable:** `/components/generic/BrowseTable.vue`

### External Resources
- Tailwind CSS: https://tailwindcss.com/docs
- PrimeVue: https://primevue.org/
- WCAG Guidelines: https://www.w3.org/WAI/WCAG21/quickref/
- Touch Targets: https://web.dev/accessible-tap-targets/

---

## Notes for Project Manager

### Quick Start
1. Create Epic "Mobile Optimization Initiative" in Jira
2. Import tickets LIFE-001 through LIFE-019 (or LIFE-017 if skipping optional)
3. Assign Phase 1 (LIFE-001, LIFE-002) to sprint 1-2 (CRITICAL)
4. Schedule remaining phases based on team capacity

### Estimation Notes
- Estimates are in hours (developer time)
- Sprint points are suggestions (using Fibonacci scale)
- Complex tables: 5-7 hours
- Medium tables: 2-5 hours
- Simple tables: 1-3 hours
- Modal fixes: 1-8 hours (depending on complexity)

### Sprint Planning Suggestions
- **Sprint 1-2 (Weeks 1-2):** LIFE-001, LIFE-002 (Critical)
- **Sprint 3-4 (Weeks 3-4):** LIFE-003, LIFE-004, LIFE-005, LIFE-006
- **Sprint 5 (Week 5):** LIFE-007, LIFE-008, LIFE-009
- **Sprint 6 (Week 6):** LIFE-010, LIFE-011
- **Sprint 7 (Week 7):** LIFE-012, LIFE-013, LIFE-014, LIFE-015
- **Sprint 8 (Week 8):** LIFE-016, LIFE-017
- **Optional Sprint:** LIFE-018, LIFE-019

### Parallel Work Opportunities
- Phase 2-7 tickets can be worked on in parallel if 2 developers available
- Tickets within same phase are independent (except enrollment cards)
- LIFE-001 must complete before LIFE-002 (shared component)

### Risk Mitigation
- **Risk:** Different UX mobile vs desktop
  - **Mitigation:** Consistent patterns, user testing
- **Risk:** Timeline slippage
  - **Mitigation:** Start with critical path, defer optional work
- **Risk:** Performance issues
  - **Mitigation:** Test with large datasets, pagination limits

---

**Document Version:** 1.0
**Created:** 2025-12-01
**Last Updated:** 2025-12-01
**Next Review:** After Phase 1 completion
