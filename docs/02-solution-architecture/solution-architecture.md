# Solution Architecture

## 1. Overview

ProjectPulse – Enterprise Portfolio & Delivery Analytics is designed as a layered analytics solution that consolidates project-related data from multiple source systems into a centralized and standardized analytical model.

The architecture separates source-specific structures from the reporting and analytics layer.

This separation is important because different project teams may use different systems and different terminology.

For example:

- Software development teams may use Azure DevOps.
- Other teams may use Jira.
- Project managers may maintain schedules using Microsoft Project.
- Financial information may exist in SQL Server or Excel.
- Resource information may exist in HR or internal systems.
- Risks and issues may be maintained in spreadsheets or project management tools.

Instead of designing Power BI reports directly against each source system, ProjectPulse introduces a standardized canonical layer.

The high-level architecture is:

```text
┌──────────────────────────────────────────────────────────────┐
│                        SOURCE SYSTEMS                        │
│                                                              │
│  Azure DevOps │ Jira │ MS Project │ SQL │ Excel │ SharePoint │
│                                                              │
└─────────────────────────────┬────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                    RAW / STAGING LAYER                       │
│                                                              │
│  • Preserve source structure                                 │
│  • Capture source metadata                                   │
│  • Track source system                                       │
│  • Perform minimal transformation                            │
│                                                              │
└─────────────────────────────┬────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│               STANDARDIZATION & MAPPING LAYER                │
│                                                              │
│  • Standardize statuses                                      │
│  • Standardize work item types                               │
│  • Standardize project types                                 │
│  • Standardize priorities                                    │
│  • Apply business mappings                                   │
│  • Apply data quality rules                                  │
│                                                              │
└─────────────────────────────┬────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                  CANONICAL DATA MODEL                        │
│                                                              │
│ Portfolio │ Program │ Project │ Work Items │ Milestones      │
│ Resources │ Financials │ Risks │ Issues │ Change Requests    │
│ Snapshots                                                    │
│                                                              │
└─────────────────────────────┬────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                   POWER BI SEMANTIC MODEL                    │
│                                                              │
│  • Star Schema                                               │
│  • Relationships                                             │
│  • Measures                                                  │
│  • KPI Framework                                             │
│  • Health Calculations                                       │
│  • Field Parameters                                          │
│  • Security (Future)                                         │
│                                                              │
└─────────────────────────────┬────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                    REPORTING & ANALYTICS                     │
│                                                              │
│ Executive │ PMO │ Project │ Delivery │ Financial             │
│ Resources │ Risks & Issues │ Change Management               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
````

---

# 2. Architecture Principles

The ProjectPulse architecture is based on the following principles.

## 2.1 Source Independence

The Power BI semantic model should not depend directly on the terminology or structure of a specific source system.

For example:

| Source System | Source Status | Standard Status |
| ------------- | ------------- | --------------- |
| Azure DevOps  | New           | Not Started     |
| Azure DevOps  | Active        | In Progress     |
| Azure DevOps  | Closed        | Completed       |
| Jira          | To Do         | Not Started     |
| Jira          | In Progress   | In Progress     |
| Jira          | Done          | Completed       |

The reporting layer should use the standardized value:

```text
Not Started
In Progress
Completed
Blocked
Cancelled
On Hold
```

This allows the same report and KPI logic to work regardless of the original source.

---

## 2.2 Separation of Layers

Each architectural layer has a specific responsibility.

```text
Source Layer
     │
     ▼
Data Acquisition
     │
     ▼
Raw / Staging
     │
     ▼
Standardization
     │
     ▼
Canonical Model
     │
     ▼
Semantic Model
     │
     ▼
