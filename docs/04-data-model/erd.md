# Entity Relationship Diagram (ERD)

## 1. Overview

This document defines the complete logical Entity Relationship Diagram for the **ProjectPulse – Enterprise Portfolio Analytics** solution.

The model is designed to support enterprise-level portfolio, project, delivery, financial, resource, risk, issue, and change management analytics.

The design follows these principles:

- Clear separation between dimensions and facts.
- Explicit grain for every fact table.
- Conformed dimensions shared across business processes.
- Support for multiple source systems.
- Historical snapshot analysis.
- Role-playing dimensions.
- Surrogate keys for analytical relationships.
- Retention of source/business identifiers for traceability.
- Flexible portfolio and organizational hierarchies.
- Compatibility with a future Power BI star schema.

The model consists of the following major domains:

1. Organization & Portfolio Management
2. Project Management
3. Delivery & Work Management
4. Schedule & Milestones
5. Financial Management
6. Resource & Capacity Management
7. Risk Management
8. Issue Management
9. Change Management
10. Historical Project Analysis
11. Source System Traceability

---

# 2. High-Level ERD

```mermaid
erDiagram

    DIM_ORGANIZATION ||--o{ DIM_BUSINESS_UNIT : contains
    DIM_BUSINESS_UNIT ||--o{ DIM_PORTFOLIO : owns
    DIM_PORTFOLIO ||--o{ DIM_PROGRAM : contains
    DIM_PROGRAM ||--o{ DIM_PROJECT : groups

    DIM_PROJECT_TYPE ||--o{ DIM_PROJECT : classifies
    DIM_STATUS ||--o{ DIM_PROJECT : current_status
    DIM_PRIORITY ||--o{ DIM_PROJECT : priority
    DIM_RESOURCE ||--o{ DIM_PROJECT : manages
    DIM_SOURCE_SYSTEM ||--o{ DIM_PROJECT : sourced_from

    DIM_PROJECT ||--o{ FACT_PROJECT_SNAPSHOT : has
    DIM_PROJECT ||--o{ FACT_WORK_ITEM : contains
    DIM_PROJECT ||--o{ FACT_MILESTONE : has
    DIM_PROJECT ||--o{ FACT_FINANCIAL_TRANSACTION : has
    DIM_PROJECT ||--o{ FACT_RESOURCE_ASSIGNMENT : uses
    DIM_PROJECT ||--o{ FACT_RISK : has
    DIM_PROJECT ||--o{ FACT_ISSUE : has
    DIM_PROJECT ||--o{ FACT_CHANGE_REQUEST : has
    DIM_PROJECT ||--o{ FACT_PROJECT_BASELINE : has

    DIM_RESOURCE ||--o{ FACT_WORK_ITEM : assigned_to
    DIM_RESOURCE ||--o{ FACT_RESOURCE_ASSIGNMENT : assigned
    DIM_RESOURCE ||--o{ FACT_RESOURCE_CAPACITY_SNAPSHOT : capacity_for
    DIM_RESOURCE ||--o{ FACT_RISK : owns
    DIM_RESOURCE ||--o{ FACT_ISSUE : owns
    DIM_RESOURCE ||--o{ FACT_CHANGE_REQUEST : owns

    DIM_TEAM ||--o{ DIM_RESOURCE : contains
    DIM_ROLE ||--o{ DIM_RESOURCE : has
    DIM_DEPARTMENT ||--o{ DIM_RESOURCE : belongs_to

    DIM_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : project_status
    DIM_STATUS ||--o{ FACT_WORK_ITEM : work_item_status
    DIM_STATUS ||--o{ FACT_MILESTONE : milestone_status
    DIM_STATUS ||--o{ FACT_RISK : risk_status
    DIM_STATUS ||--o{ FACT_ISSUE : issue_status
    DIM_STATUS ||--o{ FACT_CHANGE_REQUEST : change_status

    DIM_PRIORITY ||--o{ FACT_WORK_ITEM : priority
    DIM_PRIORITY ||--o{ FACT_RISK : priority
    DIM_PRIORITY ||--o{ FACT_ISSUE : priority
    DIM_PRIORITY ||--o{ FACT_CHANGE_REQUEST : priority

    DIM_WORK_ITEM_TYPE ||--o{ FACT_WORK_ITEM : type

    DIM_COST_CATEGORY ||--o{ FACT_FINANCIAL_TRANSACTION : category
    DIM_FINANCIAL_TYPE ||--o{ FACT_FINANCIAL_TRANSACTION : type

    DIM_RISK_CATEGORY ||--o{ FACT_RISK : category
    DIM_ISSUE_CATEGORY ||--o{ FACT_ISSUE : category

    DIM_HEALTH_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : overall_health
    DIM_HEALTH_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : schedule_health
    DIM_HEALTH_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : financial_health
    DIM_HEALTH_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : delivery_health
    DIM_HEALTH_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : resource_health
    DIM_HEALTH_STATUS ||--o{ FACT_PROJECT_SNAPSHOT : risk_health

    DIM_SOURCE_SYSTEM ||--o{ FACT_PROJECT_SNAPSHOT : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_WORK_ITEM : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_MILESTONE : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_FINANCIAL_TRANSACTION : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_RESOURCE_ASSIGNMENT : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_RESOURCE_CAPACITY_SNAPSHOT : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_RISK : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_ISSUE : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_CHANGE_REQUEST : sourced_from
    DIM_SOURCE_SYSTEM ||--o{ FACT_PROJECT_BASELINE : sourced_from

    FACT_WORK_ITEM ||--o{ FACT_WORK_ITEM : parent_of

    DIM_DATE ||--o{ FACT_PROJECT_SNAPSHOT : snapshot_date
    DIM_DATE ||--o{ FACT_WORK_ITEM : created_date
    DIM_DATE ||--o{ FACT_MILESTONE : planned_date
    DIM_DATE ||--o{ FACT_FINANCIAL_TRANSACTION : transaction_date
    DIM_DATE ||--o{ FACT_RESOURCE_CAPACITY_SNAPSHOT : snapshot_date
    DIM_DATE ||--o{ FACT_RISK : identified_date
    DIM_DATE ||--o{ FACT_ISSUE : created_date
    DIM_DATE ||--o{ FACT_CHANGE_REQUEST : request_date
    DIM_DATE ||--o{ FACT_PROJECT_BASELINE : baseline_date
```

