# Jira Sprint Structure Board to Azure DevOps Migration
## Requirements Document

**Project:** JiraSprintStructureBoard  
**Goal:** Replicate Jira Structure Board from `https://agile.pros.com/secure/StructureBoard.jspa?s=350#` into Azure DevOps  
**Reference Project:** JiraStructureBoard (similar logic)  
**Date:** August 3, 2026  
**Status:** Requirements Definition

---

## 1. Executive Summary

This project aims to migrate a **Jira Sprint Structure Board** to **Azure DevOps** with enhanced sprint-focused features. The primary enhancement is adding **color-coded sprint workload analysis by assignee** that compares remaining work estimates against remaining days in the sprint.

### Key Differences from JiraStructureBoard:
- **Sprint-Focused** (not portfolio-level)
- **By Assignee Grouping** (swimlanes)
- **Daily Velocity Calculation** (remaining work ÷ remaining days)
- **Workload Capacity Alerts** (if work > available time)

---

## 2. Business Requirements

### 2.1 Primary Goal
```
Migrate Jira Sprint Structure Board to Azure DevOps
while adding intelligent workload distribution visualization
```

### 2.2 Key Features Required
- [ ] Sprint-level hierarchical board
- [ ] Task allocation by assignee
- [ ] Remaining work tracking (hours/days)
- [ ] Remaining sprint days calculation
- [ ] Color-coded workload status (Green/Amber/Red)
- [ ] Burndown tracking
- [ ] Team velocity insights
- [ ] Capacity planning view

### 2.3 Success Criteria
```
✅ Board displays all sprint work items
✅ Workload color coding by assignee (Green/Amber/Red)
✅ Automatic calculation of remaining work vs remaining days
✅ Sprint burndown chart
✅ Team workload distribution visible
✅ Alerts for overallocated team members
✅ Zero manual status updates (all automated via formulas)
```

---

## 3. Sprint Workload Analysis Formula

### 3.1 Core Logic: Remaining Work vs Available Time

```
FORMULA: Daily Required Velocity = Remaining Work / Remaining Days

Example:
- Sprint Duration: 2 weeks (14 days)
- Current Day: Day 5
- Remaining Days: 9 days
- Developer A's Remaining Work: 45 hours
- Daily Required Velocity: 45 / 9 = 5 hours/day
```

### 3.2 Color Coding Rules (By Assignee)

```javascript
IF (RemainingDaysInSprint <= 0) THEN
  Status = "Sprint Ended"
  Color = Blue
  
ELSE
  DailyVelocityRequired = RemainingWork / RemainingDaysInSprint
  
  IF (DailyVelocityRequired > 8 hours/day) THEN
    Status = "🔴 RED - Overallocated"
    Reason = "Requires > 8 hrs/day (unrealistic pace)"
    Action = "Reallocation needed"
    
  ELSE IF (DailyVelocityRequired > 6 hours/day) THEN
    Status = "🟠 AMBER - At Capacity"
    Reason = "Requires 6-8 hrs/day (high pressure)"
    Action = "Monitor closely"
    
  ELSE IF (DailyVelocityRequired > 4 hours/day) THEN
    Status = "🟢 GREEN - Healthy Load"
    Reason = "Requires 4-6 hrs/day (sustainable)"
    Action = "On track"
    
  ELSE
    Status = "🟢 GREEN - Light Load"
    Reason = "Requires < 4 hrs/day (comfortable)"
    Action = "Can take more work"
```

### 3.3 Visual Representation

```
SPRINT WORKLOAD BY ASSIGNEE

Developer A  [████████░░░░░░░░░░]  45h remaining / 9 days = 5.0 hrs/day  🟢 GREEN
Developer B  [█████████████░░░░░░]  65h remaining / 9 days = 7.2 hrs/day  🟠 AMBER
Developer C  [██████████████░░░░░]  80h remaining / 9 days = 8.9 hrs/day  🔴 RED
QA Engineer  [██░░░░░░░░░░░░░░░░░]  15h remaining / 9 days = 1.7 hrs/day  🟢 GREEN
Designer     [███░░░░░░░░░░░░░░░░░░]  25h remaining / 9 days = 2.8 hrs/day  🟢 GREEN
```

