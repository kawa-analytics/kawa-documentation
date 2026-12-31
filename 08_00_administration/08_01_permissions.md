---
title: Sharing and permissions
parent: Administration and Sharing
nav_order: 27
---

# Sharing and permissions

## 1. User management and permissions

Users in KAWA have a global profile that applies across all workspaces and some workspace related permissions.

### 1.1 Authentication

#### a. KAWA internal authentication

KAWA can be configured to authenticate users without relying on SSO. In this mode, administrators can either choose to let people create accounts using email activation codes or to manage the user accounts themselves through KAWA's Python API.

KAWA will store the user's unique identifiers (must be the email address if people are making use of email activation), their first and last names, and their secure password hashes.

When using KAWA internal authentication mechanism, the following page will be shown to users:

<div data-with-frame="true"><img src="../.gitbook/assets/login_page.png" alt=""></div>

> **Important:** Note that the "Register to Kawa analytics" section can be turned off if you do not wish users to sign up by themselves. The feature flag name is: `user-sign-up`.

> **Important:** If you want to allow users to sign up, you need to configure SMTP support

#### b. Using external IDPs and SSO

When configured to work with SSO, KAWA will automatically create users in its database when new authenticated users will connect.

**Open ID Connect**: KAWA is compatible with OIDC to authenticate users. It can be integrated with providers such as OKTA, AWS Cognito, Auth0, Azure Active Directory, etc...

**Kerberos SSO**: Kawa can be configured to integrate with Kerberos to authenticate users.

**HTTP Header-based Authentication**: Users can be authenticated with HTTP Header based authentication. In that setup, the user information will be extracted from the incoming HTTP requests.

#### c. Using API Keys

KAWA provides a mechanism to allow users to generate API keys in order to authenticate. This is mainly used to work with KAWA's Python API.

### 1.2 Application wide profile

Application wide profiles are configured through KYWY, KAWA's python client.

Please refer to this repository: https://github.com/kawa-analytics/kywy-documentation which contains all the details and examples regarding the usage of this library.

#### a. The user roles

There are 4 global roles in KAWA. Each user has one role that is valid for the entire application. The GUI shows it as **Admin**, **Builder** or **Explorer**.

By default, a new user gets the _BUILDER_ role. With SSO, the role can also come from the configuration of the identity provider.

**ADMINISTRATORS**

Administrators can access all the admin functionalities of the platform. They can create, delete, activate, deactivate users. They can also modify user passwords and change the global roles of other users.

Administrators can also access all workspaces and all assets in all of the workspaces without restrictions.

They can access all data bypassing all the row level and column level security.

> **Warning:** Typically, very few admin accounts should be created. They should be reserved for IT, global support and maintenance.

**SETUP ADMINISTRATORS**

There is only one such user for the entire KAWA platform. The GUI also shows this role as **Admin**. This user has all the privileges of ADMINISTRATORS. It can never be disabled, deleted or switched to another user role.

**BUILDERS** (regular users)

Most of the users should have this role. It allows them to benefit from all the features of the platform, within their workspace permissions.

**EXPLORERS**

Explorers consult what is shared with them, and can keep their own private views, dashboards and applications. They cannot share entities. In a workspace, they can only be given the **Execution** permissions: the other permissions are greyed out.

#### b. The restricted data source types

Administrators can restrict these data source types:

* **USER FILES**: To create data sources of that type, users can upload CSV files from the GUI.
* **EXTERNAL SYSTEMS**: This type of data source is created by connecting to an external system directly from the GUI: Database, API, etc...
* **KYWY** (Python client): This corresponds to data sources created from the Python client using the data loader.
* **LIVE CONNECT**: Live connections are created by querying tables or views that are stored in the main data warehouse, without ETL or synchronization.
* **PYTHON ETL**: This type of data source is created by scheduling a Python script decorated by the `@kawa_tool` decorator.
* **FROM SCRATCH**: This allows users to create data sources directly in the GUI and edit the values manually, like Excel. The GUI calls them input tables (**Create input table**).
* **TRANSFORMATIONS**: Those are created by materializing existing views into new warehouse tables.
* **TIME SERIES**: Those are created from an existing data source that has at least two primary keys, one of which is a date.

Each user (except administrators) can only create data sources of a type that was not explicitly restricted by administrators.

This allows administrators to control what the various users can load into the platform.

In the GUI, when users create a data source, the **+ Data source** menu shows only the types they are allowed to work with: **Upload a file**, **Connect to an external system**, **Create input table** and **Load with Python**.