---

# 3. Organization and Portfolio Entities

## DIM_ORGANIZATION

**Purpose:** Represents the highest organizational level.

**Grain:**

> One row represents one organization.

```text
PK  OrganizationKey
    OrganizationID
    OrganizationName
    OrganizationCode
    OrganizationType
    IsActive
```

---

## DIM_BUSINESS_UNIT

**Purpose:** Represents a business area within an organization.

**Grain:**

> One row represents one business unit.

```text
PK  BusinessUnitKey
FK  OrganizationKey

    BusinessUnitID
    BusinessUnitName
    BusinessUnitCode
    IsActive
```

---

## DIM_PORTFOLIO

**Purpose:** Groups related programs and projects.

**Grain:**

> One row represents one portfolio.

```text
PK  PortfolioKey
FK  BusinessUnitKey

    PortfolioID
    PortfolioName
    PortfolioDescription
    StrategicObjective
    IsActive
```

---

## DIM_PROGRAM

**Purpose:** Represents a group of related projects.

**Grain:**

> One row represents one program.

```text
PK  ProgramKey
FK  PortfolioKey

    ProgramID
    ProgramName
    ProgramDescription
    ProgramManagerResourceKey
    IsActive
```

> Note: A project may belong directly to a portfolio without belonging to a program. Therefore, `ProgramKey` in `DimProject` can be nullable.

---

# 4. Project Entities

## DIM_PROJECT

**Purpose:** Stores the master definition of a project.

**Grain:**