---

## 4. Technical Requirements

### 4.1 Work Item Hierarchy (Sprint-Specific)

```
Sprint (Container)
├── Epic (Optional, for large features)
│   └── Story
│       ├── Task
│       └── Subtask
└── Story (Direct)
    ├── Task
    └── Subtask
```

**No Portfolio/Initiative level** (unlike JiraStructureBoard)

### 4.2 Custom Fields Required

```json
{
  "sprintWorkloadFields": [
    {
      "name": "RemainingWork",
      "type": "Number (hours)",
      "description": "Hours of work remaining",
      "unit": "hours",
      "required": true
    },
    {
      "name": "OriginalEstimate",
      "type": "Number (hours)",
      "description": "Total estimated hours",
      "unit": "hours",
      "required": true
    },
    {
      "name": "SprintId",
      "type": "Identifier",
      "description": "Which sprint this belongs to",
      "required": true
    },
    {
      "name": "DailyVelocityRequired",
      "type": "Number (calculated, read-only)",
      "description": "Hours per day needed to complete",
      "unit": "hrs/day",
      "formula": "RemainingWork / RemainingDaysInSprint"
    },
    {
      "name": "WorkloadStatus",
      "type": "Dropdown (calculated)",
      "description": "Green/Amber/Red based on velocity",
      "options": ["Green - Healthy", "Amber - At Capacity", "Red - Overallocated"],
      "formula": "Based on DailyVelocityRequired"
    },
    {
      "name": "SprintProgress",
      "type": "Number % (calculated)",
      "description": "% of sprint work completed",
      "formula": "(OriginalEstimate - RemainingWork) / OriginalEstimate * 100"
    },
    {
      "name": "AssigneeCapacity",
      "type": "Summary (calculated)",
      "description": "Total remaining work for assignee in sprint",
      "aggregation": "Sum of all items assigned to person"
    }
  ]
}
```

### 4.3 Power Automate Workflows Required

#### **Workflow 1: Calculate Daily Velocity Required**
```
Trigger: When work item updated in active sprint
Condition: RemainingWork OR RemainingDaysInSprint changed

Actions:
1. Get sprint info: Start date, End date, Today's date
2. Calculate: RemainingDaysInSprint = DATEDIF(TODAY, SprintEndDate)
3. Calculate: DailyVelocityRequired = RemainingWork / RemainingDaysInSprint
4. Update field: DailyVelocityRequired with calculated value
5. Trigger Workflow 2 (WorkloadStatus calculation)
```

#### **Workflow 2: Update Workload Status Color**
```
Trigger: After DailyVelocityRequired calculated

Actions:
1. Read: DailyVelocityRequired value
2. Evaluate conditions:
   - IF > 8 hrs/day → Red (Overallocated)
   - ELSE IF > 6 hrs/day → Amber (At Capacity)
   - ELSE IF > 4 hrs/day → Green (Healthy)
   - ELSE → Green (Light Load)
3. Update: WorkloadStatus field with color + reason
4. If Red: Send notification to assignee + project manager
```

#### **Workflow 3: Aggregate Assignee Capacity**
```
Trigger: When any item assigned to person changes

Actions:
1. Get all active sprint items for assignee
2. Sum: Total RemainingWork for all their items
3. Calculate team utilization percentage
4. Update dashboards
5. Alert if any team member overallocated
```

#### **Workflow 4: Sprint End Detection**
```
Trigger: Daily at sprint end time

Actions:
1. Check if sprint ended
2. Set all items to "Sprint Ended" status
3. Archive workload calculations
4. Generate sprint retrospective report
5. Update cumulative velocity history
```

---

## 5. Configurable Views & Filtering Options

### 5.0 Board Configuration (From Actual Jira Structure Board)

The Jira Structure Board screenshot shows extensive filtering and grouping capabilities:

**Available Grouping Options (Swimlanes/Rows):**
```
✓ By Assignee (Primary view in screenshot)
✓ By Epic
✓ By Release / Fix Version
✓ By Sprint
✓ By Skillset (UI Task / BE Task / QA Task / Design)
✓ By Status (On Track, At Risk, etc.)
✓ By Priority
✓ Group By EpicKey
✓ Show by epic
✓ Sub-tasks
```

**Available Filters/Quick Actions:**
```
✓ Assigned to me
✓ Unclosed (work items still in progress)
✓ Unresolved (items not yet resolved)
✓ Release Version Filter (6.10.0, 6.9.0, etc.)
✓ Team Filter (Sheeba's Team, etc.)
✓ Open Sprints
✓ Open and Future Sprints
✓ Show by epic
✓ Epic filter
✓ By Status
✓ Sub-tasks visibility
✓ Updated This Year
```

**Critical Data Quality Filters (NEW):**
```
✓ Missing Estimates - Shows items without time estimates
✓ Missing Assignees - Shows unassigned work items
✓ Need Assignees - Highlights items needing assignment
✓ In Testing - Filter by QA/testing status
✓ UI Task - Filter by skill type
✓ QF Tasks - QA/QF specific items
✓ (For removal) Development - Items marked for removal
```

**Key Columns Visible:**
```
Column 1: Item (Issue Key + Title)
Column 2: Health Check (🟢 On Track, 🟠 At Risk badge)
Column 3: Release Date
Column 4: Progress (Visual bar with %)
Column 5: Tasks Since Sprint (numeric count)
```

**Board Characteristics:**
- Expandable/Collapsible rows (►/▼ indicators visible)
- 240+ items shown (scalable)
- Color-coded health status badges (Green "On Track")
- Progress bars showing completion %
- Team member profile pictures with name links
- Dynamic filtering allowing multiple simultaneous filters

---

## 6. Color Coding by Assignee

### 6.1 Kanban Board View (Swimlanes by Assignee)

```
╔════════════════════════════════════════════════════════════════════╗
║  SPRINT 1 (Aug 3-17, 2026) - 9 Days Remaining                      ║
║  Swimlanes by Assignee + Workload Status                           ║
╠════════════════════════════════════════════════════════════════════╣

🟢 Developer A (GREEN - Healthy Load)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Remaining: 45h | Daily Required: 5.0 hrs/day | Capacity: 72%
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Task A1      │  │ Task A2      │  │ Task A3      │
│ 15h remain   │  │ 12h remain   │  │ 18h remain   │
│ IN PROGRESS  │  │ TO DO        │  │ IN REVIEW    │
└──────────────┘  └──────────────┘  └──────────────┘

🟠 Developer B (AMBER - At Capacity)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Remaining: 65h | Daily Required: 7.2 hrs/day | Capacity: 90%
⚠️ WARNING: High workload, monitor progress daily
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Task B1      │  │ Task B2      │  │ Task B3      │
│ 25h remain   │  │ 20h remain   │  │ 20h remain   │
│ IN PROGRESS  │  │ IN PROGRESS  │  │ TO DO        │
└──────────────┘  └──────────────┘  └──────────────┘

🔴 Developer C (RED - Overallocated)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Remaining: 80h | Daily Required: 8.9 hrs/day | Capacity: 111%
🚨 CRITICAL: Overallocated! Reallocation required immediately
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Task C1      │  │ Task C2      │  │ Task C3      │
│ 30h remain   │  │ 25h remain   │  │ 25h remain   │
│ IN PROGRESS  │  │ IN PROGRESS  │  │ TO DO        │
└──────────────┘  └──────────────┘  └──────────────┘

🟢 QA Engineer (GREEN - Light Load)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Remaining: 15h | Daily Required: 1.7 hrs/day | Capacity: 21%
Available capacity for additional work
┌──────────────┐
│ Task QA1     │
│ 15h remain   │
│ IN PROGRESS  │
└──────────────┘

🟢 Designer (GREEN - Light Load)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Remaining: 25h | Daily Required: 2.8 hrs/day | Capacity: 35%
Can take 10+ more hours of work
┌──────────────┐  ┌──────────────┐
│ Design A     │  │ Design B     │
│ 15h remain   │  │ 10h remain   │
│ IN PROGRESS  │  │ TO DO        │
└──────────────┘  └──────────────┘

SPRINT SUMMARY:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Sprint Capacity: 230h
Workload Distribution:
  🟢 GREEN: 3 team members (97h) - Healthy
  🟠 AMBER: 1 team member (65h) - Monitor
  🔴 RED: 1 team member (80h) - CRITICAL ACTION NEEDED
```

