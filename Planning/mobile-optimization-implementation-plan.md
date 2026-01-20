# Mobile Optimization Implementation Plan
**Based on:** Clients Page Pattern (ClientCard Component)
**Target:** 18 Tables + 10+ Modals Across LifeCamp Application
**Updated:** 2025-11-30

---

## Table of Contents
1. [Reference Implementation Analysis](#1-reference-implementation-analysis)
2. [Implementation Strategy](#2-implementation-strategy)
3. [Step-by-Step Implementation Guide](#3-step-by-step-implementation-guide)
4. [Component-Specific Patterns - Tables](#4-component-specific-patterns---tables)
5. [Modal-Specific Patterns](#5-modal-specific-patterns)
6. [Code Templates](#6-code-templates)
7. [Testing & Quality Assurance](#7-testing--quality-assurance)
8. [Common Pitfalls](#8-common-pitfalls)
9. [Implementation Roadmap](#9-implementation-roadmap)

---

## 1. Reference Implementation Analysis

### 1.1 Clients Page Implementation

**Files:**
- Page: `pages/clients/index.vue` (lines 37-39)
- Card Component: `components/client/ClientCard.vue`

**How it works:**
```vue
<!-- pages/clients/index.vue -->
<BrowseTable v-model="table" title="Clients">
  <template #mobile-card="{ data }">
    <ClientCard :client="data" />
  </template>
  <template #columns>
    <!-- Desktop columns -->
  </template>
</BrowseTable>
```

### 1.2 ClientCard Component Anatomy

**Structure Analysis:**

```vue
<Card class="client-card mb-4 cursor-pointer hover:shadow-lg transition-shadow">
  <template #content>
    <div class="space-y-3">

      <!-- 1. HEADER: Title + Status Badge -->
      <div class="flex justify-between items-start">
        <div class="text-lg font-semibold text-primary">
          {{ client.client_code }}
        </div>
        <TagStatus :status="client.active ? 'active' : 'inactive'" :text="true" />
      </div>

      <!-- 2. KEY INFORMATION SECTIONS -->
      <div v-if="client.risk_level">
        <div class="text-xs text-gray-600 mb-1">Risk Level</div>
        <RiskLevelDisplay :risk-level="client.risk_level" />
      </div>

      <!-- 3. REPEATING DATA (Team Members) -->
      <div v-if="client.active_case_workers && client.active_case_workers.length > 0">
        <div class="text-xs text-gray-600 mb-1">Team Members</div>
        <div class="space-y-1">
          <div v-for="worker in client.active_case_workers" :key="worker.id">
            <UserDisplay :user="worker" size="small" />
          </div>
        </div>
      </div>

      <!-- 4. METADATA SECTION (Border separator) -->
      <div class="text-xs text-gray-500 space-y-1 pt-3 border-t border-gray-200">
        <div class="flex justify-between">
          <span class="font-medium">Client Since:</span>
          <span>{{ formatDate(client.created_at) }}</span>
        </div>
      </div>

      <!-- 5. ACTION BUTTON -->
      <Button
        label="View Details"
        icon="pi pi-arrow-right"
        icon-pos="right"
        class="w-full mt-2"
        severity="secondary"
        outlined
        size="small"
        @click.stop="viewClient"
      />
    </div>
  </template>
</Card>
```

### 1.3 Key Design Patterns

**Layout Patterns:**
1. **Card Container:** `mb-4` spacing between cards
2. **Content Wrapper:** `space-y-3` for vertical rhythm
3. **Header Layout:** `flex justify-between items-start`
4. **Section Labels:** `text-xs text-gray-600 mb-1`
5. **Section Spacing:** Consistent `space-y-3` throughout
6. **Metadata Separator:** `pt-3 border-t border-gray-200`
7. **Full-Width Actions:** `w-full mt-2`

**Typography Patterns:**
1. **Primary Title:** `text-lg font-semibold text-primary`
2. **Section Labels:** `text-xs text-gray-600`
3. **Metadata Text:** `text-xs text-gray-500`
4. **Empty States:** `text-gray-400 italic text-sm`

**Interaction Patterns:**
1. **Clickable Card:** `cursor-pointer hover:shadow-lg transition-shadow`
2. **Touch Feedback:** `:active { transform: scale(0.98) }`
3. **Prevent Event Bubbling:** `@click.stop` on nested buttons
4. **Full Card Click:** `@click="viewClient"` on Card

**Color & Status Patterns:**
1. **Status Badges:** `TagStatus` component top-right
2. **Risk Indicators:** Custom display components
3. **Conditional Styling:** Based on urgency/priority

---

## 2. Implementation Strategy

### 2.1 Two Approaches

**Approach A: Inline Template (Simple Tables)**
- **When:** 3-4 columns, simple data, 1-2 actions
- **Examples:** Roles, Client Events, Client Incidents
- **Pros:** Quick implementation, no extra files
- **Cons:** Code in template, harder to reuse

**Approach B: Separate Component (Complex Tables)**
- **When:** 5+ columns, complex data, multiple actions
- **Examples:** Programs, Services, Court Cases
- **Pros:** Reusable, testable, maintainable
- **Cons:** More files, slightly longer setup

### 2.2 Decision Matrix

| Component | Columns | Complexity | Actions | Approach | Card Component |
|-----------|---------|------------|---------|----------|----------------|
| Admin Roles | 2 | Low | 1 | Inline | N/A |
| Client Events | 3 | Low | 0 | Inline | N/A |
| Client Incidents | 3 | Low | 0 | Inline | N/A |
| Admin Teams | 4 | Medium | 2 | Inline | N/A |
| Admin Users | 7 | Medium | 3 | Component | `UserMobileCard.vue` |
| Community Events | 7 | Medium | 3 | Component | `EventMobileCard.vue` |
| Community Incidents | 7 | Medium | 3 | Component | `IncidentMobileCard.vue` |
| Activity Logs | 7 | Medium | 3 | Component | `CheckInMobileCard.vue` |
| Admin Programs | 10 | High | 5 | Component | `ProgramMobileCard.vue` |
| Admin Services | 7 | High | 4 | Component | `ServiceMobileCard.vue` |
| Client Services | 7 | High | 4 | Component | `ClientServiceMobileCard.vue` |
| Client Programs | 8 | High | 4 | Component | `ClientProgramMobileCard.vue` |
| Client Needs | 6 | High | 4 | Component | `NeedMobileCard.vue` |
| Court Cases | 10 | High | 3 | Component | `CourtCaseMobileCard.vue` |
| Police Contacts | 8 | Medium | 3 | Component | `PoliceContactMobileCard.vue` |

---

## 3. Step-by-Step Implementation Guide

### Phase 1: Planning (Before Coding)

#### Step 1.1: Analyze the Table
**Questions to answer:**
- How many columns does it have?
- What's the most important information to show?
- What's the primary user action?
- Are there urgency indicators (red highlights, icons)?
- What metadata is nice-to-have vs essential?

#### Step 1.2: Design the Card Layout
**Sketch the card structure:**
```
┌─────────────────────────────────┐
│ Title                    Status │  <- Header
├─────────────────────────────────┤
│ Category: Value                 │  <- Key Info
│ Date: 2024-01-01               │
│ Provider: ABC Organization      │
├─────────────────────────────────┤
│ Created: 2024-01-01 by John    │  <- Metadata
│ Updated: 2024-02-01 by Jane    │
├─────────────────────────────────┤
│         [View] [Edit]          │  <- Actions
└─────────────────────────────────┘
```

#### Step 1.3: Identify Reusable Components
**Check if these exist:**
- `TagStatus` - Status badges
- `RiskLevelDisplay` - Risk indicators
- `UserDisplay` - User info
- `DateByWhom` - Date with user attribution
- Custom display components?

### Phase 2: Implementation

#### Step 2.1: Create Mobile Card Component (if needed)

**File Location Pattern:**
```
components/
  admin/
    ProgramMobileCard.vue
    ServiceMobileCard.vue
  client/
    ClientServiceMobileCard.vue
    ClientProgramMobileCard.vue
    NeedMobileCard.vue
  community/
    EventMobileCard.vue
    IncidentMobileCard.vue
```

**Component Template:**
```vue
<script setup lang="ts">
// 1. Define props interface
interface Props {
  data: Program; // Replace with your data type
}

const props = defineProps<Props>();

// 2. Define emits for actions
const emit = defineEmits<{
  view: [data: Program];
  edit: [data: Program];
  delete: [data: Program];
}>();

// 3. Handler functions
const handleView = () => {
  emit('view', props.data);
};

const handleEdit = () => {
  emit('edit', props.data);
};
</script>

<template>
  <Card class="mb-3 hover:shadow-lg transition-shadow">
    <template #content>
      <div class="space-y-3">

        <!-- HEADER: Title + Status -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="text-lg font-semibold text-primary">
              {{ data.name }}
            </div>
            <div v-if="data.partner" class="text-sm text-gray-600 mt-1">
              {{ data.partner }}
            </div>
          </div>
          <TagStatus :status="data.active ? 'active' : 'inactive'" :text="true" />
        </div>

        <!-- KEY INFORMATION -->
        <div class="grid grid-cols-2 gap-2 text-sm">
          <div>
            <span class="text-gray-600">Category:</span>
            <span class="ml-1 font-medium">{{ data.main_category?.name }}</span>
          </div>
          <div>
            <span class="text-gray-600">Provider:</span>
            <span class="ml-1 font-medium">{{ data.provider }}</span>
          </div>
        </div>

        <!-- METADATA -->
        <div class="text-xs text-gray-500 space-y-1 pt-2 border-t border-gray-200">
          <div class="flex justify-between">
            <span class="font-medium">Created:</span>
            <DateByWhom :date="data.created_at" :by="data.created_by?.display_name" />
          </div>
        </div>

        <!-- ACTIONS -->
        <div class="flex gap-2 pt-2">
          <Button
            label="View"
            icon="pi pi-eye"
            size="small"
            outlined
            class="flex-1"
            @click="handleView"
          />
          <Button
            label="Edit"
            icon="pi pi-pencil"
            size="small"
            class="flex-1"
            @click="handleEdit"
          />
        </div>
      </div>
    </template>
  </Card>
</template>
```

#### Step 2.2: Add Mobile Slot to BrowseTable

**Option A: With Custom Component**
```vue
<script setup lang="ts">
import ProgramMobileCard from '~/components/admin/ProgramMobileCard.vue';

// Existing handlers
const openViewDialog = (program: Program) => { /* ... */ };
const openEditDialog = (program: Program) => { /* ... */ };
</script>

<template>
  <BrowseTable v-model="table" title="Programs">

    <!-- NEW: Mobile Card Slot -->
    <template #mobile-card="{ data }">
      <ProgramMobileCard
        :data="data"
        @view="openViewDialog"
        @edit="openEditDialog"
        @delete="deleteProgram"
      />
    </template>

    <!-- EXISTING: Desktop Columns -->
    <template #columns>
      <!-- Keep existing columns unchanged -->
    </template>
  </BrowseTable>
</template>
```

**Option B: Inline Template (Simple)**
```vue
<BrowseTable v-model="table" title="Roles">

  <!-- NEW: Mobile Card Slot -->
  <template #mobile-card="{ data }">
    <Card class="mb-3">
      <template #content>
        <div class="flex justify-between items-center">
          <div class="text-lg font-semibold">{{ data.name }}</div>
          <Button
            icon="pi pi-pencil"
            size="small"
            @click="openEditDialog(data)"
          />
        </div>
      </template>
    </Card>
  </template>

  <!-- EXISTING: Desktop Columns -->
  <template #columns>
    <!-- Keep existing columns unchanged -->
  </template>
</BrowseTable>
```

#### Step 2.3: Test on Mobile Devices

**Chrome DevTools:**
1. Open DevTools (F12)
2. Toggle device toolbar (Ctrl+Shift+M)
3. Select device: iPhone SE (375px), iPhone 14 Pro (390px)
4. Test portrait and landscape
5. Test touch interactions

**Real Device Testing:**
1. Access dev server on mobile: `https://lifecamp.ddev.site:3000`
2. Test on iOS Safari
3. Test on Android Chrome
4. Verify touch target sizes (44x44px minimum)

### Phase 3: Refinement

#### Step 3.1: Polish the Design
- [ ] Verify touch target sizes
- [ ] Check color contrast for accessibility
- [ ] Ensure consistent spacing
- [ ] Test with long text/data
- [ ] Add loading states if needed

#### Step 3.2: Code Review Checklist
- [ ] Component follows ClientCard pattern
- [ ] Proper TypeScript types defined
- [ ] Emits documented with types
- [ ] No hardcoded values
- [ ] Reusable display components used
- [ ] Consistent naming conventions

#### Step 3.3: Documentation
- [ ] Add component to storybook/docs (if applicable)
- [ ] Update BrowseTable.md with new example
- [ ] Document any special patterns used

---

## 4. Component-Specific Patterns - Tables

### 4.1 Admin Programs (Complex - High Priority)

**Challenges:**
- 10 columns with diverse data types
- Multiple enrollment status counts
- Category with full path + core items
- 5 action buttons

**Solution Pattern:**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3" :class="{ 'border-red-300 bg-red-50': !data.active }">
    <template #content>
      <div class="space-y-3">

        <!-- Header -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="text-lg font-semibold">{{ data.name }}</div>
            <div class="text-sm text-gray-600">{{ data.partner }}</div>
          </div>
          <TagStatus :status="data.active ? 'active' : 'inactive'" :text="true" />
        </div>

        <!-- Key Metrics Grid -->
        <div class="grid grid-cols-2 gap-2 text-sm">
          <div>
            <div class="text-xs text-gray-600">Category</div>
            <div class="font-medium">{{ data.main_category?.name }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-600">Slots</div>
            <div class="font-medium text-green-700">
              {{ data.occupied_slot_programs_count }}/{{ data.slots }}
            </div>
          </div>
          <div>
            <div class="text-xs text-gray-600">Start Date</div>
            <div class="font-medium">{{ formatDate(data.program_start) }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-600">End Date</div>
            <div class="font-medium">{{ formatDate(data.program_end) }}</div>
          </div>
        </div>

        <!-- Enrollment Summary (Collapsible) -->
        <div class="text-xs bg-gray-50 p-2 rounded">
          <div class="font-semibold mb-1">Enrollments:</div>
          <div class="grid grid-cols-3 gap-1">
            <span>Pending: {{ getPendingCount(data) }}</span>
            <span>Enrolled: {{ getEnrolledCount(data) }}</span>
            <span>Completed: {{ getCompletedCount(data) }}</span>
          </div>
        </div>

        <!-- Actions -->
        <div class="flex gap-2">
          <Button label="View" size="small" outlined class="flex-1" />
          <Button label="Edit" size="small" class="flex-1" />
          <Button icon="pi pi-ellipsis-v" size="small" outlined />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Key Patterns:**
- Grid layout for metrics (`grid-cols-2`)
- Collapsed enrollment summary
- Overflow menu for extra actions
- Conditional card styling for closed programs

---

### 4.2 Client Services/Programs (Complex with Categories)

**Challenges:**
- Category with min-width: 250px
- Full category path + core items
- Expandable rows with check-ins

**Solution Pattern:**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3">
    <template #content>
      <div class="space-y-3">

        <!-- Header with Status -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="text-lg font-semibold">{{ data.service?.name }}</div>
            <div class="text-xs text-gray-600 mt-1">
              {{ data.service?.provider }}
            </div>
          </div>
          <TagStatus :status="data.status" />
        </div>

        <!-- Category (Collapsible) -->
        <div>
          <div class="text-xs text-gray-600">Category</div>
          <div class="text-sm font-medium">
            {{ data.service?.full_category_path }}
          </div>
          <div v-if="data.service?.core_items_display" class="text-xs text-gray-500">
            Core: {{ data.service?.core_items_display }}
          </div>
        </div>

        <!-- Dates -->
        <div class="text-xs text-gray-500 space-y-1 pt-2 border-t">
          <div class="flex justify-between">
            <span>Enrolled:</span>
            <span>{{ formatDate(data.enrolled_date || data.created_at) }}</span>
          </div>
        </div>

        <!-- Actions -->
        <div class="flex gap-2">
          <Button label="Service Details" size="small" outlined class="flex-1" />
          <Button icon="pi pi-eye" size="small" outlined />
          <Button icon="pi pi-pencil" size="small" />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Key Patterns:**
- Truncated category path (full text on tap)
- Core items as secondary info
- "Service Details" as primary action
- Icon-only buttons for space

---

### 4.3 Client Needs (With Urgency Indicators)

**Challenges:**
- Urgent needs need red highlighting
- Multiple core needs to display
- Row-level styling

**Solution Pattern:**
```vue
<template #mobile-card="{ data }">
  <Card
    class="mb-3"
    :class="{
      'border-red-400 bg-red-50': data.urgent,
      'border-l-4 border-l-red-600': data.urgent
    }"
  >
    <template #content>
      <div class="space-y-3">

        <!-- Header with Urgency -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="flex items-center gap-2">
              <i v-if="data.urgent" class="pi pi-exclamation-triangle text-red-600" />
              <div class="text-lg font-semibold" :class="{ 'text-red-800': data.urgent }">
                {{ data.main_category?.name }} - {{ data.sub_category?.name }}
              </div>
            </div>
          </div>
        </div>

        <!-- Core Needs (Tags) -->
        <div v-if="data.core_categories?.length">
          <div class="text-xs text-gray-600 mb-1">Core Needs</div>
          <div class="flex flex-wrap gap-1">
            <Tag
              v-for="core in data.core_categories"
              :key="core.id"
              :value="core.name"
              severity="info"
              class="text-xs"
            />
          </div>
        </div>

        <!-- Timestamps -->
        <div class="text-xs text-gray-500 space-y-1 pt-2 border-t">
          <div class="flex justify-between">
            <span>Added:</span>
            <DateByWhom :date="data.created_at" :by="data.created_by?.display_name" />
          </div>
          <div class="flex justify-between">
            <span>Updated:</span>
            <DateByWhom :date="data.updated_at" :by="data.updated_by?.display_name" />
          </div>
        </div>

        <!-- Actions -->
        <div class="flex gap-2">
          <Button label="View" size="small" outlined class="flex-1" />
          <Button label="Edit" size="small" class="flex-1" />
          <Button label="Close" severity="danger" outlined size="small" class="flex-1" />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Key Patterns:**
- Red border for urgent needs
- Exclamation icon for attention
- Tag component for core needs
- DateByWhom for attribution
- Three equal-width action buttons

---

### 4.4 Court Cases (Many Columns, Legal Data)

**Challenges:**
- 10 columns including dates, lawyers, locations
- Checkbox for "Referred by LIFE Camp"
- Count of court dates

**Solution Pattern:**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3">
    <template #content>
      <div class="space-y-3">

        <!-- Case Name + Status -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="text-lg font-semibold">{{ data.name }}</div>
            <div class="text-sm text-gray-600 mt-1">
              {{ COURT_TYPES.find(t => t.value === data.court_type)?.label }}
            </div>
          </div>
          <Tag
            :value="COURT_CASE_STATUSES.find(s => s.value === data.status)?.label"
            :severity="getStatusSeverity(data.status)"
          />
        </div>

        <!-- Grid of Key Info -->
        <div class="grid grid-cols-2 gap-2 text-sm">
          <div>
            <div class="text-xs text-gray-600">Location</div>
            <div class="font-medium">{{ data.location || '-' }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-600">Start Date</div>
            <div class="font-medium">{{ formatDate(data.start_date) }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-600">Lawyer</div>
            <div class="font-medium">{{ data.lawyer_assigned || '-' }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-600">Court Dates</div>
            <div class="font-medium">{{ data.court_dates?.length || 0 }}</div>
          </div>
        </div>

        <!-- LIFE Camp Referral -->
        <div v-if="data.lawyer_referred_by_lifecamp" class="flex items-center gap-2 text-sm">
          <i class="pi pi-check-circle text-green-600" />
          <span class="text-gray-700">Lawyer referred by LIFE Camp</span>
        </div>

        <!-- Actions -->
        <div class="flex gap-2 pt-2 border-t">
          <Button label="View" size="small" outlined class="flex-1" />
          <Button label="Edit" size="small" class="flex-1" />
          <Button icon="pi pi-trash" severity="danger" size="small" outlined />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Key Patterns:**
- Court type as subtitle
- 2x2 grid for key data
- Icon for boolean (referred by LIFE Camp)
- Status tag with color coding

---

### 4.5 Activity Logs / Check-ins (Date/Time Heavy)

**Challenges:**
- Multiple date/time fields
- Time spent calculation
- Service type association

**Solution Pattern:**
```vue
<template #mobile-card="{ data }">
  <Card class="mb-3">
    <template #content>
      <div class="space-y-3">

        <!-- Date/Time Header -->
        <div class="flex justify-between items-start">
          <div>
            <div class="text-lg font-semibold">
              {{ formatDate(data.occurred_at) }}
            </div>
            <div class="text-sm text-gray-600">
              {{ formatTimeSpent(data.time_spent) }}
            </div>
          </div>
          <Tag
            :value="COMM_TYPES.find(t => t.value === data.comm_type)?.label"
            severity="info"
          />
        </div>

        <!-- Details Grid -->
        <div class="text-sm space-y-2">
          <div>
            <span class="text-gray-600">Service:</span>
            <span class="ml-2 font-medium">{{ data.service_type?.name || '-' }}</span>
          </div>
          <div>
            <span class="text-gray-600">Staff:</span>
            <span class="ml-2 font-medium">{{ data.created_by?.display_name || '-' }}</span>
          </div>
        </div>

        <!-- Metadata -->
        <div class="text-xs text-gray-500 pt-2 border-t">
          <div class="flex justify-between">
            <span>Created:</span>
            <DateByWhom :date="data.created_at" :by="data.created_by?.display_name" />
          </div>
        </div>

        <!-- Actions -->
        <div class="flex gap-2">
          <Button label="View" size="small" outlined class="flex-1" />
          <Button label="Edit" size="small" class="flex-1" />
          <Button icon="pi pi-trash" severity="danger" size="small" outlined />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Key Patterns:**
- Date as primary title
- Duration as subtitle
- Communication type as tag
- Staff attribution

---

### 4.6 Simple Tables (3-4 Columns)

**Examples:** Roles, Client Events, Client Incidents (Activity tab)

**Solution: Inline Template**
```vue
<!-- Simple 2-column: Roles -->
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

<!-- Simple 3-column: Client Events -->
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

**Key Patterns:**
- Minimal structure for simple data
- Inline actions (no separate button row)
- Icons for visual interest
- Clickable card for navigation

---

## 5. Modal-Specific Patterns

Modals present unique mobile challenges. Unlike tables that can be replaced with cards, modals need different solutions based on their content and purpose.

### 5.1 The Modal Problem on Mobile

**Core Issue:**
- Modals use viewport units: `40vw`, `60vw`, `80vw`, `90vw`
- On iPhone SE (375px): `60vw` = 225px (extremely narrow)
- Tables inside modals create horizontal scrolling
- Modal pattern itself is problematic on mobile (covers entire screen anyway)

**Example of the problem:**
```vue
// Current implementation - BAD on mobile
dialog.open(ProgramRequestsModal, {
  props: {
    header: 'Enrollment Requests',
    style: { width: '80vw' },  // = 300px on mobile!
    modal: true,
  },
  data: { program: program },
});
```

---

### 5.2 Solution Pattern 1: Full-Screen Mobile Pages (CRITICAL MODALS)

**Use for:** Modals with tables or complex interactions (enrollment requests)

**Why:** Best UX for complex workflows, full screen space, native navigation

**Implementation Pattern:**

#### Step 1: Create Full-Screen Page

**File:** `pages/admin/programs/[id]/enrollment-requests.vue`

```vue
<script setup lang="ts">
import treeoflifeService from '~/services/treeoflife.service';
import EnrollmentRequestMobileCard from '~/components/admin/EnrollmentRequestMobileCard.vue';

const route = useRoute();
const router = useRouter();
const programId = Number(route.params.id);

const program = ref<Program>();
const requestsTable = ref<Paginator>(buildPaginator(null));
const requestsTableFilters = ref<PaginatorFilters>(buildPaginatorFilters(null));
const toast = useToast();
const dialog = useDialog();

// Copy all logic from modal component
const requestCounts = computed(() => {
  // Calculate status counts
});

const onFetchRequestsData = async (filters: PaginatorFilters) => {
  // Fetch enrollment requests
};

const updateStatus = (request, newStatus) => {
  // Handle status updates
};

const goBack = () => {
  router.push('/admin/programs');
};

onMounted(async () => {
  try {
    program.value = await treeoflifeService.getProgram(programId);
    await onFetchRequestsData(requestsTableFilters.value);
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Error',
      detail: 'Failed to load program',
      life: 3000,
    });
    goBack();
  }
});
</script>

<template>
  <div class="space-y-4 p-4">
    <!-- Mobile Header with Back Button -->
    <div class="flex items-center gap-3 pb-4 border-b">
      <Button
        icon="pi pi-arrow-left"
        text
        rounded
        aria-label="Go back"
        @click="goBack"
      />
      <div class="flex-1">
        <h1 class="text-xl font-semibold">Enrollment Requests</h1>
        <p v-if="program?.name" class="text-sm text-gray-600">{{ program.name }}</p>
      </div>
    </div>

    <!-- Summary Card (Mobile-Optimized Grid) -->
    <Card>
      <template #title>Request Summary</template>
      <template #content>
        <div class="grid grid-cols-2 gap-3">
          <div class="bg-yellow-50 p-3 rounded-lg text-center">
            <div class="text-xl font-bold text-yellow-600">{{ requestCounts.pending }}</div>
            <div class="text-xs text-yellow-700">Pending</div>
          </div>
          <div class="bg-blue-50 p-3 rounded-lg text-center">
            <div class="text-xl font-bold text-blue-600">{{ requestCounts.approved }}</div>
            <div class="text-xs text-blue-700">Approved</div>
          </div>
          <div class="bg-green-50 p-3 rounded-lg text-center">
            <div class="text-xl font-bold text-green-600">{{ requestCounts.enrolled }}</div>
            <div class="text-xs text-green-700">Enrolled</div>
          </div>
          <div class="bg-purple-50 p-3 rounded-lg text-center">
            <div class="text-xl font-bold text-purple-600">{{ requestCounts.completed }}</div>
            <div class="text-xs text-purple-700">Completed</div>
          </div>
        </div>
      </template>
    </Card>

    <!-- Mobile Cards (lg:hidden) -->
    <div class="lg:hidden">
      <div v-if="requestsTable.loading" class="text-center py-8">
        <i class="pi pi-spin pi-spinner text-2xl" />
      </div>
      <div v-else-if="requestsTable.data?.length">
        <EnrollmentRequestMobileCard
          v-for="request in requestsTable.data"
          :key="request.id"
          :data="request"
          type="program"
          @update-status="updateStatus"
        />
      </div>
      <div v-else class="text-center text-gray-500 py-8">
        No enrollment requests found
      </div>
    </div>

    <!-- Desktop Table (hidden lg:block) -->
    <Card class="hidden lg:block">
      <template #content>
        <BrowseTable
          v-model="requestsTable"
          v-model:paginator-filters="requestsTableFilters"
          title="All Requests"
          :search="false"
          @fetch-data="onFetchRequestsData"
        >
          <template #columns>
            <!-- Keep existing desktop columns -->
          </template>
        </BrowseTable>
      </template>
    </Card>
  </div>
</template>
```

#### Step 2: Add Mobile Detection

**Update parent page:**
```vue
<script setup>
const router = useRouter();
const isMobile = computed(() => window.innerWidth < 768);

const openRequestsModal = (program: Program) => {
  if (isMobile.value) {
    // Mobile: Navigate to full page
    router.push(`/admin/programs/${program.id}/enrollment-requests`);
  } else {
    // Desktop: Open modal
    dialog.open(ProgramRequestsModal, {
      props: {
        header: 'Enrollment Requests',
        style: { width: '80vw' },
        modal: true,
      },
      data: { program: program },
    });
  }
};
</script>
```

#### Step 3: Create Mobile Card for Enrollment Requests

**File:** `components/admin/EnrollmentRequestMobileCard.vue`

```vue
<script setup lang="ts">
interface Props {
  data: ClientProgram | ClientService;
  type: 'program' | 'service';
}

const props = defineProps<Props>();

const emit = defineEmits<{
  updateStatus: [data: ClientProgram | ClientService, newStatus: string];
}>();

const handleStatusUpdate = (newStatus: string) => {
  emit('updateStatus', props.data, newStatus);
};
</script>

<template>
  <Card class="mb-3">
    <template #content>
      <div class="space-y-3">
        <!-- Client Info Header -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="text-lg font-semibold text-primary">
              {{ data.client?.client_code || 'Unknown Client' }}
            </div>
            <div v-if="data.created_by" class="text-sm text-gray-600 mt-1">
              Case Worker: {{ data.created_by.display_name }}
            </div>
          </div>
          <TagStatus :status="data.status" :text="true" />
        </div>

        <!-- Key Information -->
        <div class="text-sm space-y-2">
          <div>
            <span class="text-gray-600">Enrolled:</span>
            <span class="ml-2 font-medium">{{ formatDate(data.created_at) }}</span>
          </div>

          <!-- Service-specific: Completed Date -->
          <div v-if="type === 'service' && data.completed_date">
            <span class="text-gray-600">Completed:</span>
            <span class="ml-2 font-medium">{{ formatDate(data.completed_date) }}</span>
          </div>

          <!-- Enrollment Details -->
          <div v-if="data.enrollment_details">
            <div class="text-gray-600 mb-1">Enrollment Details:</div>
            <div class="text-xs bg-gray-50 p-2 rounded">{{ data.enrollment_details }}</div>
          </div>

          <!-- Service-specific: Outcomes -->
          <div v-if="type === 'service' && data.outcomes">
            <div class="text-gray-600 mb-1">Outcomes:</div>
            <div class="text-xs bg-gray-50 p-2 rounded">{{ data.outcomes }}</div>
          </div>
        </div>

        <!-- Status Change Reason (if exists) -->
        <div v-if="data.latest_model_change_log?.change_reason?.status" class="text-xs bg-blue-50 p-2 rounded">
          <div class="font-semibold text-blue-900 mb-1">Status Change Reason:</div>
          <div class="text-blue-800">{{ data.latest_model_change_log.change_reason.status }}</div>
        </div>

        <!-- Status Update Dropdown -->
        <div class="pt-2 border-t">
          <div class="text-xs text-gray-600 mb-2">Update Status:</div>
          <EnrollmentStatusSelect
            :status="data.status"
            allow-all
            class="w-full"
            @update="handleStatusUpdate"
          />
        </div>
      </div>
    </template>
  </Card>
</template>
```

**Key Patterns:**
- Full-screen page for mobile, modal for desktop
- Mobile detection at navigation time
- Shared mobile card component
- Back button navigation
- Grid layout for summary stats

---

### 5.3 Solution Pattern 2: Responsive Modal Width (DETAIL VIEWS)

**Use for:** Detail view modals without tables (Program, Service, Need details)

**Why:** Quick fix, minimal code changes, adequate for read-only content

**Implementation:**

```vue
// Before - BAD
dialog.open(Program, {
  props: {
    header: 'Program Details',
    style: { width: '60vw' },  // = 225px on mobile
    modal: true,
  },
});

// After - GOOD
dialog.open(Program, {
  props: {
    header: 'Program Details',
    style: {
      width: 'min(95vw, 800px)',  // Responsive!
      maxHeight: '90vh',           // Prevent overflow
    },
    modal: true,
  },
});
```

**Width Guidelines:**
- **Program/Service Detail:** `min(95vw, 800px)`
- **Need Detail:** `min(95vw, 600px)` (smaller content)
- **Court Case Detail:** `min(95vw, 1280px)` (has nested table)
- **Visualization Modals:** `min(95vw, 1000px)`

**Additional Considerations:**
```vue
// Ensure modal content is responsive too
<template>
  <div class="p-4">
    <div class="flex flex-col gap-5">
      <!-- Cards stack on mobile automatically -->
      <Card>
        <template #content>
          <!-- Use responsive grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <DataText label="Field" :text="['Value']" />
          </div>
        </template>
      </Card>
    </div>
  </div>
</template>
```

---

### 5.4 Solution Pattern 3: Mobile Card for Nested Table (COURT CASE)

**Use for:** Modals with nested BrowseTable (CourtCase modal with court dates table)

**Why:** Optimize the nested table while keeping modal structure

**Implementation:**

#### Step 1: Create Mobile Card for Nested Data

**File:** `components/client/CourtDateCard.vue`

```vue
<script setup lang="ts">
interface Props {
  courtDate: ClientCourtCaseDate;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  edit: [courtDate: ClientCourtCaseDate];
  delete: [courtDate: ClientCourtCaseDate];
}>();
</script>

<template>
  <Card class="mb-3">
    <template #content>
      <div class="space-y-2">
        <!-- Date & Location Header -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="font-semibold text-lg">
              {{ formatDate(courtDate.court_date) }}
            </div>
            <div v-if="courtDate.location" class="text-sm text-gray-600 mt-1">
              <i class="pi pi-map-marker mr-1" />
              {{ courtDate.location }}
            </div>
          </div>
          <!-- Action Buttons -->
          <div class="flex gap-2">
            <Button
              icon="pi pi-pencil"
              size="small"
              outlined
              aria-label="Edit court date"
              @click="emit('edit', courtDate)"
            />
            <Button
              icon="pi pi-trash"
              severity="danger"
              size="small"
              outlined
              aria-label="Delete court date"
              @click="emit('delete', courtDate)"
            />
          </div>
        </div>

        <!-- Purpose -->
        <div v-if="courtDate.purpose" class="text-sm">
          <span class="text-gray-600">Purpose:</span>
          <span class="ml-2">{{ courtDate.purpose }}</span>
        </div>
      </div>
    </template>
  </Card>
</template>
```

#### Step 2: Add Mobile Card Slot to Nested Table

**Update:** `components/client/CourtCase.vue` (line 206)

```vue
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
    <Column field="court_date" header="Date" sortable>
      <!-- existing column -->
    </Column>
    <!-- other columns -->
  </template>
</BrowseTable>
```

#### Step 3: Optionally Increase Modal Width

```vue
// When opening CourtCase modal, use responsive width
dialog.open(CourtCase, {
  props: {
    header: 'Court Case Details',
    style: {
      width: 'min(95vw, 1280px)',  // Wider for nested content
      maxHeight: '90vh',
    },
    modal: true,
  },
  data: { courtCase: courtCase },
});
```

**Key Patterns:**
- Mobile card for nested table data
- Keep modal structure intact
- Responsive modal width
- Touch-friendly action buttons

---

### 5.5 Modal Implementation Checklist

**For Each Modal:**
- [ ] Identify modal type (critical workflow, detail view, nested table)
- [ ] Choose appropriate solution pattern
- [ ] Implement mobile optimization
- [ ] Test on real mobile devices
- [ ] Verify touch targets (44x44px minimum)
- [ ] Test with various data (empty, full, edge cases)
- [ ] Ensure responsive grids stack properly
- [ ] Test nested dialogs (if applicable)
- [ ] Verify back button behavior (full-screen pages)
- [ ] Check keyboard accessibility

---

## 6. Code Templates

### 6.1 Full Mobile Card Template

**File:** `components/[domain]/[Entity]MobileCard.vue`

```vue
<script setup lang="ts">
/**
 * Mobile card component for [Entity] display in BrowseTable
 * Used in: pages/[path]/index.vue
 */

interface Props {
  data: Entity; // Replace with your entity type
}

const props = defineProps<Props>();

const emit = defineEmits<{
  view: [data: Entity];
  edit: [data: Entity];
  delete: [data: Entity];
}>();

// Handlers
const handleView = () => emit('view', props.data);
const handleEdit = () => emit('edit', props.data);
const handleDelete = () => emit('delete', props.data);

// Computed values (if needed)
const displayName = computed(() => {
  return props.data.name || 'Unnamed';
});
</script>

<template>
  <Card class="mb-3 hover:shadow-lg transition-shadow">
    <template #content>
      <div class="space-y-3">

        <!-- ==================== HEADER ==================== -->
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <!-- Primary Title -->
            <div class="text-lg font-semibold text-primary">
              {{ data.name }}
            </div>
            <!-- Subtitle (optional) -->
            <div v-if="data.subtitle" class="text-sm text-gray-600 mt-1">
              {{ data.subtitle }}
            </div>
          </div>
          <!-- Status Badge -->
          <TagStatus :status="data.status" :text="true" />
        </div>

        <!-- ==================== KEY INFORMATION ==================== -->
        <!-- Grid Layout (2 columns) -->
        <div class="grid grid-cols-2 gap-2 text-sm">
          <div>
            <div class="text-xs text-gray-600">Label</div>
            <div class="font-medium">{{ data.value }}</div>
          </div>
          <!-- Add more grid items as needed -->
        </div>

        <!-- OR: Stacked Layout -->
        <div class="space-y-2 text-sm">
          <div>
            <div class="text-xs text-gray-600 mb-1">Label</div>
            <div class="font-medium">{{ data.value }}</div>
          </div>
          <!-- Add more sections as needed -->
        </div>

        <!-- ==================== METADATA ==================== -->
        <div class="text-xs text-gray-500 space-y-1 pt-2 border-t border-gray-200">
          <div class="flex justify-between">
            <span class="font-medium">Created:</span>
            <DateByWhom :date="data.created_at" :by="data.created_by?.display_name" />
          </div>
          <div class="flex justify-between">
            <span class="font-medium">Updated:</span>
            <DateByWhom :date="data.updated_at" :by="data.updated_by?.display_name" />
          </div>
        </div>

        <!-- ==================== ACTIONS ==================== -->
        <!-- Option 1: Multiple Equal-Width Buttons -->
        <div class="flex gap-2 pt-2">
          <Button
            label="View"
            icon="pi pi-eye"
            size="small"
            outlined
            class="flex-1"
            @click="handleView"
          />
          <Button
            label="Edit"
            icon="pi pi-pencil"
            size="small"
            class="flex-1"
            @click="handleEdit"
          />
        </div>

        <!-- Option 2: Primary + Secondary Actions -->
        <div class="flex gap-2 pt-2">
          <Button
            label="View Details"
            icon="pi pi-arrow-right"
            icon-pos="right"
            size="small"
            outlined
            class="flex-1"
            @click="handleView"
          />
          <Button
            icon="pi pi-pencil"
            size="small"
            outlined
            @click="handleEdit"
          />
          <Button
            icon="pi pi-trash"
            severity="danger"
            size="small"
            outlined
            @click="handleDelete"
          />
        </div>

        <!-- Option 3: With Overflow Menu -->
        <div class="flex gap-2 pt-2">
          <Button
            label="View"
            size="small"
            outlined
            class="flex-1"
            @click="handleView"
          />
          <Button
            label="Edit"
            size="small"
            class="flex-1"
            @click="handleEdit"
          />
          <Button
            icon="pi pi-ellipsis-v"
            size="small"
            outlined
            @click="handleMenu"
          />
        </div>
      </div>
    </template>
  </Card>
</template>

<style scoped>
/* Optional: Add transition effects */
.card {
  transition: all 0.2s ease;
}

.card:active {
  transform: scale(0.98);
}
</style>
```

### 6.2 Page Integration Template

```vue
<script setup lang="ts">
// Import the mobile card component
import EntityMobileCard from '~/components/domain/EntityMobileCard.vue';

// Existing code...
const table = ref<Paginator>(buildPaginator(null));
const tableFilters = ref<PaginatorFilters>(buildPaginatorFilters(null));

// Existing action handlers
const openViewDialog = (entity: Entity) => {
  // Existing view logic
};

const openEditDialog = (entity: Entity) => {
  // Existing edit logic
};

const deleteEntity = async (entity: Entity) => {
  // Existing delete logic
};
</script>

<template>
  <Card>
    <template #content>
      <BrowseTable
        v-model="table"
        v-model:paginator-filters="tableFilters"
        title="Entities"
        search
        @fetch-data="onFetchData"
      >
        <!-- ==================== NEW: Mobile Card ==================== -->
        <template #mobile-card="{ data }">
          <EntityMobileCard
            :data="data"
            @view="openViewDialog"
            @edit="openEditDialog"
            @delete="deleteEntity"
          />
        </template>

        <!-- ==================== EXISTING: Header Actions ==================== -->
        <template #header-actions>
          <!-- Keep existing header actions -->
          <NuxtLink to="/admin/entities/add">
            <Button>Add Entity</Button>
          </NuxtLink>
        </template>

        <!-- ==================== EXISTING: Filters ==================== -->
        <template #filters>
          <!-- Keep existing filters -->
        </template>

        <!-- ==================== EXISTING: Desktop Columns ==================== -->
        <template #columns>
          <!-- Keep ALL existing columns unchanged -->
          <!-- Desktop view still uses these -->
        </template>
      </BrowseTable>
    </template>
  </Card>
</template>
```

---

## 7. Testing & Quality Assurance

### 7.1 Pre-Implementation Checklist

Before starting implementation:
- [ ] Read the original table code thoroughly
- [ ] Identify all action handlers and their signatures
- [ ] List all display components used (TagStatus, UserDisplay, etc.)
- [ ] Check for any special row styling or conditions
- [ ] Review error states and edge cases

### 7.2 Development Testing Checklist

For each component:
- [ ] Component renders correctly in isolation
- [ ] Props are properly typed
- [ ] Emits are properly typed
- [ ] All actions work correctly
- [ ] Loading state displays properly
- [ ] Empty state displays properly
- [ ] Long text doesn't break layout
- [ ] Data with missing fields doesn't error

### 7.3 Mobile Device Testing Checklist

**Chrome DevTools (F12 → Device Toolbar):**
- [ ] iPhone SE (375px width) - Portrait
- [ ] iPhone 14 Pro (390px width) - Portrait
- [ ] iPhone 14 Pro Max (430px width) - Portrait
- [ ] iPad Mini (768px width) - Both orientations
- [ ] Android Small (360px width)
- [ ] Android Medium (384px width)

**Real Devices:**
- [ ] iOS Safari (iPhone)
- [ ] Android Chrome
- [ ] iPad Safari

**Interaction Testing:**
- [ ] Tap targets are at least 44x44px
- [ ] Cards don't overlap or cut off
- [ ] Scroll performance is smooth
- [ ] Filters work correctly
- [ ] Pagination works correctly
- [ ] Search works correctly
- [ ] Sort works correctly (if applicable)

### 7.4 Accessibility Testing

- [ ] Color contrast meets WCAG AA standards
- [ ] Focus indicators are visible
- [ ] Keyboard navigation works (if applicable)
- [ ] Screen reader can read card content
- [ ] Status indicators have text (not just color)
- [ ] Icons have aria-labels

### 7.5 Performance Testing

- [ ] Test with 10 items (one page)
- [ ] Test with 25 items
- [ ] Test with 50 items
- [ ] Monitor scroll performance
- [ ] Check memory usage (DevTools Performance tab)
- [ ] Ensure no layout thrashing

### 7.6 Edge Case Testing

---

### 7.7 Modal-Specific Testing Checklist

**For All Modals:**
- [ ] Modal opens correctly on mobile devices
- [ ] Modal width is appropriate (no excessive white space or overflow)
- [ ] Content is readable without horizontal scrolling
- [ ] Close button (X) is accessible and touch-friendly
- [ ] Modal content stacks properly (cards, grids)
- [ ] Scroll behavior works correctly (no scroll-within-scroll issues)
- [ ] Loading states display correctly

**For Full-Screen Pages (Enrollment Modals):**
- [ ] Page navigates correctly on mobile
- [ ] Back button works and returns to correct location
- [ ] Page state is preserved when navigating back
- [ ] Desktop still uses modal (not page)
- [ ] Mobile detection works at correct breakpoint (768px)
- [ ] Summary grids stack properly (grid-cols-2)
- [ ] Mobile cards render correctly
- [ ] Status dropdown works smoothly on touch devices
- [ ] Confirmation dialogs appear and function correctly
- [ ] Data refreshes after actions

**For Detail View Modals:**
- [ ] Responsive width applies correctly (`min(95vw, Xpx)`)
- [ ] All cards display without overflow
- [ ] DataText components are responsive
- [ ] Long text wraps appropriately
- [ ] Category breadcrumbs don't break layout
- [ ] All sections are visible without excessive scrolling
- [ ] Modal doesn't exceed viewport height

**For Modals with Nested Tables:**
- [ ] Nested table has mobile-card slot implemented
- [ ] Mobile cards display correctly within modal
- [ ] Action buttons in cards are touch-friendly
- [ ] Nested dialogs (e.g., Add Court Date) work correctly
- [ ] Modal width accommodates content
- [ ] Table pagination works within modal

- [ ] Empty data (no items)
- [ ] Null/undefined values
- [ ] Very long text values
- [ ] Special characters in text
- [ ] Many nested items (e.g., many team members)
- [ ] Loading state
- [ ] Error state

---

## 8. Common Pitfalls

### 8.1 Layout Issues

**❌ Problem:** Text overflow breaks layout
```vue
<!-- BAD: No text truncation -->
<div class="font-semibold">
  {{ data.very_long_name_that_could_break_the_layout }}
</div>
```

**✅ Solution:** Add truncation or wrap
```vue
<!-- GOOD: Truncate with ellipsis -->
<div class="font-semibold truncate">
  {{ data.very_long_name_that_could_break_the_layout }}
</div>

<!-- OR: Allow wrapping with line clamp -->
<div class="font-semibold line-clamp-2">
  {{ data.very_long_name_that_could_break_the_layout }}
</div>
```

---

**❌ Problem:** Fixed widths break responsive design
```vue
<!-- BAD: Fixed pixel widths -->
<div class="w-[300px]">
  Content
</div>
```

**✅ Solution:** Use flex or percentage widths
```vue
<!-- GOOD: Flexible widths -->
<div class="flex-1">
  Content
</div>

<!-- OR: Full width on mobile -->
<div class="w-full">
  Content
</div>
```

---

### 8.2 Action Handling

**❌ Problem:** Event bubbling conflicts
```vue
<!-- BAD: Card click conflicts with button click -->
<Card @click="viewCard">
  <Button @click="editCard">Edit</Button>
</Card>
```

**✅ Solution:** Stop event propagation
```vue
<!-- GOOD: Prevent bubbling -->
<Card @click="viewCard">
  <Button @click.stop="editCard">Edit</Button>
</Card>
```

---

**❌ Problem:** Missing emit type definitions
```vue
<!-- BAD: Untyped emits -->
const emit = defineEmits(['view', 'edit']);
```

**✅ Solution:** Type emits properly
```vue
<!-- GOOD: Typed emits -->
const emit = defineEmits<{
  view: [data: Entity];
  edit: [data: Entity];
}>();
```

---

### 8.3 Data Handling

**❌ Problem:** Assuming data always exists
```vue
<!-- BAD: No null checks -->
<div>{{ data.user.display_name }}</div>
```

**✅ Solution:** Use optional chaining and fallbacks
```vue
<!-- GOOD: Safe access -->
<div>{{ data.user?.display_name || 'Unknown' }}</div>

<!-- OR: Conditional rendering -->
<div v-if="data.user">
  {{ data.user.display_name }}
</div>
<div v-else class="text-gray-400 italic">
  No user assigned
</div>
```

---

**❌ Problem:** Not handling empty arrays
```vue
<!-- BAD: Shows empty space -->
<div v-for="item in data.items" :key="item.id">
  {{ item.name }}
</div>
```

**✅ Solution:** Show empty state
```vue
<!-- GOOD: Empty state -->
<div v-if="data.items?.length">
  <div v-for="item in data.items" :key="item.id">
    {{ item.name }}
  </div>
</div>
<div v-else class="text-gray-400 italic text-sm">
  No items available
</div>
```

---

### 8.4 Touch Targets

**❌ Problem:** Touch targets too small
```vue
<!-- BAD: Small icon button (32x32px) -->
<Button icon="pi pi-pencil" size="small" />
```

**✅ Solution:** Ensure 44x44px minimum
```vue
<!-- GOOD: Add padding for larger hit area -->
<Button
  icon="pi pi-pencil"
  size="small"
  class="min-w-[44px] min-h-[44px]"
/>

<!-- OR: Use label for larger target -->
<Button
  label="Edit"
  icon="pi pi-pencil"
  size="small"
/>
```

---

### 8.5 Performance

**❌ Problem:** Heavy computations in template
```vue
<!-- BAD: Expensive filter in v-for -->
<div v-for="item in data.items.filter(i => i.status === 'active')" :key="item.id">
  {{ item.name }}
</div>
```

**✅ Solution:** Use computed properties
```vue
<script setup>
const activeItems = computed(() => {
  return props.data.items?.filter(i => i.status === 'active') || [];
});
</script>

<template>
  <div v-for="item in activeItems" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

---

## 9. Implementation Roadmap

### Overview

**Total Components:** 18 Tables + 10 Modals = 28 Components
**Total Estimated Effort:** 68-90 hours (8.5-11 developer days)
**Timeline:** 7-8 weeks
**Team:** 1-2 frontend developers

---

### Phase 1: CRITICAL - Enrollment Modals (Week 1-2)

**Goal:** Enable critical enrollment workflows on mobile devices

**Priority:** CRITICAL - Workflow Blocker

| Day | Component | Type | Estimated Hours | Developer |
|-----|-----------|------|-----------------|-----------|
| 1-2 | EnrollmentRequestMobileCard | Card | 3-4 hours | TBD |
| 2-3 | Program Enrollment Requests Page | Full-screen page | 3-4 hours | TBD |
| 4-5 | Service Enrollment Requests Page | Full-screen page | 3-4 hours | TBD |
| 5 | Mobile detection & routing | Logic | 1-2 hours | TBD |
| 6-7 | Testing on real devices | Testing | 3-4 hours | TBD |
| **Total** | **Enrollment modals** | | **13-18 hours** | |

**Deliverables:**
- EnrollmentRequestMobileCard component (shared by both)
- `/admin/programs/[id]/enrollment-requests` page
- `/admin/services/[id]/enrollment-requests` page
- Mobile detection in parent pages
- Field staff can manage enrollments on mobile
- Zero horizontal scrolling
- Touch-friendly status dropdowns

---

### Phase 2: High-Priority Main Pages (Week 3-4)

**Goal:** Get most frequently accessed pages mobile-ready

**Priority:** HIGH - Frequently Used by Field Staff

| Day | Component | Estimated Hours | Developer |
|-----|-----------|-----------------|-----------|
| 1-2 | Admin Programs (2 tables) + ProgramMobileCard | 5-7 hours | TBD |
| 3 | Admin Services + ServiceMobileCard | 4-5 hours | TBD |
| 4 | Community Events + EventMobileCard | 2-3 hours | TBD |
| 5 | Community Incidents + IncidentMobileCard | 2-3 hours | TBD |
| 6 | Testing & bug fixes | 2-3 hours | TBD |
| **Total** | **4 pages (5 tables)** | **15-21 hours** | |

**Deliverables:**
- 4 new mobile card components
- 4 pages with mobile-card slots
- Field staff can browse programs, services, events, incidents on mobile

---

### Phase 3: Client Detail Tabs - Activity & Services (Week 5)

**Goal:** Mobile-optimize most critical client tabs

**Priority:** HIGH - Core Case Management

| Day | Component | Estimated Hours | Developer |
|-----|-----------|-----------------|-----------|
| 1-2 | Activity - Check-ins + CheckInMobileCard | 3-4 hours | TBD |
| 2 | Activity - Events (inline template) | 1-2 hours | TBD |
| 2 | Activity - Incidents (inline template) | 1-2 hours | TBD |
| 3-4 | Services (2 tables) + ClientServiceMobileCard | 5-6 hours | TBD |
| 5 | Testing | 2 hours | TBD |
| **Total** | **4 components (5 tables)** | **12-16 hours** | |

**Deliverables:**
- CheckInMobileCard component
- ClientServiceMobileCard component
- 2 inline templates for simple tables
- Activity and Services tabs mobile-ready

---

### Phase 4: Client Detail Tabs - Programs & Needs (Week 6)

**Goal:** Complete critical client tab optimization

**Priority:** HIGH - Case Management Workflows

| Day | Component | Estimated Hours | Developer |
|-----|-----------|-----------------|-----------|
| 1-2 | Programs (2 tables) + ClientProgramMobileCard | 5-6 hours | TBD |
| 3-4 | Needs (2 tables) + NeedMobileCard (with urgent highlighting) | 4-5 hours | TBD |
| 5 | Testing | 2 hours | TBD |
| **Total** | **2 components (4 tables)** | **11-13 hours** | |

**Deliverables:**
- ClientProgramMobileCard component
- NeedMobileCard component with urgent highlighting
- Programs and Needs tabs mobile-ready

---

### Phase 5: Justice Tab + Court Case Modal (Week 7)

**Goal:** Mobile-optimize legal and safety data

**Priority:** HIGH - Legal Data + Modal with Nested Table

| Day | Component | Type | Estimated Hours | Developer |
|-----|-----------|------|-----------------|-----------|
| 1 | Court Cases table + CourtCaseMobileCard | Table | 3-4 hours | TBD |
| 2 | Police Contacts + PoliceContactMobileCard | Table | 3-4 hours | TBD |
| 3 | Incidents (Justice) inline template | Table | 1-2 hours | TBD |
| 4 | CourtCase modal - CourtDateCard for nested table | Modal | 4-5 hours | TBD |
| 5 | Testing | Testing | 2-3 hours | TBD |
| **Total** | **3 tables + 1 modal** | | **13-18 hours** | |

**Deliverables:**
- CourtCaseMobileCard, PoliceContactMobileCard components
- CourtDateCard for nested table in modal
- Justice tab fully mobile-ready
- Court case modal with mobile-optimized nested table

---

### Phase 6: Detail View Modals - Quick Wins (Week 7)

**Goal:** Fix all detail view modal widths

**Priority:** HIGH - Quick Fixes (< 2 hours total)

| Component | Modal Width Change | Estimated Time |
|-----------|-------------------|----------------|
| Program Detail | `width: '60vw'` → `width: 'min(95vw, 800px)'` | 15 min |
| Service Detail | `width: '60vw'` → `width: 'min(95vw, 800px)'` | 15 min |
| Need Detail | `width: '40vw'` → `width: 'min(95vw, 600px)'` | 15 min |
| ClientProgram Detail | `width: '60vw'` → `width: 'min(95vw, 800px)'` | 15 min |
| ClientService Detail | `width: '60vw'` → `width: 'min(95vw, 800px)'` | 15 min |
| Testing | All modals on mobile devices | 30 min |
| **Total** | **5 modals** | **1.5-2 hours** |

**Deliverables:**
- All detail view modals usable on mobile
- No code changes needed (just dialog.open params)
- Immediate improvement in mobile UX

---

### Phase 7: Remaining Pages (Week 8)

**Goal:** Complete table optimization for admin pages

**Priority:** MEDIUM - Admin Functions

| Day | Component | Estimated Hours | Developer |
|-----|-----------|-----------------|-----------|
| 1 | Admin Users + UserMobileCard | 2-3 hours | TBD |
| 2 | Admin Teams (inline template) | 1-2 hours | TBD |
| 2 | Admin Roles (inline template) | 1 hour | TBD |
| 3 | Testing | 1-2 hours | TBD |
| **Total** | **3 components** | **5-8 hours** | |

**Deliverables:**
- UserMobileCard component
- 2 inline templates
- All admin pages mobile-ready
- 100% table coverage complete

---

### Phase 8: Optional Enhancements (If Time Permits)

**Goal:** Polish and optional optimizations

**Priority:** LOW - Nice to Have

| Component | Type | Estimated Hours |
|-----------|------|-----------------|
| TreeOfLifeVisualization modal width | Modal | 1 hour |
| ProgramCoverage modal width | Modal | 1 hour |
| Performance optimization | Testing | 2-3 hours |
| User feedback iteration | Polish | 2-4 hours |
| Additional documentation | Docs | 2-3 hours |
| **Total** | **Optional** | **8-12 hours** |

---

### Summary Timeline

| Phase | Duration | Components | Type | Hours | Status |
|-------|----------|------------|------|-------|--------|
| **Phase 1** | Week 1-2 | 2 modals | CRITICAL | 13-18 | Not Started |
| **Phase 2** | Week 3-4 | 4 pages (5 tables) | HIGH | 15-21 | Not Started |
| **Phase 3** | Week 5 | 4 comps (5 tables) | HIGH | 12-16 | Not Started |
| **Phase 4** | Week 6 | 2 comps (4 tables) | HIGH | 11-13 | Not Started |
| **Phase 5** | Week 7 | 3 tables + 1 modal | HIGH | 13-18 | Not Started |
| **Phase 6** | Week 7 | 5 modals | HIGH | 1.5-2 | Not Started |
| **Phase 7** | Week 8 | 3 pages | MEDIUM | 5-8 | Not Started |
| **Phase 8** | Optional | Polish | LOW | 8-12 | Optional |
| **Total** | **7-8 weeks** | **28 components** | | **71-96 hours** | |

**Components Breakdown:**
- **Tables:** 18 components (18 tables total)
- **Modals:** 10 components (2 critical, 1 nested table, 5 detail views, 2 visualization)

**Critical Path:**
1. **Week 1-2:** Enrollment modals (CRITICAL - unblocks field staff)
2. **Week 3-4:** High-traffic pages (enables mobile usage)
3. **Week 5-6:** Client tabs (core case management)
4. **Week 7:** Justice tab + modal fixes (legal data + quick wins)
5. **Week 8:** Remaining pages (complete coverage)

---

## 10. Success Criteria

### 10.1 Technical Criteria

- [ ] All 18 tables have mobile-card slots implemented
- [ ] 2 critical enrollment modals converted to full-screen pages
- [ ] 1 modal with nested table optimized
- [ ] 5 detail view modals have responsive widths
- [ ] Mobile view automatically activates below 768px
- [ ] Desktop view remains unchanged
- [ ] No console errors on mobile devices
- [ ] Performance metrics:
  - [ ] First Contentful Paint < 1.5s
  - [ ] Largest Contentful Paint < 2.5s
  - [ ] Cumulative Layout Shift < 0.1

### 10.2 UX Criteria

- [ ] All touch targets are at least 44x44px
- [ ] Cards have consistent spacing (mb-3)
- [ ] Loading states display correctly
- [ ] Empty states display correctly
- [ ] All actions are accessible
- [ ] Text is readable without zooming
- [ ] No horizontal scrolling required

### 10.3 Code Quality Criteria

- [ ] Components follow ClientCard pattern
- [ ] TypeScript types are complete
- [ ] No hardcoded values
- [ ] Reusable components utilized
- [ ] Code is DRY (Don't Repeat Yourself)
- [ ] Comments explain complex logic
- [ ] Tests pass (if applicable)

### 10.4 Documentation Criteria

- [ ] BrowseTable.md updated with mobile examples
- [ ] Component documentation includes mobile screenshots
- [ ] Implementation patterns documented
- [ ] Common pitfalls documented
- [ ] Testing checklist completed

---

## 11. Resources & References

### 11.1 Key Files

**Reference Implementation:**
- `/pages/clients/index.vue` (lines 37-39)
- `/components/client/ClientCard.vue`

**BrowseTable Component:**
- `/components/generic/BrowseTable.vue` (lines 11, 227-243, 246)

**Documentation:**
- `/frontend/docs/BrowseTable.md`
- `/Planning/mobile-optimization-audit.md`

### 11.2 Design System Components

**PrimeVue Components:**
- `Card` - Card container
- `Button` - Action buttons
- `Tag` - Status badges
- `Menu` - Overflow menus

**Custom Components:**
- `TagStatus` - Status indicators
- `RiskLevelDisplay` - Risk level display
- `UserDisplay` - User information
- `DateByWhom` - Date with attribution

### 11.3 Tailwind Utilities

**Layout:**
- `space-y-3` - Vertical spacing
- `flex justify-between items-start` - Header layout
- `grid grid-cols-2 gap-2` - Grid layout
- `border-t border-gray-200` - Separator

**Typography:**
- `text-lg font-semibold text-primary` - Titles
- `text-xs text-gray-600` - Labels
- `text-sm text-gray-600` - Subtitles
- `text-gray-400 italic` - Empty states

**Interaction:**
- `hover:shadow-lg` - Hover effect
- `transition-shadow` - Smooth transitions
- `cursor-pointer` - Clickable indicator

### 11.4 Development Tools

**Chrome DevTools:**
- Device toolbar (Ctrl+Shift+M)
- Performance tab
- Lighthouse (mobile audit)

**Real Device Testing:**
- Dev server: `https://lifecamp.ddev.site:3000`
- Network: Same WiFi as dev machine
- iOS: Safari
- Android: Chrome

### 11.5 External Resources

- Tailwind CSS Docs: https://tailwindcss.com/docs
- PrimeVue Docs: https://primevue.org/
- WCAG Guidelines: https://www.w3.org/WAI/WCAG21/quickref/
- Touch Target Size: https://web.dev/accessible-tap-targets/

---

## 12. Appendix A: Quick Reference

### Component Complexity Decision Tree

```
Is the table simple (2-4 columns)?
├─ Yes → Use inline template
│  └─ Example: Roles, Client Events
└─ No → Create separate component
   │
   Are there 5-7 columns?
   ├─ Yes → Medium complexity
   │  └─ Example: Users, Activity Logs
   └─ No → High complexity (8+ columns)
      └─ Example: Programs, Court Cases
```

### Action Button Patterns

```
How many actions?
├─ 1 action → Full-width button
├─ 2 actions → flex gap-2, flex-1 on both
├─ 3 actions → flex gap-2, flex-1 on all
└─ 4+ actions → 2 main buttons + overflow menu
```

### Card Section Order

1. **Header** (Required)
   - Title (left)
   - Status badge (right)

2. **Key Information** (Required)
   - Grid or stacked layout
   - Most important data

3. **Additional Info** (Optional)
   - Tags, badges, lists
   - Secondary data

4. **Metadata** (Optional)
   - Created/Updated dates
   - Border separator above

5. **Actions** (Required)
   - Buttons or menu
   - Border separator above (optional)

---

## 13. Appendix B: Modal Solution Decision Tree

```
What type of modal is it?

├─ Has table with 5+ columns?
│  ├─ Yes → Is it critical workflow (enrollment)?
│  │  ├─ Yes → Full-screen mobile page (Pattern 1)
│  │  └─ No → Mobile-card slot for table (Pattern 3)
│  └─ No → Continue...
│
├─ Detail view modal (read-only cards)?
│  └─ Yes → Responsive width fix (Pattern 2)
│
├─ Has nested BrowseTable?
│  └─ Yes → Mobile-card slot for nested table (Pattern 3)
│
└─ Visualization/data display?
   └─ Yes → Responsive width + grid adjustments (Pattern 2)
```

**Pattern Reference:**
- **Pattern 1:** Full-screen mobile pages (enrollment modals)
- **Pattern 2:** Responsive modal width (detail views, visualizations)
- **Pattern 3:** Mobile-card for nested table (court case modal)

---

## 14. Appendix C: Jira Ticket Templates

### Template 1: Table Mobile Optimization

```markdown
# [Component Name] - Mobile Optimization

## Description
Implement mobile-optimized card view for [Component Name] table using BrowseTable mobile-card slot.

## Current State
- Desktop table with [X] columns
- No mobile optimization
- Users experience horizontal scrolling on mobile devices

## Acceptance Criteria
- [ ] Mobile card component created following ClientCard pattern
- [ ] mobile-card slot added to BrowseTable
- [ ] Desktop view remains unchanged
- [ ] All actions work correctly on mobile
- [ ] Touch targets are at least 44x44px
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

## Technical Details
- **File to modify:** `pages/[path]/index.vue`
- **New component:** `components/[domain]/[Entity]MobileCard.vue`
- **Columns:** [X]
- **Actions:** [View, Edit, Delete, etc.]
- **Complexity:** [Low/Medium/High]

## Design Pattern
Follow ClientCard component pattern:
- Header: Title + Status badge
- Key Info: Grid or stacked layout
- Metadata: Created/Updated with border
- Actions: Button group or menu

## Testing Checklist
- [ ] Chrome DevTools device emulation
- [ ] Real iOS device testing
- [ ] Real Android device testing
- [ ] Touch target verification
- [ ] Performance check
- [ ] Accessibility check

## Estimated Effort
[X] hours

## Priority
[High/Medium/Low]

## Dependencies
None (or list any dependencies)

## Resources
- Reference: `/components/client/ClientCard.vue`
- Documentation: `/Planning/mobile-optimization-implementation-plan.md`
- Audit: `/Planning/COMPLETE-MOBILE-OPTIMIZATION-AUDIT.md`
```

---

### Template 2: Modal Mobile Optimization (Full-Screen)

```markdown
# [Modal Name] - Mobile Optimization (Full-Screen Page)

## Description
Convert [Modal Name] to use full-screen pages on mobile while maintaining modal on desktop. This modal contains a table that doesn't work well on small screens.

## Current State
- Modal opens at [X]vw width (= ~[Y]px on mobile)
- Contains BrowseTable with [Z] columns
- Horizontal scrolling required on mobile
- Critical workflow blocker for field staff

## Acceptance Criteria
- [ ] New full-screen page created at `/[path]/[id]/[subpath]`
- [ ] EnrollmentRequestMobileCard component created/reused
- [ ] Mobile detection implemented in parent page
- [ ] Mobile (<768px): Navigates to full-screen page
- [ ] Desktop (≥768px): Opens modal as before
- [ ] Back button works correctly on mobile
- [ ] Summary cards use responsive grid (grid-cols-2)
- [ ] Mobile cards display all data clearly
- [ ] Status updates work on mobile
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No console errors
- [ ] Code review completed

## Technical Details
- **New page:** `pages/[path]/[id]/[subpath].vue`
- **Mobile card:** `components/[domain]/EnrollmentRequestMobileCard.vue` (or new)
- **Parent page to update:** `pages/[path]/index.vue`
- **Modal to preserve:** `components/[domain]/[Modal].vue` (desktop only)

## Implementation Steps
1. Create mobile card component (if new)
2. Create full-screen page with back button
3. Add mobile detection to parent page
4. Test mobile navigation flow
5. Test desktop modal still works
6. User acceptance testing

## Estimated Effort
[X] hours

## Priority
CRITICAL - Workflow Blocker

## Resources
- Pattern: Section 5.2 in implementation plan
- Example: Program Enrollment Requests
```

---

### Template 3: Modal Width Quick Fix

```markdown
# [Modal Name] - Responsive Width Fix

## Description
Update [Modal Name] to use responsive width instead of fixed viewport units for better mobile display.

## Current State
- Modal width: `[X]vw` (= [Y]px on mobile)
- Content feels cramped on mobile devices
- No horizontal scrolling but poor UX

## Acceptance Criteria
- [ ] Modal width changed to `min(95vw, [X]px)`
- [ ] maxHeight added: `90vh`
- [ ] Content displays well on mobile
- [ ] All cards/grids stack properly
- [ ] Long text wraps correctly
- [ ] Tested on iOS Safari and Android Chrome
- [ ] Desktop experience unchanged

## Technical Details
- **File to update:** Location where `dialog.open([Modal], ...)` is called
- **Change:** Update style property only
- **No new files needed**

## Implementation
```vue
// Change this line:
style: { width: '[X]vw' }

// To this:
style: {
  width: 'min(95vw, [X]px)',
  maxHeight: '90vh'
}
```

## Estimated Effort
15 minutes

## Priority
HIGH - Quick Win

## Resources
- Pattern: Section 5.3 in implementation plan
```

---

**Document End**

For questions or assistance, contact the development team lead.

**Related Documents:**
- Scope & Planning: `/Planning/COMPLETE-MOBILE-OPTIMIZATION-AUDIT.md`
- Implementation: `/Planning/mobile-optimization-implementation-plan.md` (this document)