> One row represents one project.

```text
PK  ProjectKey

FK  OrganizationKey
FK  BusinessUnitKey
FK  PortfolioKey
FK  ProgramKey
FK  ProjectTypeKey
FK  ProjectStatusKey
FK  PriorityKey
FK  ProjectManagerResourceKey
FK  SourceSystemKey

    ProjectID
    ProjectCode
    ProjectName
    ProjectDescription

    PlannedStartDate
    PlannedEndDate

    ActualStartDate
    ActualEndDate

    ProjectCreatedDate

    IsActive
```

### Important Rule

`DimProject` contains relatively stable project attributes.

The following should **not** be stored as changing analytical measures in this table:

- Current progress percentage
- Budget variance
- Actual cost
- Current risk count
- Historical health

These belong in fact tables.

---

## DIM_PROJECT_TYPE

**Purpose:** Classifies projects.

**Grain:**

> One row represents one project type.

Example values:

```text
Software Development
Data & Analytics
Data Engineering
Cloud & Infrastructure
Business Applications
System Integration
Migration
Digital Transformation
Internal Initiative
```

Structure:

```text
PK  ProjectTypeKey

    ProjectTypeCode
    ProjectTypeName
    ProjectCategory
    IsActive
```

---

# 5. Shared Dimensions

## DIM_DATE

**Purpose:** Supports time intelligence across all business processes.

**Grain:**

> One row represents one calendar date.

```text
PK  DateKey

    Date
    Day
    DayName
    WeekNumber

    MonthNumber
    MonthName

    QuarterNumber
    QuarterName

    Year

    YearMonth
    YearQuarter

    IsWeekend
    IsWorkingDay
```

This is a role-playing dimension.

---

## DIM_STATUS

**Purpose:** Stores standardized statuses across different business domains.

**Grain:**

> One row represents one status within one business domain.

```text
PK  StatusKey

    StatusCode
    StatusName
    BusinessDomain

    StatusCategory

    IsTerminalStatus
    IsActiveStatus

    SortOrder
```

Example:

| StatusName | BusinessDomain |
|---|---|
| In Progress | Project |
| In Progress | WorkItem |
| Open | Risk |
| Open | Issue |
| Approved | ChangeRequest |

---

## DIM_PRIORITY

```text
PK  PriorityKey

    PriorityCode
    PriorityName
    PriorityLevel
    SortOrder
```

Example:

```text
Low
Medium
High
Critical
```

---

## DIM_HEALTH_STATUS

```text
PK  HealthStatusKey

    HealthStatusCode
    HealthStatusName
    HealthScore

    SortOrder
```

Example:

| Status | Score |
|---|---:|
| Green | 1 |
| Amber | 2 |
| Red | 3 |
| Unknown | 0 |

---

## DIM_SOURCE_SYSTEM

```text
PK  SourceSystemKey

    SourceSystemCode
    SourceSystemName
    SourceSystemType

    IsActive
```

Example:

```text
Azure DevOps
Jira
Microsoft Project
Excel
SQL Server
SharePoint
Synthetic
```

---

# 6. Resource and Organization Entities

## DIM_DEPARTMENT

```text
PK  DepartmentKey

    DepartmentID
    DepartmentName
    DepartmentCode

    IsActive
```

---

## DIM_TEAM

```text
PK  TeamKey
FK  DepartmentKey

    TeamID
    TeamName
    TeamCode

    IsActive
```

---

## DIM_ROLE

```text
PK  RoleKey

    RoleCode
    RoleName
    RoleCategory

    IsActive
```

---

## DIM_RESOURCE

**Grain:**

> One row represents one resource.

```text
PK  ResourceKey

FK  DepartmentKey
FK  TeamKey
FK  RoleKey
FK  ManagerResourceKey

    ResourceID
    ResourceName

    ResourceType
    EmploymentType

    CapacityHoursPerWeek

    IsActive
```

`ManagerResourceKey` is a self-referencing foreign key.

