# Enforce Semantic Model Security

## Introduction

This exercise demonstrates how to implement row-level security (RLS) on a Power BI semantic model. The process includes reviewing the model, creating static roles, importing a salesperson mapping table, and configuring a dynamic role that filters data based on user identity.

### Objectives

- Import and prepare a security mapping table using Power Query.
- Configure a bi-directional relationship with security filter propagation.
- Create static and dynamic roles using DAX.
- Validate role behavior using different user identities.

### Estimated Duration

**30 minutes**

### Prerequisites

- Power BI Desktop (November 2025 or newer)

> **Note**
>
> UI elements might vary slightly depending on the installed Power BI Desktop version.

---

## General Evaluation

### Success Criteria

The exercise is successfully completed when:

- Static RLS roles correctly filter data by region.
- A salesperson mapping table is added and configured.
- Security filters propagate through the model using bi-directional filtering.
- A dynamic RLS role filters data based on the authenticated user.
- A mapped user only sees assigned regional data.
- An unmapped user sees no data.

---

## Key Aspects

### Static Row-Level Security

Static roles use hardcoded filter values.

**Advantages**

- Simple to understand.
- Useful for learning RLS fundamentals.

**Limitations**

- Requires one role per region.
- Increases maintenance effort as the number of regions grows.
- Requires model updates and republishing when changes occur.

### Dynamic Row-Level Security

Dynamic roles use authenticated user identity and a mapping table.

**Advantages**

- One role serves all users.
- Easier to maintain.
- Scales efficiently as the business grows.

### Security Propagation

Dynamic RLS depends on:

- A security mapping table.
- A relationship between the mapping table and dimension table.
- Bi-directional filtering.
- Security filter propagation in both directions.

---

## Blueprint & Environment


---

## Workflow

### Activity 1: Set Up the Environment

#### Prepare Lab Files

- [X] Download the **17-enforce-security.zip** package.
- [X] Save the ZIP file locally.
- [X] Extract the contents into a folder named **17-enforce-security**.
- [X] Open **17-Starter-Sales Analysis.pbix**.

> **Note**
>
> If a security warning requests applying changes, select **Ignore** or **Close**.
>
> Do **not** select **Discard changes**.
>
> If prompted about a data source connection, dismiss the warning. Data refresh is not required for this exercise.

---

### Activity 2: Review the Data Model

#### Examine the Semantic Model

- [X] Open **Model** view.
- [X] Review all table relationships.
- [X] Expand the **Sales Territory** table.
- [X] Locate the **Region** column.



#### Validate the Model

Expected observations:

- The model follows a star schema.
- The **Sales** table stores sales order details.
- The **Region** column contains Adventure Works sales regions.

---

### Activity 3: Create Static Roles

#### Create the Australia Role

- [ ] Switch to **Report** view.
- [ ] Verify that the report displays data for all regions.
- [ ] Select **Modeling** → **Manage roles**.
- [ ] Select **+ New**.
- [ ] Name the role **Australia**.
- [ ] Select the **Sales Territory** table.
- [ ] Create a filter with the following settings:

| Setting | Value |
|----------|--------|
| Column | `Region` |
| Condition | `Equals` |
| Value | `Australia` |

#### Create the Canada Role

- [ ] Select **+ New**.
- [ ] Name the role **Canada**.
- [ ] Select the **Sales Territory** table.
- [ ] Create a filter with the following settings:

| Setting | Value |
|----------|--------|
| Column | `Region` |
| Condition | `Equals` |
| Value | `Canada` |

- [ ] Save the roles.

#### Validate Static Roles

##### Australia Role

- [ ] Select **View as**.
- [ ] Select the **Australia** role.
- [ ] Select **OK**.
- [ ] Verify that only Australia data is displayed.
- [ ] Select **Stop viewing**.

##### Canada Role

- [ ] Select **View as**.
- [ ] Select the **Canada** role.
- [ ] Select **OK**.
- [ ] Verify that only Canada data is displayed.
- [ ] Select **Stop viewing**.

#### Expected Result

- Australia data only is displayed when the Australia role is active.
- Canada data only is displayed when the Canada role is active.

---

### Activity 4: Remove Static Roles

#### Clean Up Static Security

- [ ] Delete the **Australia** role.
- [ ] Delete the **Canada** role.

> **Note**
>
> Static roles become difficult to maintain because each additional region requires a separate role definition.

---

### Activity 5: Add the Salesperson Table

#### Import the CSV File

- [ ] Select **Home** → **Get data** → **Text/CSV**.
- [ ] Browse to the extracted **17-enforce-security** folder.
- [ ] Select **Salesperson.csv**.
- [ ] Select **Open**.
- [ ] Verify that the following columns are present:
  - `EmployeeKey`
  - `SalesTerritoryKey`
  - `EmailAddress`