Reports
```

The goal is to avoid mixing source transformation logic, business logic, and reporting logic inside a single Power BI report.

---

## 2.3 Canonical Data Model

The canonical model represents the standard business structure used by ProjectPulse.

Regardless of the original source, the data should eventually be represented using common entities.

Examples include:

```text
Portfolio
Program
Project
Work Item
Milestone
Resource
Financial Transaction
Risk
Issue
Change Request
```

The canonical model acts as the contract between the data integration layer and the Power BI semantic model.

---

## 2.4 Reusability

The architecture should allow the same data model and reporting components to be reused.

Reusable components include:

* Data mappings
* Standard dimensions
* DAX measures
* KPI definitions
* Health calculations
* Report layouts
* Navigation components
* Tooltip pages
* Drill-through pages
* Power BI theme

---

## 2.5 Scalability

The architecture should support future growth in:

* Number of projects.
* Number of portfolios.
* Number of programs.
* Number of work items.
* Number of resources.
* Historical records.
* Source systems.
* Reports and dashboards.

The initial prototype will use sample and generated data, but the architecture should remain suitable for future enterprise data integration.

---

# 3. Source Systems Layer

The source systems layer represents the systems where project-related data originates.

The initial architecture supports the following source categories.

## 3.1 Project and Work Management Systems

Potential sources:

* Azure DevOps
* Jira
* Other work management systems

Typical entities:

```text
Projects
Epics
Features
User Stories
Tasks
Bugs
Work Item Status
Work Item Priority
Assignments
Effort
Remaining Work
```

---

## 3.2 Project Planning and Scheduling Systems

Potential sources:

* Microsoft Project
* Excel
* Internal planning systems

Typical entities:

```text
Projects
Tasks
Milestones
Planned Start Date
Planned End Date
Actual Start Date
Actual End Date
Dependencies
Progress
```

---

## 3.3 Financial Systems

Potential sources:

* SQL Server
* Excel
* ERP systems
* Internal financial systems

Typical entities:

```text
Project Budget
Actual Cost
Forecast Cost
Committed Cost
Cost Category
Financial Period
```

---

## 3.4 Resource and Organization Systems

Potential sources:

* HR systems
* Internal employee systems
* Excel
* SQL Server

Typical entities:

```text
Resources
Teams
Departments
Roles
Managers
Capacity
Availability
```

---

## 3.5 Risk and Issue Sources

Potential sources:

* Jira
* Azure DevOps
* Excel
* SharePoint
* Project management systems

Typical entities:

```text
Risks
Issues
Severity
Probability
Impact
Owner
Status
Resolution Dates
```

---

# 4. Data Acquisition Layer

The data acquisition layer is responsible for collecting data from the source systems.

The acquisition mechanism may vary depending on the source and the future implementation platform.

Possible approaches include:

* Power Query connectors
* APIs
* SQL queries
* CSV or Excel files
* Microsoft Fabric pipelines
* Dataflows
* Python scripts

The architecture does not require a single acquisition method.

The important principle is that the output of the acquisition process should preserve enough information to identify the original source and record.

---

## Required Source Metadata

Where possible, acquired records should include metadata such as:

| Field                  | Description                             |
| ---------------------- | --------------------------------------- |
| SourceSystem           | Original system name                    |
| SourceEntity           | Original source entity or table         |
| SourceRecordID         | Original record identifier              |
| LoadDate               | Date the record was loaded              |
| SourceLastModifiedDate | Last modification date from the source  |
| DataSource             | Source connection or dataset identifier |

This metadata will support traceability and future troubleshooting.

---

# 5. Raw / Staging Layer

The raw or staging layer stores the acquired data before significant business transformation is applied.

The purpose of this layer is to separate the original source structure from the standardized enterprise structure.

Example:

```text
Azure DevOps Work Items
        │
        ▼
stg_AzureDevOps_WorkItems

Jira Issues
        │
        ▼
stg_Jira_Issues

MS Project Tasks
        │
        ▼
stg_MSProject_Tasks
```

The staging layer may contain source-specific columns that do not exist in the final canonical model.

For example:

```text
stg_AzureDevOps_WorkItems