```text
Resource
    │
    └── Manager
```

---

# 7. Delivery and Work Management

## DIM_WORK_ITEM_TYPE

```text
PK  WorkItemTypeKey

    WorkItemTypeCode
    WorkItemTypeName
    WorkItemCategory

    HierarchyLevel

    IsActive
```

Example:

```text
Epic
Feature
Story
Task
Defect
Bug
```

---

## FACT_WORK_ITEM

**Grain:**

> One row represents one work item.

```text
PK  WorkItemKey

FK  ProjectKey
FK  ParentWorkItemKey

FK  WorkItemTypeKey
FK  StatusKey
FK  PriorityKey

FK  AssignedResourceKey

FK  CreatedDateKey
FK  StartedDateKey
FK  DueDateKey
FK  CompletedDateKey

FK  SourceSystemKey

    SourceWorkItemID
    WorkItemTitle
    WorkItemDescription

    OriginalEstimateHours
    CompletedWorkHours
    RemainingWorkHours

    LeadTimeDays
    CycleTimeDays

    IsBlocked
    IsOverdue
```

### Work Item Hierarchy

```text
Epic
 │
 └── Feature
       │
       └── Story
             │
             └── Task
```

`ParentWorkItemKey` creates a self-referencing hierarchy.

---

# 8. Schedule and Milestones

## FACT_MILESTONE

**Grain:**

> One row represents one milestone for one project.

```text
PK  MilestoneKey

FK  ProjectKey
FK  StatusKey

FK  PlannedDateKey
FK  ActualDateKey

FK  SourceSystemKey

    SourceMilestoneID
    MilestoneName

    DelayDays

    IsDelayed
    IsCompleted
```

---

# 9. Financial Management

## DIM_COST_CATEGORY

```text
PK  CostCategoryKey

    CostCategoryCode
    CostCategoryName
    CostCategoryGroup

    IsActive
```

Examples:

```text
Labor
Infrastructure
Licensing
Consulting
Training
Hardware
Software
Other
```

---

## DIM_FINANCIAL_TYPE

```text
PK  FinancialTypeKey

    FinancialTypeCode
    FinancialTypeName

    SortOrder
```

Values:

```text
Budget
Actual
Forecast
Committed
```

---

## FACT_FINANCIAL_TRANSACTION

**Grain:**

> One row represents one financial amount for a project, cost category, financial type, and accounting date.

```text
PK  FinancialTransactionKey

FK  ProjectKey

FK  DateKey
FK  CostCategoryKey
FK  FinancialTypeKey

FK  SourceSystemKey

    SourceTransactionID

    Amount
    CurrencyCode

    Description
```

---

# 10. Resource Management

## FACT_RESOURCE_ASSIGNMENT

**Grain:**

> One row represents one resource assigned to one project for one assignment period.

```text
PK  ResourceAssignmentKey

FK  ProjectKey
FK  ResourceKey
FK  RoleKey

FK  AssignmentStartDateKey
FK  AssignmentEndDateKey

FK  SourceSystemKey

    SourceAssignmentID

    AllocationPercentage

    PlannedHours
    ActualHours
```

---

## FACT_RESOURCE_CAPACITY_SNAPSHOT

**Grain:**

> One row represents one resource's capacity and utilization for one snapshot date.

```text
PK  ResourceCapacitySnapshotKey

FK  ResourceKey
FK  SnapshotDateKey

FK  SourceSystemKey

    CapacityHours
    AssignedHours
    AvailableHours

    UtilizationPercentage
```

---

# 11. Risk Management

## DIM_RISK_CATEGORY

```text
PK  RiskCategoryKey

    RiskCategoryCode
    RiskCategoryName

    IsActive
```

Examples:

```text
Technical
Financial
Resource
Vendor
Security
Schedule
Operational
Dependency
```

---

## FACT_RISK

**Grain:**

> One row represents one identified project risk.