- [ ] Select **Transform Data**.

> **Note**
>
> Selecting **Transform Data** instead of **Load** allows column renaming before loading data into the model.

#### Rename the Identity Column

- [ ] Right-click the **EmailAddress** column.
- [ ] Select **Rename**.
- [ ] Rename the column to **UPN**.
- [ ] Press **Enter**.
- [ ] Select **Home** → **Close & Apply**.

> **Note**
>
> UPN (User Principal Name) values correspond to Microsoft Entra account names returned by the `USERPRINCIPALNAME()` DAX function.

---

### Activity 6: Create and Configure the Relationship

#### Create the Relationship

- [ ] Switch to **Model** view.
- [ ] Create a relationship between:
  - `Salesperson[SalesTerritoryKey]`
  - `Sales Territory[SalesTerritoryKey]`

> **Note**
>
> If the relationship is automatically created during data load, proceed directly to configuration.

#### Configure Relationship Properties

- [ ] Open the relationship properties.
- [ ] Set **Cross filter direction** to **Both**.
- [ ] Enable **Apply security filter in both directions**.
- [ ] Select **OK**.

#### Validate Security Propagation

Expected security flow:

```text
Salesperson
    ↓
Sales Territory
    ↓
Sales
```

> **Important**
>
> Bi-directional filtering and security propagation are required for filters on the Salesperson table to reach Sales Territory and Sales.

---

### Activity 7: Hide the Salesperson Table

#### Hide Security Objects

- [ ] Select the **Salesperson** table header.
- [ ] Select **Hide in report view** or use the eye icon.

#### Expected Result

- The table remains available for security processing.
- The table is hidden from report authoring tools and Q&A experiences.

---

### Activity 8: Create the Dynamic Role

#### Create a Dynamic RLS Role

- [ ] Select **Modeling** → **Manage roles**.
- [ ] Select **+ New**.
- [ ] Name the role **Salespeople**.
- [ ] Select the **Salesperson** table.
- [ ] Select **Switch to DAX editor**.
- [ ] Enter the following expression:

```DAX
[UPN] = USERPRINCIPALNAME()
```

- [ ] Save the role.

#### Expected Result

The role filters rows in the Salesperson table where the `UPN` value matches the authenticated user.

Security propagation follows:

```text
Salesperson
    ↓
Sales Territory
    ↓
Sales
```

Only data assigned to the authenticated user's sales region remains visible.

---

### Activity 9: Validate the Dynamic Role

#### Subactivity: Test a Mapped User

- [ ] Select **View as**.
- [ ] Select **Other user**.
- [ ] Enter:

```text
michael9@adventure-works.com
```

- [ ] Select the **Salespeople** role.
- [ ] Select **OK**.
- [ ] Verify that only **Northeast** region data is displayed.
- [ ] Select **Stop viewing**.

#### Expected Result

Only sales data associated with the Northeast sales territory is visible.

#### Subactivity: Test an Unmapped User

- [ ] Select **View as** → **Other user**.
- [ ] Enter:

```text
nomatch@adventure-works.com
```

- [ ] Select the **Salespeople** role.
- [ ] Select **OK**.
- [ ] Verify that no data is displayed.
- [ ] Select **Stop viewing**.

#### Expected Result

No data is returned because no matching UPN exists in the Salesperson table.

---

### #### Close the Environment

- [ ] Close Power BI Desktop.
- [ ] Exit without saving.

---

## Media

### Dynamic Role Expression

```DAX
[UPN] = USERPRINCIPALNAME()
```

### Security Filter Flow

```text
Authenticated User
        ↓
Salesperson
        ↓
Sales Territory
        ↓
Sales
        ↓
Report Visuals
```

---

## Additional Information

### Static RLS Characteristics

- Uses hardcoded values.
- Requires separate roles per region.
- Increases administrative overhead.

### Dynamic RLS Characteristics

- Uses authenticated identity.
- Requires only one role.
- Supports large-scale implementations.

### Relationship Requirements

Dynamic RLS requires:

- A user-to-security mapping table.
- A relationship to protected dimensions.
- **Cross filter direction = Both**.
- **Apply security filter in both directions** enabled.

---

## References

- https://github.com/MicrosoftLearning/mslearn-fabric/raw/refs/heads/main/Allfiles/Labs/17/17-enforce-security.zip
- https://learn.microsoft.com/training/modules/enforce-semantic-model-security/
- [Microsoft Power BI Desktop Download](https://www.microsoft.com/download/details.aspx?id=58494)