System_Id
System_WorkItemType
System_State
System_Title
System_AssignedTo
Microsoft_VSTS_Scheduling_OriginalEstimate
Microsoft_VSTS_Scheduling_RemainingWork
```

These fields will later be mapped into standardized business entities.

---

# 6. Standardization and Mapping Layer

This is one of the most important layers in the ProjectPulse architecture.

Different source systems may represent the same business concept differently.

For example:

```text
Azure DevOps       Jira          Canonical Model

User Story         Story         Work Item Type = Story

New                To Do         Status = Not Started

Active             In Progress   Status = In Progress

Closed             Done          Status = Completed
```

The standardization layer transforms source-specific values into enterprise-standard values.

---

## 6.1 Status Mapping

Example mapping:

| Source System | Source Status | Standard Status |
| ------------- | ------------- | --------------- |
| Azure DevOps  | New           | Not Started     |
| Azure DevOps  | Active        | In Progress     |
| Azure DevOps  | Resolved      | Completed       |
| Azure DevOps  | Closed        | Completed       |
| Jira          | To Do         | Not Started     |
| Jira          | In Progress   | In Progress     |
| Jira          | Done          | Completed       |

A mapping structure may eventually contain:

```text
SourceSystem
SourceValue
StandardValue
BusinessDomain
IsActive
```

---

## 6.2 Work Item Type Mapping

Example:

| Source System | Source Type          | Standard Type |
| ------------- | -------------------- | ------------- |
| Azure DevOps  | Epic                 | Epic          |
| Azure DevOps  | Feature              | Feature       |
| Azure DevOps  | User Story           | Story         |
| Azure DevOps  | Product Backlog Item | Story         |
| Azure DevOps  | Bug                  | Defect        |
| Jira          | Epic                 | Epic          |
| Jira          | Story                | Story         |
| Jira          | Task                 | Task          |
| Jira          | Bug                  | Defect        |

---

## 6.3 Project Type Mapping

Project categories may also differ across systems.

Example:

| Source Value       | Standard Project Type  |
| ------------------ | ---------------------- |
| BI Project         | Data & Analytics       |
| Data Warehouse     | Data & Analytics       |
| Data Migration     | Data & Analytics       |
| Cloud Migration    | Cloud & Infrastructure |
| CRM Implementation | Business Applications  |
| Internal Portal    | Software Development   |

---

## 6.4 Data Quality Rules

The standardization layer will also apply basic data quality checks.

Examples:

### Required Field Validation

```text
ProjectID cannot be null.
ProjectName cannot be null.
SourceSystem cannot be null.
```

### Date Validation

```text
ActualEndDate >= ActualStartDate
PlannedEndDate >= PlannedStartDate
```

### Percentage Validation

```text
ProgressPercentage >= 0
ProgressPercentage <= 100
```

### Financial Validation

```text
BudgetAmount >= 0
ActualCost >= 0
ForecastCost >= 0
```

Invalid or incomplete records should be identified and handled according to defined data quality rules.

---

# 7. Canonical Data Model Layer

The canonical data model represents the standardized enterprise structure used by the solution.

The model will follow dimensional modeling principles and will contain fact and dimension entities.

The initial conceptual structure includes:

```text
DIMENSIONS

DimDate
DimPortfolio
DimProgram
DimProject
DimOrganization
DimResource
DimStatus
DimWorkItemType
DimPriority
DimRiskCategory
DimCostCategory
DimSourceSystem


FACTS

FactProjectSnapshot
FactWorkItem
FactMilestone
FactResourceAssignment
FactFinancialTransaction
FactRisk
FactIssue
FactChangeRequest
```

The final table structure, relationships, keys, and column definitions will be documented separately in:

```text
docs/04-data-model/erd.md
```

and:

```text
docs/04-data-model/data-dictionary.md
```

---

# 8. Historical Data Strategy

ProjectPulse should support both current-state and historical analysis.

Some source systems only provide the current state of a project.

For example:

```text
Project A

