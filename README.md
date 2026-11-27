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

<img width="1919" height="1079" alt="dac1e826-3c38-4eaa-a854-c01110682569" src="https://github.com/user-attachments/assets/286a567f-02a2-46d3-b4c2-11bcda03e0b8" />

#### Validate the Model

Expected observations:

- The model follows a star schema.
- The **Sales** table stores sales order details.
- The **Region** column contains Adventure Works sales regions.

---

### Activity 3: Create Static Roles

#### Create the Australia Role

- [X] Switch to **Report** view.
- [X] Verify that the report displays data for all regions.
- [X] Select **Modeling** → **Manage roles**.
- [X] Select **+ New**.
- [X] Name the role **Australia**.
- [X] Select the **Sales Territory** table.
- [X] Create a filter with the following settings:

| Setting | Value |
|----------|--------|
| Column | `Region` |
| Condition | `Equals` |
| Value | `Australia` |

#### Create the Canada Role

- [X] Select **+ New**.
- [X] Name the role **Canada**.
- [X] Select the **Sales Territory** table.
- [X] Create a filter with the following settings:

| Setting | Value |
|----------|--------|
| Column | `Region` |
| Condition | `Equals` |
| Value | `Canada` |

- [X] Save the roles.

<img width="1919" height="1079" alt="b6387267-80ce-4d68-b4e4-440eb43e96aa" src="https://github.com/user-attachments/assets/26b54aa7-f0d7-4068-ac1c-fb1ff53c75b0" />

#### Validate Static Roles

##### Australia Role

- [X] Select **View as**.
- [X] Select the **Australia** role.
- [X] Select **OK**.
- [X] Verify that only Australia data is displayed.
- [X] Select **Stop viewing**.

<img width="1919" height="1079" alt="8c9ad51f-c374-4d02-870c-1ea8d65eb356" src="https://github.com/user-attachments/assets/7d33bb8b-1632-4e0b-bf75-76bfe813d13d" />

<img width="1919" height="1079" alt="5d65b5eb-0131-4e15-b656-56456ed7d862" src="https://github.com/user-attachments/assets/0778f034-0680-48b8-aa3c-e20f9ba61d73" />

##### Canada Role

- [X] Select **View as**.
- [X] Select the **Canada** role.
- [X] Select **OK**.
- [X] Verify that only Canada data is displayed.
- [X] Select **Stop viewing**.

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

<img width="1919" height="1079" alt="4a4094bf-9c1a-4b26-b140-6144a2c6a882" src="https://github.com/user-attachments/assets/af9c3ceb-0f4f-403a-bcab-14079c789471" />

---

### Activity 5: Add the Salesperson Table

#### Import the CSV File

- [X] Select **Home** → **Get data** → **Text/CSV**.
- [X] Browse to the extracted **17-enforce-security** folder.
- [X] Select **Salesperson.csv**.
- [X] Select **Open**.
- [X] Verify that the following columns are present:
  - `EmployeeKey`
  - `SalesTerritoryKey`
  - `EmailAddress`
- [X] Select **Transform Data**.

> **Note**
>
> Selecting **Transform Data** instead of **Load** allows column renaming before loading data into the model.

<img width="1919" height="1079" alt="1a5f3237-32a7-427f-bfd0-a2cf8521de26" src="https://github.com/user-attachments/assets/7c19fabc-10f5-420e-8831-51dec46fdd60" />
<img width="1919" height="1079" alt="d1f93738-ebd2-4ad8-9668-f7bf08211ffa" src="https://github.com/user-attachments/assets/4eceaf32-43fb-439e-ad51-d0cb07a9662b" />
<img width="1919" height="1079" alt="90ef3cc6-36c2-4261-89a0-ccec145f91da" src="https://github.com/user-attachments/assets/b019ea34-defe-4f23-9520-938c426480fb" />

#### Rename the Identity Column

- [X] Right-click the **EmailAddress** column.
- [X] Select **Rename**.
- [X] Rename the column to **UPN**.
- [X] Press **Enter**.
- [X] Select **Home** → **Close & Apply**.

> **Note**
>
> UPN (User Principal Name) values correspond to Microsoft Entra account names returned by the `USERPRINCIPALNAME()` DAX function.

---

### Activity 6: Create and Configure the Relationship

#### Create the Relationship

- [X] Switch to **Model** view.
- [X] Create a relationship between:
  - `Salesperson[SalesTerritoryKey]`
  - `Sales Territory[SalesTerritoryKey]`

> **Note**
>
> If the relationship is automatically created during data load, proceed directly to configuration.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/57589539-05bd-455a-99d6-b1c4e88ca09d" />

#### Configure Relationship Properties

- [X] Open the relationship properties.
- [X] Set **Cross filter direction** to **Both**.
- [X] Enable **Apply security filter in both directions**.
- [X] Select **OK**.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a3f1a314-6e4c-478a-b741-417d16934b32" />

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

- [X] Select the **Salesperson** table header.
- [X] Select **Hide in report view** or use the eye icon.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1dce899e-f887-4b4c-a1e8-919ed3e70eaa" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/bc846675-45e7-4e6d-9203-17eca5e06d9b" />

#### Expected Result

- The table remains available for security processing.
- The table is hidden from report authoring tools and Q&A experiences.

---

### Activity 8: Create the Dynamic Role

#### Create a Dynamic RLS Role

- [X] Select **Modeling** → **Manage roles**.
- [X] Select **+ New**.
- [X] Name the role **Salespeople**.
- [X] Select the **Salesperson** table.
- [X] Select **Switch to DAX editor**.
- [X] Enter the following expression:

```DAX
[UPN] = USERPRINCIPALNAME()
```

- [X] Save the role.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/b4dc76ed-5d18-4d66-b411-fd24f6394d4f" />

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

- [X] Select **View as**.
- [X] Select **Other user** and **Salespeople** roles
- [X] Enter:

```text
michael9@adventure-works.com
```

- [X] Select the **Salespeople** role.
- [X] Select **OK**.
- [X] Verify that only **Northeast** region data is displayed.
- [x] Select **Stop viewing**.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/eea2da36-33b6-4fa6-b151-64c67393abc9" />

#### Expected Result

Only sales data associated with the Northeast sales territory is visible.

#### Subactivity: Test an Unmapped User

- [x] Select **View as** → **Other user**.
- [x] Enter:

```text
nomatch@adventure-works.com
```

- [X] Select the **Salespeople** role.
- [X] Select **OK**.
- [X] Verify that no data is displayed.
- [X] Select **Stop viewing**.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5b338043-d4d6-425c-90c6-f19b02e8a6e5" />

#### Expected Result

No data is returned because no matching UPN exists in the Salesperson table.

---

### Close the Environment

- [X] Close Power BI Desktop.
- [X] Exit without saving.

---

## Media
- N/D


## Additional Information
- N/D

## References

- https://github.com/MicrosoftLearning/mslearn-fabric/raw/refs/heads/main/Allfiles/Labs/17/17-enforce-security.zip
- https://learn.microsoft.com/training/modules/enforce-semantic-model-security/
- [Microsoft Power BI Desktop Download](https://www.microsoft.com/download/details.aspx?id=58494)