```text
PK  RiskKey

FK  ProjectKey
FK  RiskCategoryKey
FK  StatusKey
FK  PriorityKey

FK  OwnerResourceKey

FK  IdentifiedDateKey
FK  TargetResolutionDateKey
FK  ClosedDateKey

FK  SourceSystemKey

    SourceRiskID
    RiskTitle
    RiskDescription

    ProbabilityScore
    ImpactScore

    RiskExposureScore

    FinancialImpactAmount

    IsOverdue
```

Recommended calculation:

```text
RiskExposureScore =
ProbabilityScore × ImpactScore
```

---

# 12. Issue Management

## DIM_ISSUE_CATEGORY

```text
PK  IssueCategoryKey

    IssueCategoryCode
    IssueCategoryName

    IsActive
```

Examples:

```text
Technical
Resource
Dependency
Schedule
Data
Integration
Vendor
Business
```

---

## FACT_ISSUE

**Grain:**

> One row represents one identified project issue.

```text
PK  IssueKey

FK  ProjectKey
FK  IssueCategoryKey
FK  StatusKey
FK  PriorityKey

FK  OwnerResourceKey

FK  CreatedDateKey
FK  TargetResolutionDateKey
FK  ResolvedDateKey

FK  SourceSystemKey

    SourceIssueID
    IssueTitle
    IssueDescription

    ResolutionDays

    FinancialImpactAmount

    IsOverdue
```

---

# 13. Change Management

## FACT_CHANGE_REQUEST

**Grain:**

> One row represents one change request for one project.

```text
PK  ChangeRequestKey

FK  ProjectKey
FK  StatusKey
FK  PriorityKey

FK  RequestedByResourceKey
FK  OwnerResourceKey

FK  RequestDateKey
FK  DecisionDateKey
FK  ImplementationDateKey

FK  SourceSystemKey

    SourceChangeRequestID
    ChangeRequestTitle
    ChangeRequestDescription

    CostImpactAmount
    ScheduleImpactDays

    IsApproved
    IsRejected
```

---

# 14. Historical Project Analysis

## FACT_PROJECT_SNAPSHOT

**Grain:**

> One row represents one project at one snapshot date.

```text
PK  ProjectSnapshotKey

FK  ProjectKey
FK  SnapshotDateKey

FK  ProjectStatusKey

FK  OverallHealthStatusKey
FK  ScheduleHealthStatusKey
FK  FinancialHealthStatusKey
FK  DeliveryHealthStatusKey
FK  ResourceHealthStatusKey
FK  RiskHealthStatusKey

FK  SourceSystemKey

    ProgressPercentage
    PlannedProgressPercentage

    ScheduleVarianceDays

    BudgetAmountSnapshot
    ActualCostSnapshot
    ForecastCostSnapshot

    OpenRiskCount
    OpenIssueCount

    ResourceUtilizationPercentage

    OverallHealthScore
```

This is the main table used for:

- Project health trends.
- Progress trends.
- Budget trends.
- Portfolio health history.
- Schedule performance history.

---

# 15. Project Baselines

## FACT_PROJECT_BASELINE

**Grain:**

> One row represents one baseline version for one project.

```text
PK  ProjectBaselineKey

FK  ProjectKey
FK  BaselineDateKey

FK  SourceSystemKey

    BaselineVersion

    BaselineBudgetAmount

    BaselinePlannedStartDate
    BaselinePlannedEndDate

    BaselineDurationDays

    IsCurrentBaseline
```

This allows comparison between:

```text
Original Baseline
        vs
Current Baseline
        vs
Actual Performance
```

---

# 16. Detailed Relationship Matrix

## Project Relationships

```text
DimOrganization
        1
        │
        └──────< DimBusinessUnit

DimBusinessUnit
        1
        │
        └──────< DimPortfolio

DimPortfolio
        1
        │
        └──────< DimProgram

DimProgram
        0..1
        │
        └──────< DimProject

DimProject
        1
        │
        ├──────< FactProjectSnapshot
        │
        ├──────< FactWorkItem
        │
        ├──────< FactMilestone
        │
        ├──────< FactFinancialTransaction
        │
        ├──────< FactResourceAssignment
        │
        ├──────< FactRisk
        │
        ├──────< FactIssue
        │
        ├──────< FactChangeRequest
        │
        └──────< FactProjectBaseline
```