### 6.2 PowerBI Dashboard - Team Workload View

```
╔═══════════════════════════════════════════════════════════════════╗
║  SPRINT WORKLOAD ANALYSIS DASHBOARD                              ║
╠═══════════════════════════════════════════════════════════════════╣

┌─────────────────────────────────────────────────────────────────┐
│ TEAM CAPACITY GAUGE                                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Team Total: 230h remaining / 9 days = 25.6 hrs/day needed    │
│                                                                 │
│  Average per person (5 team members): 5.1 hrs/day ✅ Healthy   │
│                                                                 │
│  Individual Breakdown:                                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Developer A    ████░░░░░░  5.0 hrs/day  ✅ GREEN        │  │
│  │ Developer B    ███████░░░░ 7.2 hrs/day  ⚠️ AMBER        │  │
│  │ Developer C    █████████░░ 8.9 hrs/day  🔴 RED          │  │
│  │ QA Engineer    ██░░░░░░░░░ 1.7 hrs/day  ✅ GREEN        │  │
│  │ Designer       ███░░░░░░░░ 2.8 hrs/day  ✅ GREEN        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ WORKLOAD BY DAY (Burndown with Daily Velocity)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Ideal Burndown Line (8 hrs/day/person avg):                   │
│  Day 1 │ 230h ████████████████████                            │
│  Day 3 │ 190h ████████████████                                │
│  Day 5 │ 150h ████████████                                    │
│  Day 7 │ 110h ████████░                                       │
│  Day 9 │  70h █████░░░                                        │
│        │   0h                                                 │
│                                                                 │
│  Actual Progress:                                               │
│  ────  Dev A Progress (on track) ✅                            │
│  ━╱╱╱  Dev B Progress (behind) ⚠️                             │
│  ╱╱╱╱  Dev C Progress (falling behind) 🔴                     │
│  ─     QA Progress (ahead)                                    │
│  ──    Designer Progress (on pace)                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ OVERALLOCATION ALERTS                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ 🔴 CRITICAL: Developer C                                       │
│    ├─ 80h remaining / 9 days = 8.9 hrs/day                    │
│    ├─ Exceeds 8 hrs/day limit by 10%                          │
│    ├─ Recommended Action: Move 10-15h to another team member │
│    └─ At Risk: Sprint commitment may fail                     │
│                                                                 │
│ 🟠 WARNING: Developer B                                        │
│    ├─ 65h remaining / 9 days = 7.2 hrs/day                    │
│    ├─ At maximum sustainable capacity                          │
│    ├─ Recommended Action: Monitor daily progress              │
│    └─ Watch: Any delays will cascade                          │
│                                                                 │
│ ✅ AVAILABLE CAPACITY:                                         │
│    ├─ QA Engineer: Can take 10+ more hours                    │
│    ├─ Designer: Can take 8-10 more hours                      │
│    └─ Total Available: ~20 hours                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ REBALANCING RECOMMENDATIONS                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ Suggested Actions:                                              │
│ 1. Move 12h from Dev C → QA Engineer (if compatible tasks)     │
│ 2. Move 8h from Dev C → Designer (if design tasks available)   │
│ 3. Move 5h from Dev B → Dev A (if Dev A has capacity)          │
│                                                                 │
│ After Rebalancing:                                              │
│ • Dev C: 8.9 → 6.1 hrs/day (AMBER → GREEN)                   │
│ • Dev B: 7.2 → 6.5 hrs/day (AMBER → GREEN)                   │
│ • QA:    1.7 → 3.0 hrs/day (GREEN, better utilized)          │
│ • Designer: 2.8 → 3.5 hrs/day (GREEN, better utilized)       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Key Differences from JiraStructureBoard

### Comparison Matrix

| Feature | JiraStructureBoard | JiraSprintStructureBoard |
|---------|-------------------|----------------------|
| **Scope** | Portfolio-level | Sprint-level |
| **Hierarchy** | Epic → Feature → Story → Task | Story → Task → Subtask |
| **Primary View** | By Initiative | By Assignee |
| **Health Calculation** | Based on budget vs estimate | Based on work vs time available |
| **Time Unit** | Overall project timeline | Sprint duration |
| **Color Logic** | Over budget vs schedule | Daily velocity required |
| **Grouping** | By Epic/Feature | By Team Member |
| **Main KPI** | Budget variance | Team capacity utilization |
| **Use Case** | Long-term portfolio planning | Sprint execution & daily planning |
| **Alerts** | Over/under budget | Overallocation, underutilization |

---

## 8. Implementation Phases

### Phase 1: Foundation (Week 1)
- [ ] Set up Azure DevOps project
- [ ] Configure work item types (Story, Task, Subtask)
- [ ] Create custom fields (RemainingWork, DailyVelocityRequired, etc.)
- [ ] Document field definitions

### Phase 2: Automation (Week 2)
- [ ] Create Power Automate Workflow 1: Calculate Daily Velocity
- [ ] Create Power Automate Workflow 2: Update Workload Status
- [ ] Create Power Automate Workflow 3: Aggregate Assignee Capacity
- [ ] Test workflows with sample data

### Phase 3: Visualization (Week 3)
- [ ] Set up Kanban board (swimlanes by assignee)
- [ ] Create Power BI dashboard
- [ ] Configure burndown chart
- [ ] Set up workload heatmaps

### Phase 4: Deployment (Week 4)
- [ ] Create sample sprint with data
- [ ] Train team on new board
- [ ] Migrate existing sprint data
- [ ] Go live

---

## 9. Sample Data Structure

```json
{
  "sprint": {
    "name": "Sprint 1",
    "startDate": "2026-08-03",
    "endDate": "2026-08-17",
    "totalDays": 14,
    "currentDay": 5,
    "remainingDays": 9,
    "totalCapacity": 230,
    "items": [
      {
        "id": "TASK-101",
        "title": "API Authentication",
        "assignee": "Developer A",
        "originalEstimate": 40,
        "remainingWork": 15,
        "status": "IN PROGRESS",
        "dailyVelocityRequired": 1.67,
        "workloadStatus": "GREEN"
      },
      {
        "id": "TASK-102",
        "title": "Database Migration",
        "assignee": "Developer C",
        "originalEstimate": 100,
        "remainingWork": 80,
        "status": "IN PROGRESS",
        "dailyVelocityRequired": 8.89,
        "workloadStatus": "RED"
      }
    ]
  }
}
```

---

## 10. Success Metrics

### Quantitative
- [ ] 100% of sprint work items display workload status
- [ ] Color coding updates within 60 seconds of changes
- [ ] Team capacity alerts generated 24 hours before threshold
- [ ] Burndown chart accuracy: >95%
- [ ] Zero manual status updates needed

### Qualitative
- [ ] Team finds workload visualization helpful for planning
- [ ] Project manager can identify overallocation quickly
- [ ] Team feels better-informed about sprint health
- [ ] Reduced mid-sprint surprises/overruns

---

## 11. Reference: Jira Structure Board URL

**Source Board:** `https://agile.pros.com/secure/StructureBoard.jspa?s=350#`