Current Progress: 70%
Current Health: Amber
Current Budget Variance: 8%
```

This information alone does not answer:

```text
When did the project become delayed?
When did the budget variance increase?
How has project health changed over time?
```

To support historical analysis, ProjectPulse will introduce snapshot-based fact data.

Example:

```text
Snapshot Date | Project | Progress | Schedule Variance | Health

2026-01-01    | A       | 20%      | 0 Days            | Green

2026-02-01    | A       | 35%      | 3 Days            | Green

2026-03-01    | A       | 50%      | 10 Days           | Amber

2026-04-01    | A       | 65%      | 20 Days           | Red
```

The detailed snapshot strategy will be finalized during the data modeling phase.

---

# 9. Power BI Semantic Model

The Power BI semantic model is responsible for transforming the canonical data model into a business-friendly analytical model.

The semantic model will include:

* Fact and dimension relationships.
* Date intelligence.
* DAX measures.
* KPI calculations.
* Project health calculations.
* Business-friendly field names.
* Hierarchies.
* Field parameters where appropriate.
* Report-specific calculations.

The semantic model should avoid unnecessary duplication of business logic across reports.

A central measure layer will be used where possible.

Example:

```text
Measures

[Total Projects]

[Active Projects]

[Completed Projects]

[Portfolio Progress %]

[Budget Variance]

[Budget Variance %]

[Delayed Projects]

[On-Time Delivery %]

[Open Risks]

[Critical Risks]
```

Reports should primarily consume measures from the semantic model rather than independently recreating calculations.

---

# 10. Project Health Architecture

Project health will be calculated using multiple analytical dimensions.

```text
                    Overall Health
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼

   Schedule Health   Financial Health   Delivery Health

          │               │               │
          └───────────────┼───────────────┘
                          │
                    Additional Factors
                          │
                ┌─────────┴─────────┐
                ▼                   ▼
           Risk Health        Resource Health
```

Each health dimension will be calculated independently.

For example:

```text
Schedule Variance
        │
        ▼
Schedule Health
        │
        ├── Green
        ├── Amber
        └── Red
```

The overall project health will combine these indicators using configurable business rules.

The exact calculation methodology will be documented in the KPI and health framework.

---

# 11. Reporting and Analytics Layer

The reporting layer will provide specialized views for different stakeholders.

## Executive Analytics

Focus areas:

* Portfolio health.
* Strategic overview.
* Project status.
* Financial performance.
* Major risks.
* Projects requiring attention.

---

## PMO Analytics

Focus areas:

* Project comparison.
* Delayed projects.
* Budget variance.
* Risk exposure.
* Open issues.
* Milestone performance.
* Portfolio performance.

---

## Project Analytics

Focus areas:

* Project 360-degree view.
* Work progress.
* Schedule.
* Financial performance.
* Resources.
* Risks.
* Issues.
* Changes.

---

## Operational Analytics

Focus areas:

* Work item completion.
* Overdue tasks.
* Blocked work.
* Resource workload.
* Capacity.
* Delivery trends.

---

# 12. Reusable Power BI Design Framework

The reporting layer will use a reusable Power BI design framework.

The framework will define common components such as:

```text
Enterprise Power BI Template

│
├── Theme
├── Page Layout
├── Header
├── Navigation
├── KPI Cards
├── RAG Indicators
├── Filter Panel
├── Tooltip Pages
├── Drill-Through Pages
├── Empty States
└── Visual Standards
```

The objective is to create consistent report experiences and reduce repeated design effort.

The same framework can later be reused for other Power BI projects.

---

# 13. Future Deployment Architecture

The initial implementation will focus on building the logical architecture and Power BI prototype.

However, the architecture should support future deployment to a modern data platform.

A possible future architecture could be:

```text
Source Systems
       │
       ▼
