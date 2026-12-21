# Release note - KAWA 3.0

**Release date:** 21 December 2026

KAWA 3.0 follows KAWA 1.37. From this version, the server, the interface, the workflow engine, the Python runner, `kywy`, `kawa-dsl` and Riyu are released together and carry the same version number. The first version of this line is 3.0.3.

## Before you upgrade

* **Back up the KAWA database.** On its first start, KAWA 3.0 changes how sharing is stored (see 1.1).
* **Upgrade kawa-dsl with KAWA.** KAWA 3.0 refuses a `kawa-dsl` older than 2.6.0. Install `kawa-dsl` 3.0.3.
* **Read 1.1.** Sharing a sheet no longer gives its rows, and running has its own level. The upgrade keeps who reads and who runs what exists today.

## 1. New Features

### 1.1 Permissions — seeing, running and reading rows are separate

Until 1.37, sharing an entity decided everything at once. In 3.0, three questions have three answers:

* **Who sees and edits an entity** — its sharing, as before.
* **Who runs it** — a new sharing level, **Runner**, between **Viewer** and **Editor**. A Runner can view and run a workflow, load a data source or run an agent, but not edit it. Viewing alone no longer lets a user run. **Runner** is also offered as general access ("Anyone in the workspace can view and run"), and each level in the **Share** dialog says what it adds to the one below.
* **Who reads the rows** — the data source. **Default readers**, on its **Row security** tab and in **Access Control** of the creation dialog, is **Everyone in the workspace**, **Nobody** or **Teams and people**. The row security rules apply on top. Sharing a sheet or a dashboard shows it, and no longer gives its rows. These choices replace **Allow all access**, **Deny all access** and **Align with sharing**.

A view on a data source whose rows you do not read says "No data to show: you are not among the readers of the rows of this data source."

**What the upgrade does to what exists**

* **Rows** — a data source set to **Allow all access** is read by everyone, and one set to **Deny all access** by nobody. One set to **Align with sharing** is read by the teams and people it is shared with on the day of the upgrade. After that, changing its sharing no longer changes who reads its rows.
* **Running** — a workflow or an agent can still be run by everyone it was shared with: its viewers become runners. The viewers of a data source stay viewers: it was already loaded only by those who could change it.
* **Agents and skills** — an agent or a skill that was never shared becomes visible to everyone in its workspace, and such an agent can be run by them. One that its owner shared, with a few people or with everyone, is left as it is. The server log lists each one that was opened.

### 1.2 Data sources — Permissions section and Edition rules

The data source page has a new **Permissions** section, after **Model**. It holds the **Edition rules**, **Row security** and **Column security** tabs (**Security rules** on an access table), which were under **Model**. Old links to these tabs still open them.

The **Edition rules** tab shows, in one table, who can change the data: **Edit cells** (all columns or some), **Add rows**, **Remove rows** and **Add columns**. A rule names users, AI agents and teams, or everyone. Adding rows and removing rows are now two separate rights. Rights add up across rules, and anyone else can only read. **Check access** shows what one person can change and which rules give it.

### 1.3 Formulas — SQL mode

The formula editor has a new **SQL** mode: type an SQL expression or paste a full `SELECT … FROM T`, and click a column or a variable in the list to insert it. **Format** tidies the SQL. A formula written in the other modes is shown as SQL, and the editor says when a formula cannot be written as SQL. `FLOOR` and `CEIL` are read from a formula written in SQL.

### 1.4 Agents

* **Sharing** — an agent is shared from its page, with the **Share agent** dialog.
* **Model** — an agent can name the exact model it runs on, and can run on the small model.
* **Key** — the person who may change an agent creates the key it runs on. The key stops working when that person loses that right.

### 1.5 Applications — documents and agent runs

* **Documents** — an application manages documents through the artifact API: it lists them, creates one from an uploaded file, adds a version, files it under labels, changes its sharing and deletes it. Every change runs with the rights of the person who uses the application. An application keeps uploaded files this way instead of copying them into a table. An application itself can be read, never rewritten by another one.
* **Agent runs** — a page lists the agents of its workspace and reads their runs and their events, by the tag of the agent.
* **Workflow runs** — the status of a run says `WAITING_FOR_USER_INPUT` while a form waits for a person.
* **Queries** — a query can add a column computed by a formula written in SQL, without saving the column.
* **Import** — the kind, the origin and the labels of an artifact can be given when it is created, so an import gives back those of the document it restores.

### 1.6 AI — one model setting for the generators