This Azure DevOps implementation will provide equivalent or better capabilities with sprint-specific enhancements focused on team capacity and daily workload distribution.

---

---

## 12.5 Azure DevOps Board Implementation - Configurable Views

### Requirement: Match Jira Structure Board Flexibility

The Azure DevOps board must support the same dynamic filtering and grouping as the Jira board shown in the screenshot.

#### View Configuration Matrix (Azure DevOps Equivalent)

| Jira Grouping Option | Azure DevOps Implementation | Priority |
|----------------------|---------------------------|----------|
| By Assignee | Board swimlanes by Assigned To | 🔴 CRITICAL |
| By Epic | Custom board grouping by Epic link | 🔴 CRITICAL |
| By Release / Fix Version | Board grouping by Fix Version field | 🟠 HIGH |
| By Sprint | Sprint backlog view | 🟢 MEDIUM |
| By Skillset (UI/BE/QA/Design) | Custom field "Skill" with swimlanes | 🟠 HIGH |
| By Status | Native - column-based board | 🟢 MEDIUM |
| Group By Priority | Board grouping by Priority | 🟠 HIGH |
| Sub-tasks visibility | Toggle subtask display | 🟢 MEDIUM |

#### Filter Implementation Matrix (Azure DevOps)

| Jira Filter | Azure DevOps Implementation | Priority |
|------------|---------------------------|----------|
| Assigned to me | Query + board filter | 🟢 MEDIUM |
| Unclosed | Query status != Closed | 🟢 MEDIUM |
| Unresolved | Query status != Done | 🟢 MEDIUM |
| Release Version Filter | Dropdown filter by Fix Version | 🟠 HIGH |
| Team Filter | Query by Area Path (team) | 🟠 HIGH |
| Open Sprints | Query current iteration | 🟢 MEDIUM |
| Missing Estimates | Query where OriginalEstimate = empty | 🔴 CRITICAL |
| Missing Assignees | Query where AssignedTo = empty | 🔴 CRITICAL |
| Need Assignees | Query state = "Need Assignment" | 🟠 HIGH |
| In Testing | Query state = "Testing" | 🟢 MEDIUM |
| By Skillset (UI/BE/QA) | Query by custom Skill field | 🟠 HIGH |
| (For removal) Development | Query tag = "for-removal" | 🟢 MEDIUM |