Microsoft Fabric Data Factory
       │
       ▼
Lakehouse / Warehouse
       │
       ▼
Standardized Data Model
       │
       ▼
Power BI Semantic Model
       │
       ▼
Enterprise Reports
```

Other implementation options may include:

```text
Source Systems
       │
       ▼
SQL Server / Azure SQL
       │
       ▼
Data Integration Layer
       │
       ▼
Power BI Semantic Model
       │
       ▼
Reports
```

The logical ProjectPulse model should remain independent of the physical technology selected for deployment.

---

# 14. Architecture Responsibilities

The following table summarizes the responsibilities of each layer.

| Layer            | Main Responsibility                                            |
| ---------------- | -------------------------------------------------------------- |
| Source Systems   | Store operational project data                                 |
| Data Acquisition | Extract data from source systems                               |
| Raw / Staging    | Preserve source data structure                                 |
| Standardization  | Convert source-specific values into standard values            |
| Mapping          | Maintain business mappings between source and canonical values |
| Data Quality     | Validate and monitor data quality                              |
| Canonical Model  | Provide standardized business entities                         |
| Historical Layer | Preserve changes and snapshots over time                       |
| Semantic Model   | Define relationships, measures, and business logic             |
| Reporting Layer  | Deliver insights to business users                             |

---

# 15. Data Flow Example

The following example demonstrates how a work item can move through the architecture.

```text
Azure DevOps

Work Item:
ID = 12345
Type = User Story
State = Active

        │
        ▼

Staging Layer

SourceSystem = Azure DevOps
SourceWorkItemID = 12345
SourceType = User Story
SourceStatus = Active

        │
        ▼

Standardization Layer

StandardWorkItemType = Story
StandardStatus = In Progress

        │
        ▼

Canonical Model

ProjectKey
WorkItemKey
WorkItemTypeKey
StatusKey
ResourceKey

        │
        ▼

Power BI Semantic Model

Work Item Completion
Overdue Work Items
Story Completion %
Delivery Performance

        │
        ▼

Delivery Dashboard
```

This same approach can be applied to other source systems.

---

# 16. Architecture Benefits

The proposed architecture provides several benefits.

## Flexibility

New source systems can be integrated through staging and mapping without redesigning all reports.

## Consistency

Business definitions are standardized before data reaches the reporting layer.

## Reusability

The canonical model and Power BI design framework can be reused across multiple reports.

## Scalability

The architecture can grow from a prototype dataset to enterprise-scale data.

## Maintainability

Business logic is separated into appropriate layers rather than being duplicated across reports.

## Traceability

Source metadata can be maintained from the original record through the analytical model.

---

# 17. Architecture Decisions

The following architectural decisions are established for the initial design.

| Decision                    | Approach                   |
| --------------------------- | -------------------------- |
| Analytics Platform          | Power BI                   |
| Version Control             | Git and GitHub             |
| Power BI Development Format | `.pbip`                    |
| Data Model Approach         | Dimensional / Star Schema  |
| Source Strategy             | Source-agnostic            |
| Source Standardization      | Mapping Layer              |
| Historical Strategy         | Snapshot-based analysis    |
| KPI Logic                   | Centralized measures       |
| Health Framework            | Configurable thresholds    |
| Report Design               | Reusable Power BI template |
| Initial Dataset             | Public and synthetic data  |

Physical implementation technologies for data ingestion and storage will be finalized during the implementation phase.

---

# 18. Next Steps

With the solution architecture defined, the next phase is to design the detailed enterprise data model.

The following activities will be completed next:

1. Define the core business entities.
2. Identify dimensions and fact tables.
3. Define primary and foreign keys.
4. Define relationship cardinality.
5. Define grain for each fact table.
6. Define historical behavior.
7. Create the complete Entity Relationship Diagram.
8. Create the Data Dictionary.