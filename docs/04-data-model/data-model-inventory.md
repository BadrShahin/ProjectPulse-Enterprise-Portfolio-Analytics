# 1. Dimension Table Inventory

## Core Dimensions

| Dimension         | Business Purpose                    | Grain                     | Primary Key       | Business/Natural Key | Related Facts                             |
| ----------------- | ----------------------------------- | ------------------------- | ----------------- | -------------------- | ----------------------------------------- |
| `DimDate`         | Provides calendar and time analysis | One row per calendar date | `DateKey`         | `Date`               | All facts                                 |
| `DimOrganization` | Represents the organization         | One row per organization  | `OrganizationKey` | `OrganizationID`     | Project-related facts through Project     |
| `DimBusinessUnit` | Represents a business unit          | One row per business unit | `BusinessUnitKey` | `BusinessUnitID`     | Project-related facts through Project     |
| `DimPortfolio`    | Groups related projects/programs    | One row per portfolio     | `PortfolioKey`    | `PortfolioID`        | All project-related facts through Project |
| `DimProgram`      | Groups related projects             | One row per program       | `ProgramKey`      | `ProgramID`          | All project-related facts through Project |
| `DimProject`      | Stores project master information   | One row per project       | `ProjectKey`      | `ProjectID`          | All core facts                            |
| `DimProjectType`  | Categorizes projects                | One row per project type  | `ProjectTypeKey`  | `ProjectTypeCode`    | Through `DimProject`                      |
| `DimSourceSystem` | Identifies the original source      | One row per source system | `SourceSystemKey` | `SourceSystemCode`   | Multiple facts/dimensions                 |

---

# 2. Resource & Organization Dimensions

| Dimension       | Business Purpose                       | Grain                  | Primary Key     | Business/Natural Key | Related Facts                                            |
| --------------- | -------------------------------------- | ---------------------- | --------------- | -------------------- | -------------------------------------------------------- |
| `DimResource`   | Represents people or project resources | One row per resource   | `ResourceKey`   | `ResourceID`         | Work Items, Resource Assignments, Risks, Issues, Changes |
| `DimTeam`       | Represents delivery or business teams  | One row per team       | `TeamKey`       | `TeamID`             | Through Resource / Project                               |
| `DimRole`       | Represents job/project roles           | One row per role       | `RoleKey`       | `RoleCode`           | Resource Assignment                                      |
| `DimDepartment` | Represents departments                 | One row per department | `DepartmentKey` | `DepartmentID`       | Through Resource / Organization                          |

---

# 3. Status & Classification Dimensions

These dimensions are shared across the model.

| Dimension          | Business Purpose                              | Grain                                  | Primary Key        | Related Facts                                      |
| ------------------ | --------------------------------------------- | -------------------------------------- | ------------------ | -------------------------------------------------- |
| `DimStatus`        | Standardized status across business domains   | One row per status and business domain | `StatusKey`        | Project, Work Item, Milestone, Risk, Issue, Change |
| `DimPriority`      | Standardized priority/severity classification | One row per priority                   | `PriorityKey`      | Project, Work Item, Risk, Issue, Change            |
| `DimWorkItemType`  | Standardized work item classification         | One row per work item type             | `WorkItemTypeKey`  | Work Items                                         |
| `DimRiskCategory`  | Categorizes project risks                     | One row per risk category              | `RiskCategoryKey`  | Risks                                              |
| `DimIssueCategory` | Categorizes project issues                    | One row per issue category             | `IssueCategoryKey` | Issues                                             |
| `DimCostCategory`  | Categorizes financial records                 | One row per cost category              | `CostCategoryKey`  | Financial Transactions                             |
| `DimFinancialType` | Defines financial record type                 | One row per financial type             | `FinancialTypeKey` | Financial Transactions                             |
| `DimHealthStatus`  | Defines project health states                 | One row per health status              | `HealthStatusKey`  | Project Snapshots                                  |

### Example values for `DimFinancialType`

```text
Budget
Actual
Forecast
Committed
```

### Example values for `DimHealthStatus`

```text
Green
Amber
Red
Unknown
```

I recommend having `DimHealthStatus` separately instead of mixing health values with the general `DimStatus`.

---

# 4. Optional but Recommended Configuration Dimensions

These tables make the model more dynamic and reduce hardcoded business logic.

| Dimension / Configuration   | Purpose                                       |
| --------------------------- | --------------------------------------------- |
| `DimProjectCategory`        | Additional project classification if required |
| `DimRiskImpact`             | Standardized risk impact scale                |
| `DimRiskProbability`        | Standardized probability scale                |
| `DimThresholdConfiguration` | Stores KPI and health thresholds              |
| `DimMappingRule`            | Supports source-to-canonical mappings         |

However, I recommend treating the last two as **configuration tables rather than normal analytical dimensions**.

For example:

```text
ConfigHealthThreshold
```

could contain:

| KPI                  | Green Min | Green Max | Amber Min | Amber Max | Red Min |
| -------------------- | --------: | --------: | --------: | --------: | ------: |
| Schedule Variance    |         0 |         5 |         6 |        15 |      16 |
| Budget Variance %    |         0 |         5 |         6 |        10 |      11 |
| Resource Utilization |        70 |        90 |        91 |       100 |    >100 |

This will later allow us to change health rules without rewriting multiple DAX measures.

---

# 5. Complete Fact Table Inventory

Now let's define the facts in one place.

| Fact Table                     | Business Process             | Grain                                                         | Main Measures                             |
| ------------------------------ | ---------------------------- | ------------------------------------------------------------- | ----------------------------------------- |
| `FactProjectSnapshot`          | Project performance tracking | One project per snapshot date                                 | Progress, variance, health scores         |
| `FactWorkItem`                 | Delivery/work tracking       | One work item                                                 | Estimates, completed work, remaining work |
| `FactMilestone`                | Milestone tracking           | One milestone per project                                     | Delay days, completion                    |
| `FactFinancialTransaction`     | Financial tracking           | One project + category + financial type + date                | Amount                                    |
| `FactResourceAssignment`       | Resource planning            | One resource assigned to one project for an assignment period | Allocation, planned/actual hours          |
| `FactResourceCapacitySnapshot` | Capacity tracking            | One resource per snapshot date                                | Capacity, assigned, available hours       |
| `FactRisk`                     | Risk management              | One identified risk                                           | Probability, impact, exposure             |
| `FactIssue`                    | Issue management             | One identified issue                                          | Resolution days, financial impact         |
| `FactChangeRequest`            | Scope/change tracking        | One change request per project                                | Cost impact, schedule impact              |
| `FactProjectBaseline`          | Baseline/version tracking    | One project baseline version                                  | Baseline budget and duration              |

---

# 6. Detailed Fact-to-Dimension Matrix

This is one of the most important parts because it shows which dimensions will connect directly to each fact table.

| Dimension          | Project Snapshot | Work Item | Milestone | Financial | Resource Assignment | Capacity Snapshot | Risk | Issue | Change Request | Baseline |
| ------------------ | ---------------: | --------: | --------: | --------: | ------------------: | ----------------: | ---: | ----: | -------------: | -------: |
| `DimDate`          |                ✓ |         ✓ |         ✓ |         ✓ |                   ✓ |                 ✓ |    ✓ |     ✓ |              ✓ |        ✓ |
| `DimProject`       |                ✓ |         ✓ |         ✓ |         ✓ |                   ✓ |                   |    ✓ |     ✓ |              ✓ |        ✓ |
| `DimResource`      |                  |         ✓ |           |           |                   ✓ |                 ✓ |    ✓ |     ✓ |              ✓ |          |
| `DimStatus`        |                ✓ |         ✓ |         ✓ |           |                     |                   |    ✓ |     ✓ |              ✓ |          |
| `DimPriority`      |                  |         ✓ |           |           |                     |                   |    ✓ |     ✓ |              ✓ |          |
| `DimHealthStatus`  |                ✓ |           |           |           |                     |                   |      |       |                |          |
| `DimWorkItemType`  |                  |         ✓ |           |           |                     |                   |      |       |                |          |
| `DimCostCategory`  |                  |           |           |         ✓ |                     |                   |      |       |                |          |
| `DimFinancialType` |                  |           |           |         ✓ |                     |                   |      |       |                |          |
| `DimRiskCategory`  |                  |           |           |           |                     |                   |    ✓ |       |                |          |
| `DimIssueCategory` |                  |           |           |           |                     |                   |      |     ✓ |                |          |
| `DimRole`          |                  |           |           |           |                   ✓ |                   |      |       |                |          |
| `DimSourceSystem`  |                ✓ |         ✓ |         ✓ |         ✓ |                   ✓ |                 ✓ |    ✓ |     ✓ |              ✓ |        ✓ |

---

# 7. Important Design Improvement: Conformed Dimensions

Some dimensions will be **conformed dimensions**, meaning the same dimension can be used consistently across multiple business processes.

The most important ones are:

```text
                    DimDate
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼

Project Snapshot   Work Item     Financial

        │              │              │
        └──────────────┼──────────────┘
                       │
                      ...
```

Our main conformed dimensions will be:

* `DimDate`
* `DimProject`
* `DimResource`
* `DimStatus`
* `DimPriority`
* `DimSourceSystem`

This is extremely important because it allows us to compare different business processes consistently.

For example:

> Show me all projects with high-priority open issues and critical risks during the current quarter.

This becomes possible because the model uses shared dimensions and standardized definitions.

---

# 8. Role-Playing Dimensions

`DimDate` will be a role-playing dimension.

For example, in `FactWorkItem`:

```text
CreatedDateKey
StartedDateKey
DueDateKey
CompletedDateKey
```

All of these reference:

```text
DimDate[DateKey]
```

The same concept applies to:

### `FactProjectSnapshot`