#### Power BI Dashboard - Data Quality Reports

**NEW REQUIREMENT:** Dashboard must show data quality metrics:

```
📊 DATA QUALITY METRICS DASHBOARD

┌─────────────────────────────────────────────────────────┐
│ MISSING DATA ALERTS                                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 🔴 Items Without Estimates: 12                         │
│    └─ List: TASK-001, TASK-005, TASK-012, ...        │
│    └─ Action: Estimate before sprint planning         │
│                                                        │
│ 🔴 Items Without Assignee: 5                          │
│    └─ List: TASK-015, TASK-020, STORY-003, ...       │
│    └─ Action: Assign team member or remove from sprint│
│                                                        │
│ 🟠 Items Without Release Date: 8                      │
│    └─ Action: Set Fix Version for tracking            │
│                                                        │
│ 🟠 Estimates Variance > 25%: 3 items                  │
│    └─ TASK-025: Est=40h, Spent=52h (130% of estimate)│
│                                                        │
│ ✅ Data Completeness: 94% (234/249 items complete)   │
│                                                        │
└─────────────────────────────────────────────────────────┘
```

#### Board View Examples (Azure DevOps)

**View 1: By Assignee (Swimlanes)**
```
Kanban Board: Sprint 1
Swimlanes: By Assigned To

🟢 Adriana Oliviera
   ├─ TASK-101 [In Progress] 40h/56h ✅ Green
   ├─ TASK-102 [To Do] 20h ✅ Green
   └─ TASK-103 [Review] 15h ✅ Green

🟠 Alex Velasco
   ├─ TASK-201 [In Progress] 45h/65h ⚠️ Amber
   ├─ TASK-202 [To Do] 20h ⚠️ Amber
   └─ TASK-203 [To Do] 25h ⚠️ Amber

🔴 Alvaro Huanca
   ├─ TASK-301 [In Progress] 50h/80h 🔴 Red
   ├─ TASK-302 [To Do] 30h 🔴 Red
   └─ TASK-303 [To Do] 25h 🔴 Red
```