---

## Resource Relationships

```text
DimDepartment
       1
       │
       └──────< DimTeam

DimDepartment
       1
       │
       └──────< DimResource

DimTeam
       1
       │
       └──────< DimResource

DimRole
       1
       │
       └──────< DimResource


DimResource
       │
       ├──────< FactWorkItem
       │
       ├──────< FactResourceAssignment
       │
       ├──────< FactResourceCapacitySnapshot
       │
       ├──────< FactRisk
       │
       ├──────< FactIssue
       │
       └──────< FactChangeRequest
```

---

# 17. Role-Playing Relationships

Several dimensions are used multiple times in the same fact table.

## DimDate

Example:

```text
FactWorkItem

CreatedDateKey
StartedDateKey
DueDateKey
CompletedDateKey

        │
        ▼

DimDate
```

Other examples:

```text
FactRisk

IdentifiedDateKey
TargetResolutionDateKey
ClosedDateKey
```

```text
FactChangeRequest

RequestDateKey
DecisionDateKey
ImplementationDateKey
```

In the Power BI semantic model, one relationship may be active while the others remain inactive and are activated using:

```DAX
USERELATIONSHIP()
```

when required.

---

## DimResource

Example:

```text
FactChangeRequest

RequestedByResourceKey
OwnerResourceKey
```

Both keys reference `DimResource`.

Similarly:

```text
DimProject
    ProjectManagerResourceKey

FactRisk
    OwnerResourceKey

FactIssue
    OwnerResourceKey
```

These are role-playing relationships.

---

## DimHealthStatus

`FactProjectSnapshot` contains multiple health roles:

```text
OverallHealthStatusKey
ScheduleHealthStatusKey
FinancialHealthStatusKey
DeliveryHealthStatusKey
ResourceHealthStatusKey
RiskHealthStatusKey
```

All reference:

```text
DimHealthStatus
```

---

# 18. Logical Model Diagram

The complete analytical model can be summarized as:

```text
                            DIM_DATE
                               │
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼

      FACT_PROJECT        FACT_WORK        FACT_FINANCIAL
       SNAPSHOT             ITEM             TRANSACTION

              │                │                │
              └────────────────┼────────────────┘
                               │
                               ▼

                           DIM_PROJECT

                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
            ▼                  ▼                  ▼

      FACT_MILESTONE       FACT_RISK        FACT_ISSUE

            │                  │                  │
            └──────────────────┼──────────────────┘
                               │
                               ▼

                        DIM_PORTFOLIO
                               │
                               ▼
                         DIM_BUSINESS_UNIT
                               │
                               ▼
                         DIM_ORGANIZATION


              DIM_RESOURCE
                   │
        ┌──────────┼─────────────┐
        │          │             │
        ▼          ▼             ▼

    ASSIGNMENT   CAPACITY     OWNERSHIP
      FACT         FACT       (Risk/Issue)
```

---

# 19. Cardinality Rules

The following relationship rules should be applied.

| Parent Table | Child Table | Cardinality |
|---|---|---|
| DimOrganization | DimBusinessUnit | 1 : Many |
| DimBusinessUnit | DimPortfolio | 1 : Many |
| DimPortfolio | DimProgram | 1 : Many |
| DimProgram | DimProject | 1 : Many |
| DimProject | All project facts | 1 : Many |
| DimResource | FactWorkItem | 1 : Many |
| DimResource | FactResourceAssignment | 1 : Many |
| DimResource | FactRisk | 1 : Many |
| DimResource | FactIssue | 1 : Many |
| DimResource | FactChangeRequest | 1 : Many |
| DimDate | Facts | 1 : Many |
| DimStatus | Applicable Facts | 1 : Many |
| DimPriority | Applicable Facts | 1 : Many |
| DimSourceSystem | Facts | 1 : Many |