The generators (formulas, charts, dashboards, mappings, column descriptions, scripts) can use one model, set in one place: the environment variable `KAWA_GENERATOR_MODEL_CONFIGURATION`. It names a provider and a model:

* `openai` — OpenAI, or any server that speaks the same API;
* `anthropic` — Anthropic, with its key;
* `bedrock` — a Claude model on Amazon Bedrock, with the server's own AWS credentials and no key;
* `vertex` — Claude or Gemini on Google Vertex AI, with the server's own Google credentials.

The setting is optional. Without it, the generators keep using the AI settings. The AI agents and the AI tasks of workflows always use the AI settings.

### 1.7 Workflows and data sources — Criticality

A workflow and a data source can carry a criticality: low, medium or high. It is set through the API; no screen shows it yet.

## 2. Improvements & Bugs fixes

### 2.1 Server

* **Data editing** — rows inserted at the same time into one table each keep their row. Two inserts could get the same record id, and the table kept one of them.
* **Data editing** — a number sent as text is checked against the minimum and the maximum of its column.
* **Lookups** — lookups whose filters keep the same rows share one sub-query, and the view is computed faster.
* **Cache** — the query cache never stores a result that was cut.
* **Workflows** — a filter bound to a workflow value of another type is refused when the workflow is saved.
* **Workflows** — sharing a workflow that runs a playbook proposes to share the skills the playbook names.
* **Sessions** — renewing a session no longer redirects to an address given in the request.
* **Users** — user settings keep the favourite skills and artifacts, and a perimeter sent empty is cleared.
* **Artifacts** — an administrator sees the shared columns of a sheet that another user owns.
* **Artifacts** — a file uploaded with `?asUploaded=true` is stored and served as it was sent.
* **kawa-dsl** — KAWA states the oldest `kawa-dsl` it works with, 2.6.0, and refuses an older one.

### 2.2 Interface

* **Model** — in the column panel, each property (description, semantic type, attribute, synonyms, classification, personal data, default settings) has its own **Apply** and **Cancel**, and shows "✓ Saved" once it is stored.
* **Data sources** — a Runner can run the load of a data source from its page.
* **Sheets** — in edit mode, adding a row and deleting a row each follow their own right. A row added and not saved yet can always be taken back.
* **Sheets** — renaming a formula column or editing its description no longer saves the formula again, and a rename keeps the description.
* **Sheets** — **Python join** is no longer offered to the viewers of a sheet, who are not allowed to create one.
* **Applications** — the **Share** dialog of an application proposes, for what the application uses, to share it for reading or running, to let the audience read the rows and to allow editing, and says what each change gives.
* **Sharing** — the **Share** dialog and the team editor keep the people picked on one row, with a "+N" count.
* **Lists** — a shared application, artifact, dashboard or data source is labelled SHARED, no longer PUBLIC.
* **Data editing** — **Apply** is enabled in the add and edit row dialogs when a required key is 0, false or 01/01/1970. Undo and redo of a multi-cell edit reach the cells of unsaved columns, and undoing a deleted row puts it back in its place.
* **Charts** — with **Split charts**, the fifth series and the following ones go to the last chart. A legend toggle keeps what the other legend hides, and one zoom sends one filter change.
* **Dashboards** — in view mode, filters can no longer be changed and saved, and the pages of a slides dashboard can no longer be added, duplicated or removed.
* **Dashboards** — leaving exploration mode to create a dashboard no longer shows an error, and a deleted exploration dashboard no longer comes back in the list.
* **Control panel** — the add, edit and remove actions of a control are offered only to users who are allowed to use them.
* **Workflows** — a **Route by filters** step can filter on date, date-time and list-of-text columns. A text filter no longer offers dates, and a filter on a deleted or retyped column can be fixed in place.
* **Data sources** — an intraday schedule interval below 1 is refused, and **Apply** is enabled in **Edit data provider** when only **Use SSL** or **Use Kerberos** changes.
* **Artifacts** — an Excel preview shows its worksheet tabs again, PowerPoint bullets are drawn correctly, a CSV file is previewed as a table, and a file that cannot be previewed offers the download.
* **Sign-in** — the link you opened is opened again after an SSO login, after a session ends in an open tab, and for a permalink to an artifact.
* **Workspaces** — the workspace switcher no longer freezes when it opens on many workspaces.
* **Dark theme** — radio buttons and switches are drawn correctly.

### 2.3 Workflow engine and Python runner

* **Versions** — the workflow engine and the Python runner carry the version of the release, 3.0.3, and say it on their version endpoint. They are otherwise unchanged since 1.37.5.

## 3. Patch releases (3.0.x)

No patch release yet.