**View 2: By Epic (Hierarchical)**
```
Backlog: By Epic

▼ Epic: Core Platform (OND-40682)
  ├─ Story: Auth System (OND-44379)
  │  └─ Task: Login Screen [Est: 40h, Remaining: 15h] ✅
  └─ Story: DB Migration (OND-41777)
     └─ Task: Schema Setup [Est: 80h, Remaining: 56h] ⚠️

▼ Epic: API Gateway (OND-40683)
  ├─ Story: Rate Limiting (OND-40670)
  │  └─ Task: Throttle Logic [Est: 40h, Remaining: 24h] 🔴
  └─ Story: Cache Layer (OND-39474)
     └─ Task: Redis Setup [Est: 60h, Remaining: 45h] ⚠️
```

**View 3: Missing Data Report**
```
Backlog: Data Quality Filter

Showing 12 Items Without Estimates
────────────────────────────────

🔴 TASK-001 | Auth Integration | Assigned: Dev A | Est: MISSING ⚠️
🔴 TASK-005 | API Logging | Assigned: Dev C | Est: MISSING ⚠️
🔴 TASK-012 | Error Handling | Unassigned | Est: MISSING ⚠️
...

Showing 5 Items Without Assignee
────────────────────────────────

🔴 TASK-015 | Performance Tuning | Est: 30h | Assigned: NONE ⚠️
🔴 TASK-020 | Unit Tests | Est: 20h | Assigned: NONE ⚠️
🔴 STORY-003 | Security Audit | Est: 40h | Assigned: NONE ⚠️
...
```

#### Technical Implementation

**Azure DevOps Board Query Language (WIQL) Examples:**

```sql
-- Missing Estimates
[System.WorkItemType] IN ('Task', 'User Story')
AND [Custom.OriginalEstimate] IS EMPTY
AND [System.IterationPath] = @CurrentIteration

-- Missing Assignees
[System.WorkItemType] IN ('Task', 'User Story')
AND [System.AssignedTo] IS EMPTY
AND [System.IterationPath] = @CurrentIteration

-- By Skillset (UI Tasks)
[System.WorkItemType] = 'Task'
AND [Custom.SkillType] = 'Frontend'
AND [System.IterationPath] = @CurrentIteration

-- Overallocated Assignees
[System.AssignedTo] = @Me
AND [Custom.DailyVelocityRequired] > 8.0
AND [System.IterationPath] = @CurrentIteration
```

---

## 13. Dependencies on JiraStructureBoard

This project will **reuse and extend** the following from JiraStructureBoard:

```
✓ Generic hierarchy setup patterns
✓ Custom field configuration templates
✓ Power Automate workflow structure
✓ Power BI dashboard patterns
✓ Field naming conventions
✓ Documentation templates
✓ Setup and deployment processes
```

**New Components Specific to JiraSprintStructureBoard:**

```
+ Sprint-specific field calculations
+ Assignee-based swimlanes
+ Daily velocity calculations
+ Team capacity visualizations
+ Overallocation alerts
+ Sprint burndown enhancements
```

---

## 14. Deliverables

By project completion:

1. ✅ **Azure DevOps Project** - Fully configured and ready to use
2. ✅ **Configuration Files** - All setup JSON/templates
3. ✅ **Power Automate Workflows** - All 4 workflows operational
4. ✅ **Power BI Dashboard** - Team workload analysis
5. ✅ **Documentation** - Complete setup and usage guide
6. ✅ **Team Training** - Sessions for all users
7. ✅ **Sample Sprint** - Example with data loaded

---

## 15. Success Statement

**When this project is complete:**

> Team members will have real-time visibility into sprint workload distribution, with automatic alerts when anyone becomes overallocated. The board will replace manual capacity planning spreadsheets and provide daily burndown tracking with predictive completion indicators.

---

**Approvals Required:**
- [ ] Project Manager
- [ ] Team Lead
- [ ] Azure DevOps Admin
- [ ] Stakeholder Sign-off

---

**Document Version:** 1.0  
**Last Updated:** August 3, 2026  
**Next Review:** Upon project completion