All analytical relationships should normally use:

```text
Single Direction Filtering

Dimension
     ↓
Fact
```

Bidirectional filtering should be avoided unless there is a clear business requirement.

---

# 20. Bridge Tables

The initial model does not require bridge tables for the basic prototype.

However, the following future scenarios may require them.

## Project Multiple Owners

If one project can have multiple managers or sponsors:

```text
BridgeProjectResource

ProjectKey
ResourceKey
ProjectRoleKey
StartDateKey
EndDateKey
```

---

## Resource Multiple Skills

```text
BridgeResourceSkill

ResourceKey
SkillKey
SkillLevel
```

---

## Project Multiple Strategic Objectives

```text
BridgeProjectObjective

ProjectKey
StrategicObjectiveKey
WeightPercentage
```

These bridge tables are intentionally excluded from the initial implementation until the business data requires them.

---

# 21. Recommended Initial Implementation Scope

Although the complete model supports multiple domains, the first implementation should be divided into phases.

## Phase 1 — Core Portfolio Model

```text
DimDate
DimProject
DimPortfolio
DimProgram
DimOrganization

FactProjectSnapshot
FactMilestone
FactFinancialTransaction
FactRisk
FactIssue
```

## Phase 2 — Delivery Analytics

```text
DimResource
DimWorkItemType
DimStatus
DimPriority

FactWorkItem
FactResourceAssignment
FactResourceCapacitySnapshot
```

## Phase 3 — Advanced Governance

```text
FactChangeRequest
FactProjectBaseline

Configuration Tables
Mapping Tables
Advanced Health Logic
```

This phased approach allows us to start building reports while continuing to expand the enterprise model.

---

# 22. ERD Design Decisions

The following decisions are approved for the ProjectPulse logical model.

| Area | Decision |
|---|---|
| Modeling Approach | Dimensional / Star Schema |
| Fact Granularity | Defined explicitly per business process |
| Project History | Snapshot-based |
| Financial Modeling | Transaction-based |
| Resource Capacity | Snapshot-based |
| Project Planning | Baseline versioning |
| Source Traceability | `DimSourceSystem` + Source IDs |
| Date Handling | Role-playing `DimDate` |
| Resource Roles | Role-playing `DimResource` |
| Health Tracking | Dedicated `DimHealthStatus` |
| Status Standardization | Domain-aware `DimStatus` |
| Relationships | Primarily 1-to-Many |
| Filter Direction | Single direction |
| Future Many-to-Many | Bridge tables when required |

---

# 23. Final Table Inventory

## Dimensions

```text
DimDate
DimOrganization
DimBusinessUnit
DimPortfolio
DimProgram
DimProject
DimProjectType

DimDepartment
DimTeam
DimRole
DimResource

DimStatus
DimPriority
DimHealthStatus

DimWorkItemType

DimCostCategory
DimFinancialType

DimRiskCategory
DimIssueCategory

DimSourceSystem
```

## Facts

```text
FactProjectSnapshot
FactWorkItem
FactMilestone
FactFinancialTransaction

FactResourceAssignment
FactResourceCapacitySnapshot

FactRisk
FactIssue
FactChangeRequest

FactProjectBaseline
```

## Future Bridges

```text
BridgeProjectResource
BridgeResourceSkill
BridgeProjectObjective
```

---

# 24. Next Step

With the logical ERD completed, the next step is to create the **Data Dictionary**.

The data dictionary will define every table and column in detail, including:

- Column name
- Data type
- Primary/foreign key classification
- Nullable rule
- Business definition
- Source mapping
- Example value
- Transformation rules

The next document will be:

```text
docs/04-data-model/data-dictionary.md
```

Before creating the full data dictionary, we should first finalize the **physical table design and exact column list**, because the data dictionary should become the authoritative reference for the ProjectPulse model.