<div data-with-frame="true"><img src="../.gitbook/assets/datasource_types.png" alt=""></div>

> **Important:** by default, users will not have access to the **LIVE CONNECT** data type. The menu shows **Live connection** only to users who have access to it.

#### **c. The overall permissions**

Overall permissions are a list of features that individual users have access to. For example, to benefit from all the Generative AI features, the permission: `GENERATIVE_AI` must be granted. This grant will apply to the entire KAWA platform.

### 1.3 Workspace permissions

Each workspace functions as a separate isolated tenant. See definitions in the [Terminology](../13_00_terminology.md#workspace) section.

In order to access a given workspace, a user must be explicitly invited in it. A workspace can also be configured as public. If that is the case, all the registered users in the platform can access it without restriction.

Workspace permissions are handled directly in the GUI, from the settings section (cog icon at the bottom left): **Settings → Permissions**. They are configured on two tabs:

* **Users** — what signed-in members can access and do in the workspace.
* **Anonymous** — what unauthenticated users can do through anonymous artifacts.

#### 1.3.1 Users

In each workspace, users benefit from a set of permissions, organised into three groups:

**Share and Write:**

* Ability to share sheets
* Ability to share data sources
* Ability to share reports
* Ability to share applications
* Manage artifacts
* Manage AI agents
* Manage Python tools
* Manage workflows
* Manage directories

**Execution:**

* Run python scripts
* Run workflows

**Admin (danger zone):**

> **Warning:** Reserved to administrators of the workspace.

These permissions grant direct or indirect access to all data and are grouped into a highlighted "danger zone" marked with a warning icon:

* Data administrator: bypasses row and column level security and accesses restricted data providers
* Manage Access DataSource, Row Level Security and Column Security
* Manage users
* Manage workspace settings
* Export the whole workspace (every entity, shared or not) for a release train

The member list can be searched, and it has two filters: **All / Users / Agents**, because AI agents also get workspace permissions, and **All roles / Builder / Explorer**. The role filter lists only the roles present in the workspace, so it can also show **Admin**.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/manage_workspace_permissions.png" alt=""><figcaption></figcaption></figure></div>

> **Warning:** Administrative and data-access permissions give users the ability to directly or indirectly access all data. Those permissions should be reserved to workspace administrators only.

> **Warning:** Application-wide Administrators benefit from ALL those permissions by default.

#### 1.3.2 Anonymous

Anonymous access controls which actions can be performed anonymously — by unauthenticated users, through anonymous artifacts — in the workspace. By default nothing is allowed: any action that is not explicitly enabled is disallowed.

> Choose which actions anonymous artifacts are allowed to perform in this workspace. Any action left off is disallowed.

Each available action has its own toggle. Actions are grouped into five categories:

**Read** — Actions that read data, status or definitions.

* Query
* Get workflow status
* Get workflow definition
* List workflow run tasks
* Get ETL status
* Download file

**Write** — Actions that modify or upload data.

* Patch data
* Upload file

**Execution** — Actions that run or start processing.

* Run workflow
* Run ETL

**Warning** — Sensitive actions — enable with caution.

* Generate by AI

**Other** — Additional actions available in this environment.

* Get schema

The actions under **Other** depend on the environment.

Enable the actions you want to allow, then click **Apply** to save. **Apply** stays disabled until you make a change, and saving closes the settings dialog.

> **Warning:** These actions are performed by unauthenticated users. Only enable the actions you are comfortable exposing anonymously.

Only users who have the **Manage workspace settings** workspace permission, and KAWA administrators, can change these settings. For everyone else the toggles and **Apply** are disabled (read-only).

If the environment exposes no anonymous actions, the tab shows: _"No anonymous actions are available in this environment."_

<div data-with-frame="true"><figure><img src="../.gitbook/assets/anonymous_access_3_0.png" alt=""><figcaption></figcaption></figure></div>

### 1.4 Teams

Within each workspace, users can be grouped in Teams. See definitions in [Terminology](../13_00_terminology.md#team) section. Teams let you share entities — such as applications, dashboards, sheets and data sources — with a whole group of users at once, instead of sharing with each person individually.

Entities can also be shared directly with individual users, so a team is no longer required to share with specific people.

Teams are configured in **Settings → Members**, on the **Teams** tab. You can search for a team, and filter the list with **All / My teams / Security**. The list shows these columns: **Team**, **Type**, **Team admins** and **Members**.

<div data-with-frame="true"><img src="../.gitbook/assets/team-configuration.png" alt=""></div>

There are two types of teams:

* Sharing teams: Those teams are mainly used to share objects between users.
* Security teams: used like sharing teams, but they also have a `security name` and no team administrators. They are used in row level security and column security policies.

To create a team, click **+ Team** and choose **Sharing team** or **Security team**. For a security team, the dialog also asks for a **Security Team name**, with this note: "Security name will be used in row level security rules and cannot be changed after creation."

#### 1.4.1 Designating team administrators

Only sharing teams have team administrators. When adding members to a sharing team, you can designate them as team administrators in the **Admin** column. A sharing team needs at least one. Team administrators do NOT need any specific privileges to manage the members of the teams they administrate.

Security teams have no team administrators. To create or change them, a user needs the **Manage Access DataSource, Row Level Security and Column Security** workspace permission.

<div data-with-frame="true"><img src="../.gitbook/assets/team_admin.png" alt=""></div>

## 2. Sharing

The main assets of KAWA can be shared with other members of the workspace they belong to: sheets and their views, data sources, dashboards, applications, workflows, artifacts, AI agents and skills.

> **Important:** Entities cannot be shared across workspaces.

Three separate questions decide what a person can do:

* **Who sees and edits an entity?** Its sharing, set in the **Share** dialog.
* **Who runs it?** Also its sharing: the **Runner** level or above. This applies to workflows, data sources and AI agents.
* **Who reads the rows?** The data source: its [default readers and row security rules](#id-2.2-sharing-data-sources). Sharing a sheet or a dashboard shows it, but does not give access to its rows.

#### a. Sharing an entity

1. Open the entity and click **Share** at the top right, or choose **Share** in its action menu. The button shows a lock while the entity is private, and a people icon once it is shared.
2. In **Teams and users with access**, open the list and pick people, AI agents or teams. You can search by name or email, and filter the list by kind.
3. Click **Add**. Everyone you add starts as a **Viewer**.
4. Choose an access level for each row. Use the bin icon to remove someone.
5. Set **General access**, which applies to everyone in the workspace.
6. Click **Apply**. Nothing is saved before that.

The list offers the members of the workspace. Someone who left the workspace but still has access stays in the dialog, with the warning "No longer a member of this workspace".

<div data-with-frame="true"><img src="../.gitbook/assets/share_dialog.png" alt=""></div>

#### b. Access levels

Each level includes everything the level before it allows.

| Level      | What it allows                                                       | Available on                            |
| ---------- | -------------------------------------------------------------------- | --------------------------------------- |
| **Viewer** | View the entity                                                      | All entities                            |
| **Runner** | Viewer, plus run a workflow or an AI agent, or load a data source    | Workflows, data sources, AI agents only |
| **Editor** | Runner (where it exists) or Viewer, plus edit                        | All entities                            |
| **Admin**  | Editor, plus manage access: add or remove people, change their level | All entities, named people and teams only |

> **Important:** Viewing a workflow, a data source or an AI agent does not allow running it. To run a workflow, a user needs the **Runner** level or above on the workflow and on every sub-workflow it calls, and the **Run workflows** workspace permission.

#### c. General access

| General access | Who gets access                                                                        |
| -------------- | -------------------------------------------------------------------------------------- |
| **Restricted** | Only the people and teams added to the entity                                          |
| **Viewer**     | Anyone in the workspace can view                                                       |
| **Runner**     | Anyone in the workspace can view and run (workflows, data sources and AI agents)      |
| **Editor**     | Anyone in the workspace can view and edit, and run where the entity can be run         |

General access never gives the **Admin** level.

> **Important:** When several of these apply to the same user (directly, through teams, or through general access), the highest level wins.

An entity with **Restricted** general access and nobody added is private: only its owner and KAWA administrators can access it.

#### d. Who can share

To change the sharing of an entity, you must:

* be its owner, or have the **Admin** level on it, **and**
* have the matching workspace permission:

| Entity                | Workspace permission                 |
| --------------------- | ------------------------------------ |
| Sheets                | Ability to share sheets              |
| Dashboards            | Ability to share reports             |
| Applications          | Ability to share applications        |
| Data sources          | Ability to share data sources        |
| Workflows             | Manage workflows                     |
| Artifacts and skills  | Manage artifacts                     |
| AI agents             | Manage AI agents                     |

Otherwise the dialog opens read-only, with a message that you do not have the permission.

KAWA administrators can share any entity, except those owned by an Explorer. Explorers cannot share.

> **Important:** Only the owner or a KAWA administrator can make a shared dashboard or application private. For anyone else with the **Admin** level, **Apply** stays disabled and the dialog says "Only the owner can make this report private." (or "application").

A delegate can share the delegator's entities as their owner. See [User delegation](08_04_user_delegation.md).

### 2.1 Sharing Sheets and Views

A Sheet contains multiple views, such as charts, grids and pivot tables. They also contain the business logic, expressed through formulas and python scripts.

#### a. Sheets and Views

Click **Share** at the top right of the sheet.

<div data-with-frame="true"><img src="../.gitbook/assets/sharing_button.png" alt=""></div>

The **Share sheet** dialog sets who has access to the sheet, and which of its views are shared. Each view has its own switch, and **Select all views** changes them all at once.

<div data-with-frame="true"><img src="../.gitbook/assets/share_sheet.png" alt=""></div>

* A shared view follows the access of its sheet: if a team has the **Editor** level on the sheet, its members can edit all of the shared views.
* The default view is always shared when the sheet is shared.
* Only the owner of a view, or a KAWA administrator, can change whether it is shared. For anyone else the switch is disabled, even for the owner of the sheet, with the hint "Only the owner of this view can change its sharing."

You can also share a single view from its own menu, with **Share view** and **Unshare view**. To share a view this way, you also need edit access to the sheet.

**Publishing changes to a shared view**

Changes you make to a shared view stay yours until they are published. A control on the view lets you:

* revert to the last published version,
* **Publish** your version for everyone, if you can edit the view,
* **Save as** a new view, if you cannot.

#### b. Columns: Formulas, Links, Mappings, Python

Within sheets, you can share the columns you created:

* Formulas,
* Mappings,
* Linked columns,
* Python columns.

Open the sheet model, select the column and turn on **Shared with viewers**. You must own the column and have edit access to the sheet.

Shared columns are available to all users of the sheet. They can use them in their own formulas, and add them to their views. A column that is not shared is visible only to you. Columns that come from a data source are always shared.

<div data-with-frame="true"><img src="../.gitbook/assets/sheet_model.png" alt=""></div>

### 2.2 Sharing Data Sources

#### a. Data Sources

Data sources are shared with the **Share data source** dialog. The sharing decides who sees the data source, who can load it (**Runner**) and who can configure it (**Editor**). It does not decide who reads its rows or who changes its data.

**Who reads the rows**

Open **Permissions → Row security** on the data source and set **Default readers**:

* **Everyone in the workspace**
* **Nobody**
* **Teams and people**: only those you name

The same choice is offered in **Access Control** when you create a data source. There, **Teams and people** is shown only to users who have the workspace permission to manage row level and column security. Without it, choose **Everyone in the workspace** or **Nobody**; as the owner, you can name teams and people on the **Row security** tab once the data source is created.

Default readers apply when no row security rule is active, or when the user is not included in any rule. See [Security](08_02_security.md#c.-default-readers).

> **Important:** Sharing a data source, or changing its sharing later, does not change who reads its rows. A user who can open a view but is not a reader sees "No data to show: you are not among the readers of the rows of this data source."

The owner of the data source can change its default readers. Other users need edit access to the data source and the workspace permission to manage row level and column security.

<div data-with-frame="true"><img src="../.gitbook/assets/row_security.png" alt=""></div>

**Who changes the data**

The **Editor** level alone does not let a user change the data. Rights to edit cells, add or remove rows and add columns come from **Permissions → Edition rules**. The owner and KAWA administrators do not need a rule. All four rights are available on input tables and on data sources loaded with the Python client. When the rows of a data source come from a pipeline, the tab shows only **Edit cells** and **Add columns**, because rows cannot be added or removed by hand. Live connections and access tables have no **Edition rules** tab: the data of a live connection cannot be changed in KAWA, and the data of an access table can be changed only by its owner and KAWA administrators.

<div data-with-frame="true"><img src="../.gitbook/assets/edition_rules.png" alt=""></div>

#### b. Data Providers

Data providers are databases or external APIs to which KAWA is connected to import data. The GUI also calls them connections: when you create a data source from an external system, you **Select a connection** or click **+ Create new connection**, which opens the **Create new data provider** dialog.

Data providers are not shared with named people or teams. Instead, a provider can be restricted with **Data provider is restricted**: only users with the workspace permission to access restricted data providers can then use it. In a new provider, **Data provider is restricted** is on by default.

<div data-with-frame="true"><img src="../.gitbook/assets/restricted_provider.png" alt=""></div>

### 2.3 Sharing Dashboards

Reports (dashboards) are shared with the **Share report** dialog, in the same way as sheets and data sources. The GUI calls dashboards **Reports**. All the widgets of the dashboards follow the dashboard sharing policies and publications.

It means that the **Publish** and revert buttons on the dashboard will affect all views of the dashboards automatically. These buttons appear once the report is shared.

<div data-with-frame="true"><img src="../.gitbook/assets/publish_dashboard.png" alt=""></div>

KAWA can warn users who change the model of a sheet (a formula, for example) that is used in shared dashboards or applications. This check is off by default and is turned on by the administrator of the KAWA server, with `KAWA_CHECK_IMPACT_OF_MODEL_CHANGE`.

<div data-with-frame="true"><img src="../.gitbook/assets/impact.png" alt=""></div>

### 2.4 Sharing Apps

Click **Share** in the application (**Manage sharing** once it is shared) to open the **Share application** dialog. The views and dashboards of the application are shared, or made private, together with it, and its dashboards get the same access as the application.

The **Publish** and revert buttons act on the application as a whole.

<div data-with-frame="true"><img src="../.gitbook/assets/share_app.png" alt=""></div>

### 2.5 Sharing Workflows

Workflows are shared with the **Share workflow** dialog:

* **Runner**: can run the workflow, but not change it
* **Editor**: can also change the workflow

**Running a workflow**

A user with the **Runner** level can run the workflow even if the sheets and data sources it reads are not shared with them. Row security still applies: the workflow reads only the rows the user is allowed to see.

> **Important:** Share a workflow with the **Runner** level only with people who are allowed to see the data it loads.

**Editing a workflow**

To change a view inside a workflow, an editor also needs the required permission on the sheet that the view uses. Without it, the workflow editor shows "Last view update was not successful." and the change is not applied.

<div data-with-frame="true"><img src="../.gitbook/assets/impact_w.png" alt=""></div>

### 2.6 Sharing Artifacts

Artifacts are shared with the **Share artifact** dialog.

When the artifact is an application, it may use other entities, such as data sources, workflows and skills. The dialog then has a section, **What the app needs**, which checks whether the people you share with can use them:

1. Add people or teams, or change the general access. KAWA checks what they are missing and shows how many items need changes, for example **2 of 6 need changes**. If nothing is missing, it reads **Everything the app uses already works for them**, and **Show items** lists what was checked.
2. Click **Review** to see each change it proposes: share an entity for viewing or running (**Run access**), let the audience read the rows of a data source, or allow them to edit its data. Items that need nothing are listed under **Already works**.
3. Tick the changes you want, or use **Select all**. Changes that you are not allowed to make have to be made by someone else.
4. Click **Share and apply**. The button shows the number of changes, for example **Share and apply 2 changes**. With no change ticked, it reads **Share**.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/share_artifact_what_the_app_needs.png" alt=""><figcaption></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/share_artifact_review_ticked.png" alt=""><figcaption></figcaption></figure></div>

If the application uses a workflow whose playbook names skills, these skills are also dependencies of the application. They are checked in **What the app needs** and listed on the **Review** page, with the skill icon and the hint **Skill**. The people you share with need to be able to view them.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/share_artifact_review_skills.png" alt=""><figcaption></figcaption></figure></div>

Making the artifact private later does not undo these changes.

If people with access to the application still lack something, a badge on its **Share** button shows how many items need changes.

{% hint style="info" %}
**What the app needs** is part of the **Share artifact** dialog only. Applications made in the **Applications** section are shared with the **Share application** dialog, which does not check dependencies.
{% endhint %}


### 2.7 Sharing AI agents, skills and Python tools

* **AI agents** use the **Share agent** dialog. A new agent is created with **General access** set to **Viewer**: everyone in the workspace can view it, but not run it. Running an agent in Riyu with its own rights (**Run as the autopilot**) requires the **Runner** level or above. A run with your own rights (**Run as me**) is offered only to people who can change the agent.
* **Skills** use the **Share skill** dialog. A new skill is created with **General access** set to **Viewer**: everyone in the workspace can view it.
* **Python tools** are always available to the whole workspace. Their sharing can be viewed but not changed.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/share_agent.png" alt=""><figcaption></figcaption></figure></div>