```text
SnapshotDateKey
```

### `FactMilestone`

```text
PlannedDateKey
ActualDateKey
```

### `FactRisk`

```text
IdentifiedDateKey
TargetResolutionDateKey
ClosedDateKey
```

### `FactIssue`

```text
CreatedDateKey
TargetResolutionDateKey
ResolvedDateKey
```

### `FactChangeRequest`

```text
RequestDateKey
DecisionDateKey
ImplementationDateKey
```

In Power BI, we will typically have **one active date relationship per fact table**, while alternative date relationships can be inactive and activated in measures using `USERELATIONSHIP()`.

---

# 9. Role-Playing Resource Dimension

`DimResource` will also play multiple roles.

For example:

## In `FactProjectSnapshot`

Potentially:

```text
ProjectManagerKey
```

However, I recommend **not** storing `ProjectManagerKey` inside `FactProjectSnapshot` unless the project manager assignment itself must be historically tracked.

Instead, the current project manager can initially exist in:

```text
DimProject[ProjectManagerKey]
```

Later, if we need historical manager changes, we can introduce a dedicated assignment history table.

In other facts, we can have:

```text
FactWorkItem
    AssignedResourceKey

FactRisk
    OwnerResourceKey

FactIssue
    OwnerResourceKey

FactChangeRequest
    RequestedByResourceKey
    OwnerResourceKey
```

These are all role-playing relationships to `DimResource`.

---

# 10. Fact Table Keys Summary

At this point, I recommend the following surrogate keys.

| Table                          | Surrogate Key                 |
| ------------------------------ | ----------------------------- |
| `FactProjectSnapshot`          | `ProjectSnapshotKey`          |
| `FactWorkItem`                 | `WorkItemKey`                 |
| `FactMilestone`                | `MilestoneKey`                |
| `FactFinancialTransaction`     | `FinancialTransactionKey`     |
| `FactResourceAssignment`       | `ResourceAssignmentKey`       |
| `FactResourceCapacitySnapshot` | `ResourceCapacitySnapshotKey` |
| `FactRisk`                     | `RiskKey`                     |
| `FactIssue`                    | `IssueKey`                    |
| `FactChangeRequest`            | `ChangeRequestKey`            |
| `FactProjectBaseline`          | `ProjectBaselineKey`          |

Each table will also retain a source/business identifier where applicable, such as:

```text
SourceWorkItemID
SourceRiskID
SourceIssueID
SourceProjectID
```

This gives us both:

* **Surrogate keys** for the analytical model.
* **Natural/source keys** for traceability and integration.

---

# 11. Recommended Model Architecture

At this stage, I recommend organizing the final solution into three logical layers:

```text
┌────────────────────────────────────────────┐
│              SOURCE / STAGING              │
│                                            │
│ Source-specific structures                 │
└─────────────────────┬──────────────────────┘
                      │
                      ▼
┌────────────────────────────────────────────┐
│           CANONICAL / CURATED MODEL        │
│                                            │
│ Business entities                          │
│ Mapping                                    │
│ Standardization                            │
│ Historical data                            │
└─────────────────────┬──────────────────────┘
                      │
                      ▼
┌────────────────────────────────────────────┐
│            POWER BI SEMANTIC MODEL         │
│                                            │
│ Star schema                                │
│ Conformed dimensions                       │
│ Measures                                   │
│ KPI logic                                  │
└────────────────────────────────────────────┘
```

This gives us flexibility later if the company decides to implement the solution using:

* SQL Server
* Microsoft Fabric
* Lakehouse
* Warehouse
* Dataflows
* Azure Data Factory

The logical model remains stable.

---

# 12. One adjustment I recommend before the final ERD

Before drawing the ERD, I recommend we **finalize the model into two layers**:

## Layer A — Canonical / Curated Model

This will contain the detailed business entities and may include normalized relationships.

For example:

```text
Organization
    │
Business Unit
    │
Portfolio
    │
Program
    │
Project
```

## Layer B — Power BI Semantic Model

This will be optimized for reporting.

For example:

```text
DimProject
    ├── Organization
    ├── Business Unit
    ├── Portfolio
    ├── Program
    └── Project Type
```

This avoids unnecessary snowflake relationships inside Power BI while preserving a strong enterprise architecture underneath.

---

## My recommendation for the next step

Now we should define the **final table inventory and classify each table** as:

* Canonical Entity
* Dimension
* Fact
* Bridge
* Configuration
* Mapping

This is the final preparation before creating the complete ERD.

For example:

| Table                 | Type             | Layer           |
| --------------------- | ---------------- | --------------- |
| Organization          | Canonical Entity | Curated         |
| Program               | Canonical Entity | Curated         |
| Project               | Canonical Entity | Curated         |
| DimProject            | Dimension        | Power BI        |
| FactProjectSnapshot   | Fact             | Power BI        |
| MapStatus             | Mapping          | Standardization |
| ConfigHealthThreshold | Configuration    | Semantic        |
