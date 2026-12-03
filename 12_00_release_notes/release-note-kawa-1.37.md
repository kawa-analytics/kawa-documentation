# Release note - KAWA 1.37

**Release date:** 20 October 2026

## 1. New Features

### 1.1 Views — Refresh mode

Sheet views (grid, pivot and chart) can now hold back recomputation until you ask for it. A chevron next to the refresh button opens a **Refresh mode** menu with two options:

* **Refresh automatically** — the view recomputes after every sort, filter or group.
* **Refresh manually** — stack several changes, then apply them in one go. Useful on large sheets.

The setting only affects you; other people keep their own setting. In manual mode:

* A badge on the refresh button shows that the mode is on.
* Pending changes are not computed. A bar above the view reads "Showing the last computed result · N pending", and **Compute** applies them in one go.
* **Edit data** is disabled while changes are pending.
* Display-only settings, such as grid lines, formatting and renames, still apply immediately.

The same mode is available in dashboard sheet widgets and in the grid of the workflow **Compute view** and **Switch** tasks. Users who had the former "Auto compute" setting turned off start in manual mode.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)1.png" alt=""><figcaption></figcaption></figure></div>
<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)2.png" alt=""><figcaption></figcaption></figure></div>

### 1.2 Sheets — Combined grouping

The **Group by** panel now has a **Layout** choice: **Nested** or **Combined**. **Combined** shows one header per combination of values, without subtotals per level.

* **Group header preview** — shows how the combined header will read, for example "event date · event state".
* **Separator** — choose the character between the parts: **·**, **/** or **—**.
* **Order** — drag the fields to change the order of parts in the label.
* **Reset** and **Apply** — discard or apply the configuration.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)3.png" alt=""><figcaption></figcaption></figure></div>

### 1.3 Sheets — Model page: new Sheet and AI Metadata tabs

The Model page, reworked in 1.36.4, gains two new tabs: **Sheet** and **AI Metadata**.

**Sheet** — sheet semantics: what a row is, how it joins, and how fresh it has to be. Semantics are required before the sheet is shared.

* **Row identity** — the **Primary key** is inherited from the data source and is read-only, with a link to open the data source. The **Grain**, the sentence people read (for example "One row per record id."), is drafted from the inherited key and can be overwritten.
* **Time & freshness** — **Time axis** (when it happened) and **As of** (when it was loaded; when not set, the platform refresh time is used), plus a **Max staleness** value and unit.
* **Relationships** — data the sheet brings in from elsewhere and how its rows are matched. Each line shows the source's name, its kind (**data source**, **sheet lookup**, **mapping table** or **script**), a badge for how rows match (**1:1**, **N:1** or **N:N**) and the column it is matched on, for example "Dataset_A · data source · N:1 · on State". A sheet without joins shows "This sheet uses only its own data source."
* **Ready to share** — a completeness score ("N % semantics complete") with a checklist covering the primary key, grain, time axis, max staleness and semantic types.
* **Personal data** — derived from the columns and set per column, not on this tab.
* **Semantic types** — the number of **Dimension**, **Measure**, **Time** and **None** columns.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)4.png" alt=""><figcaption></figcaption></figure></div>

**AI Metadata** — the context sent to AI Chat with each question asked about the sheet.

* **What this sheet is for** — a description of what the sheet holds and how the assistant should read it.
* **Columns in AI context** — each column with its description, origin and an **Include** toggle, plus a summary of how many columns are sent, excluded and missing a description. Descriptions are written in the **Columns** tab and shown here read-only; **Fix N in Columns** opens the **Columns** tab.
* **Context completeness** — "N % ready for AI Chat", with a checklist covering the sheet purpose, undescribed columns, excluded columns and sample rows. **Fix** next to undescribed columns also opens the **Columns** tab.
* **Beyond columns** — sheet-wide extras: **Documentation page** and **Sample rows** toggles.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)5.png" alt=""><figcaption></figcaption></figure></div>

**Columns** — two improvements to the column grid:

* **Clickable visibility flags** — the letter chips in the **Visibility** column now toggle the flag directly:
    * On sheets: **D** (in default view), **S** (shared with viewers), **F** (default filter).
    * On data sources: **P** (primary key, LiveConnect only), **F**, **D**.
    * Chips you cannot change are greyed out, with a tooltip explaining why.
* **Origin and Kind** — a column's origin now reads the same everywhere:
    * **Origin** names the source you can open: the data source, or the sheet a lookup reads.
    * **Kind** names what produces the column: `lookup`, `formula`, `mapping`, the join key, or the script name.
    * This applies on the Model page, in the **Field information** / **Column information** popover, and in the group headers of every column picker (pivot and chart configuration, Add Fields, filters, control panel).
    * When the same data source is joined twice, each group shows its link name in brackets.

### 1.4 Data sources — Append only and Increment batch size

Incremental data sources can now be marked **Append only**, for incremental ETLs. Every loaded row is inserted as-is: rows are never merged on the primary key, so data that is loaded again appears twice.

* An **Append only** switch in the **Create new data source** dialog (**Classic** data sources, when the Incremental feed type is chosen).
* An **Append only** checkbox in the Overview's change-feed-type dialog, available while **Incremental** is selected.
* An **Append only** pill under the **Feed type** value on the Overview.

Mapping tables do not offer this option. Switching an append-only data source to **Reset before insert** hides the pill; switching back to **Incremental** restores it.

The flag can also be set through the API. `appendOnly` can be changed together with the loading mode in a single command, and `create-etl-and-datasource` accepts a `storageConfig` to set it at creation.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)6.png" alt=""><figcaption></figcaption></figure></div>

The **Create new data source** dialog also adds an optional **Increment batch size** switch for **Classic** data sources. It defines, in days, the section of the data that will be replaced at each load. When it is on, two required fields appear: **Temporal indicator** (a temporal column) and **Batch size in days**. The setting is chosen when the data source is created and cannot be changed later from the Overview.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)7.png" alt=""><figcaption></figcaption></figure></div>

### 1.5 Workflows — Reworked User task

The **User task** step — "Pause the run until someone responds." — has been redesigned around how the assignee responds. A **What the assignee sees** panel previews the task as the assignee will receive it. Assignees also get an email with this summary and a direct link.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)8.png" alt=""><figcaption></figcaption></figure></div>

* **Message** — what the assignee reads before they respond. Workflow variables can be inserted into it.
* **Response type** — **Decision**, **Form** or **Acknowledge**:
    * **Decision** — the possible answers are listed under **Options** (**+ Add option**). Each answer can be reordered, configured or removed, and carries a tone such as **Positive** or **Negative** that colours the assignee's button. Additional input can be requested under **Also ask for** (**+ Add field**).
    * **Form** — the assignee fills in **Form fields** (**+ Add field**) and sends them with **Submit**. At least one field is required. Fields are listed as compact rows showing the field type, its label and a **required** / **optional** badge, and can be reordered, configured or removed.
    * **Acknowledge** — the assignee only confirms they have seen the task, with a **Got it** button.
* **Assignees** — shown as chips; **Add assignee** adds more people.
* **Notify by** — **In-app** is always on; **Email** can be added and covers the initial notice, reminders and escalation.
* **Timing** — when the task is due, and what happens if nobody answers. The settings are **Due** (required), **Reminder**, **Escalation** (**+ Add escalation**) and **If nobody answers** (**Interrupt the run**). A plain-English summary appears underneath, for example: "Due 2 hours after start, with a reminder 1 hour before. If nobody answers by then, the run is interrupted."
* **After it is answered** — for a **Decision**, choose **Continue** or **Interrupt** for each answer. Every other answer continues, and the answer is available as a variable.
* **Different path per answer** — **+ Add If / Else on the answer** adds an If / Else after the step, with one path per answer. An If / Else is no longer created automatically.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)9.png" alt=""><figcaption></figcaption></figure></div>

### 1.6 Workflows — If / Else redesign

* All branches are shown at once as cards, in evaluation order. Each card shows its **IF** / **ELSE IF** / **ELSE** badge, position, name, conditions and a summary of its actions.
* Conditional branches can be reordered by dragging; **ELSE** always stays last.
* Each branch has an **AND** / **OR** selector for combining its rules, shown from the second rule onwards.
* The **ELSE** branch can now be renamed.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)10.png" alt=""><figcaption></figcaption></figure></div>

### 1.7 Workflows — Parallel loops

A **Loop** can now run its iterations in parallel. The new **Execution mode** setting offers two options:

* **Sequential** — one iteration at a time, in the order of the rows.
* **Parallel** — all iterations at once. They must not depend on each other.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)11.png" alt=""><figcaption></figcaption></figure></div>

### 1.8 Artifacts — Markdown artifacts and creation with a file

* **Markdown type** — a new `Markdown` artifact type is rendered inline as formatted markdown in the preview.
* **Create with a file** — the **New Artifact** dialog adds an optional **Description** and **Upload file**. Picking a file creates the artifact together with its first version; without a file, the artifact is created empty as before.
* **File checks before upload** — invalid files are rejected immediately with an inline error:
    * Too large: "File is too large (max N MB)". The limit is 50 MB when creating an artifact and 200 MB when adding a version.
    * Wrong extension: "&lt;TYPE&gt; accepts &lt;extensions&gt;".
    * `Binary` artifacts accept any file.

> You can read more about this in the [Artifacts section](../artifacts.md).

### 1.9 Sharing — Admin access level

The **Share** dialog now offers a third access level for individual users and teams: **Viewer**, **Editor** and **Admin**. General access is unchanged and never grants Admin.

* **Admin** includes everything **Editor** allows, and also lets the user manage sharing: add or remove users and teams, change their access levels and change general access.
* Admin access does not allow deleting or archiving the entity. The user also still needs the workspace permission the owner would need, such as **Manage dashboards** to share a dashboard.
* On dashboards and applications, only the owner or a KAWA admin can make the entity private. For an Admin who is not the owner, **Apply** stays disabled once everything is restricted, and the dialog shows a notice such as "Only the owner can make this report private."
* In the **Share sheet** dialog, the switch of a view created by another user is now disabled, with the hint "Only the owner of this view can change its sharing." This also applies to the sheet's owner.
  Admin access is available for sheets, dashboards, data sources, workflows, skills, artifacts, applications and knowledge.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/release(1.37)12.png" alt=""><figcaption></figcaption></figure></div>

### 1.10 Administration — User delegation

A KAWA administrator can now let one user (the **delegate**) act on behalf of another user (the **delegator**), for example when a colleague takes over the work of someone who is away or has left. While the delegation is active, the delegate keeps their own access and also gets the delegator's:

* The delegator's private objects — sheets, views, dashboards, workflows and data sources — are visible and can be opened. The delegator's private folder appears as a separate root labelled with the delegator's name.
* The delegate can rename, delete, share and make private the delegator's objects, and edit their views with the same options as the delegator.
* Anything shared with the delegator, personally or through their teams, is available at the same access level.
* The delegator's workspace permissions are added to the delegate's own, and the delegate can work in the delegator's workspaces.
  Application-wide permissions, such as access to Generative AI and AI Chat, stay personal to the delegate. Objects the delegate creates while delegating are owned by the delegator and stay with them after the delegation ends.

Delegations are created and removed by an administrator with the `ReplaceUserDelegation` command; there is no screen for it in the KAWA UI. Several users can delegate to the same delegate, and a delegation is always one hop. An administrator cannot be a delegator, and an Explorer cannot be a delegate. Changes take effect on the delegate's next page load.

> You can read more about this in the [User delegation section](../08_00_administration/08_04_user_delegation.md).

### 1.11 Administration & connectivity

* **Databricks** — connections can now authenticate with OAuth. 

  > You can read more about this in the [Databricks native connection section](../10_00_architecture/databricks-native-connection.md).
* **AWS Secrets Manager** — can be used as KAWA's secret store.
* **ClickHouse 26.8 LTS** — supported. 

## 2. Improvements & Bugs fixes

### 2.1 Sheets & views

* Fixed multi-cell selection in grid and pivot views:
    * Cells hidden by a collapsed column group are no longer counted in the stats or copied.
    * Ctrl+C in the grid copies cells in grid order. An uneven selection now shows "Copy action is not allowed on multiple sections" instead of a misaligned block.
    * Ctrl+C now works on non-Latin keyboard layouts (e.g. Ukrainian) and with Caps Lock on.
* Improved pivot responsiveness after "Collapse all" and when resizing group headers on large pivots.
* Added **Duplicate view** to default views of sheets with editable data sources.
* Fixed the expression editor opened from Add fields being editable in application view mode.
* Fixed the primary chart view not refreshing after the sheet was updated from a breakdown view.
* Changed the default date filter Conditions operator from OR to AND.

### 2.2 Dashboards

* Fixed filters bound to control parameters showing values from the sheet control panel instead of the dashboard control panel.

### 2.3 Workflows

* Updated the Interrupt step wording to state what actually stops:
    * At the top level: "Stop the run".
    * Inside a loop: "Stop this iteration".
    * With the error toggle on: "Stop the run with an error".
    * New Interrupt steps are named "Interrupt".
* Fixed nested loops: a task inside an inner loop can reference the enclosing loop, and Run history now shows the nesting correctly.
* Added validation for task inputs bound to a task that is not reachable (inside a branch or loop the task does not run in), so the workflow cannot be saved.

### 2.4 Data sources & Python

* Fixed the data loader auto-increment becoming negative.
* Fixed an error when patching data in transformation data sources.
* The Python data loader now compresses Arrow uploads and raises a clear error when the data source name is already taken.
* `compute()` in kywy now attaches a request id, which can be printed on demand and is always printed when an exception occurs.

## 3. Patch releases (1.37.x)

### Patch 1.37.1

* **`OPTIMIZE ... FINAL` can skip the partitions that are already merged.** After a load, KAWA runs `OPTIMIZE TABLE ... FINAL` to deduplicate rows on the primary key. By default ClickHouse re-merges **every** partition of the table, including those already merged into a single part. On a very large table, this rewrites the whole table on every incremental load: for example, 15 minutes of a saturated server for a 1-billion-row table. Partitioning the table does not help on its own, because the statement still touches every partition.

  A new environment variable, `KAWA_CLICKHOUSE_OPTIMIZE_SKIP_MERGED_PARTITIONS` (default `false`), turns on the new behaviour. When it is set to `true`, every `OPTIMIZE` that KAWA runs carries `SETTINGS optimize_skip_merged_partitions=1`. This covers post-load, ingestion finalize, schema changes, composed loads and the force-deduplication command. A partition that is already merged into one part is skipped, so only the partitions touched by the load are rewritten. When the variable is unset or `false`, the statement is the same as before.

  **How to set it**: add `KAWA_CLICKHOUSE_OPTIMIZE_SKIP_MERGED_PARTITIONS=true` to the server environment and **restart KAWA**, because the variable is read at startup. It requires ClickHouse 20.12 or later. It works on single-node and clustered deployments, and it pays off most on large tables that are partitioned.

  **Checking it**: the startup log shows the mode in use:

  ```
  OPTIMIZE FINAL skips the partitions already merged into one part (KAWA_CLICKHOUSE_OPTIMIZE_SKIP_MERGED_PARTITIONS=true)
  ```

  When the variable is off, the line reads `OPTIMIZE FINAL re-merges every partition (KAWA_CLICKHOUSE_OPTIMIZE_SKIP_MERGED_PARTITIONS=false)`.

### Patch 1.37.2

**Server**

* **Health** — `GET /health` also reports the Python runner (`pythonRunner`) and the workflow engine (`workflow`): `OK`, `DISABLED` or `KO: …`. When the warehouse or the KAWA Postgres database fails, the page answers HTTP 503. It answered 501. A runner or an engine that is down does not change the status: read the body.
* **Version** — `GET /version` needs no login and lists what the server, the workflow engine and the Python runner were built from: version, commit, build date and pipeline.
* **Authentication** — an OIDC or OAuth2 configuration can take the role of a user from the identity provider's token. `rolesFromClaim` turns it on; `roleClaim` names the claim (a name or a dotted path such as `realm_access.roles`), and `adminRoleValue`, `builderRoleValue` and `explorerRoleValue` give the value that stands for each role. Nothing is defaulted: the four keys are required once `rolesFromClaim` is on.
* **Authentication** — with the `x-kawa-read-as-admin` header, a builder who holds the export permission of a workspace reads that workspace as an administrator does, on `GET` requests only. A release train uses it to save a workspace whole, including what other members built.
* **Sharing** — the server computes what an artifact, a dashboard or a view reads, and tells what the people it is about to be shared with would lack to use it (`POST /sharing-requirements/{entityType}/{id}`, for a user who can manage its sharing).
* **Model** — the server stores the semantic layer of sheets and data sources: column semantics, certification and deprecation status, governance and AI settings.
* **Databricks** — the tables of new data sources are named after the data source id, as on ClickHouse.
* **Databricks** — adding a column that the table already has is no longer an error. A data source whose column addition was interrupted can be completed.
* **Sheets** — several lookup columns that read the same sheet on constant keys are computed with one join on ClickHouse. The sheet was read once per lookup.
* **Sheets** — a grid with many lookup columns no longer fails on ClickHouse with "Query tree is too big".
* **Sheets** — the SQL of a view repeats fewer expressions, and `CONCAT` produces a shorter expression.
* **Formulas** — `NOT LIKE` keeps its negation. It was computed as `LIKE`.
* **Python** — the commands that start a Python script check the permission to run scripts before anything starts.
* **Security** — Jackson, Guava and lz4-java are upgraded to versions without known vulnerabilities.

**Workflow engine**

* **Database** — the engine creates its schema (the one named by `currentSchema` in `KAWA_WORKFLOW_JDBC_URL`) when it is absent. The first start failed until the schema was created by hand. The database and the account are still created by hand.
* **Version** — `GET /version` on the engine says what it was built from, and the start banner shows the same build.
* **Security** — Jackson and Guava are upgraded to versions without known vulnerabilities.

### Patch 1.37.3

**Server**

* **Workspaces** — a workspace can be made confidential with the `SetWorkspaceConfidentiality` command. Only its owner and its members reach it. An administrator who is not a member no longer sees it in the lists of workspaces, and can neither switch to it, read it nor change it; the `x-kawa-read-as-admin` header gives nothing there. The owner, a member who manages users or an administrator who is a member turns the switch on and off. A confidential workspace is private and cannot be made public.
* **Workspaces** — the switch removes what the administrator role gives. An administrator can still impersonate a member, or be made the delegate of one.
* **Artifacts** — an application can show its viewer the workflow forms that wait for them, and answer them on their behalf. `GET /artifact-api/user/tasks` lists the tasks (`workflowTag` narrows the list to some workflows), `GET /artifact-api/user/tasks/{id}` gives the description of a task and the fields of its form, and `POST /artifact-api/user/tasks/{id}/complete` sends the answers in `formData`. Only the tasks of the workspace of the artifact are served, never to an anonymous viewer, and the answers are checked against the form.
* **Sharing** — the sharing report (`POST /sharing-requirements/{entityType}/{id}`) lists, for each entity the artifact needs, the `actions` that would let the audience use it: `SHARE`, `ADD_DATA_SOURCE_EDITING_RULE` for a data source the artifact writes to, and `CONFIGURE_DATA_SOURCE_ROW_LEVEL_SECURITY` for a data source that denies all rows. Each action says whether the caller may take it (`hasPermission`), and each entity of `via` carries its `displayName`. The actions replace the `level`, `missing` and `isSatisfied` keys of a requirement.
* **Sharing** — `UpdateArtifactShareStatus` shares what the artifact needs along with the artifact. `dependencies` names the entities and the actions to take on each; `propagate` takes, on every other entity, each proposed action that the caller is allowed to take. Every right is checked before anything changes. Making an artifact private takes nothing back.
* **Monitoring** — on ClickHouse, a **Warehouse Tables** monitoring sheet has one row per table of the warehouse: its data source, workspace and creator; its engine, partitions, parts, rows and size; its last write; its last query and who ran it, and the queries and users of the last 30 days. It is rewritten every hour. It shows the tables that nobody reads and those whose data source was deleted.
* **Model** — `UpdateSheetColumn` and `UpdateDataSourceColumn` also set the description of a column, its default aggregation, its default filter, its attribute and its presence in the default view. `UpdateDataSourceColumn` sets the primary key of a LiveConnect data source. `GET /backoffice/extended-datasources/{id}` returns the data source with its effective semantic layer.
* **Users** — a user can store a personal colour palette with the `ReplacePrincipalPalette` command, whatever their role. It is returned in the `palette` of the user and does not replace the palette of the workspace.
* **Sheets** — a computation reads each sheet once and works out the type of each part of a formula once. Views on sheets with many lookup columns or long formulas are prepared faster.
* **Databricks** — a new file or database data source loads again. Its load failed with "loadingAdapterAbstractFactory expected for name=CLICKHOUSE but was null".
* **Formulas** — an apostrophe in a text literal is kept as one apostrophe. It was doubled.
* **Formulas** — a formula that chains 50 operands or more is computed again. It was no longer parsed on Java 25.
* **Formulas** — a conditional with two conditions or more keeps all of its branches when the server rewrites one of its parts.
* **Python** — a list or a time series of text keeps its values in an Arrow result. The texts came back empty.

**Workflow engine**

* **Errors** — a request that fails answers with its real status, such as 404 or 500. It answered 401.

### Patch 1.37.4

**Server**

* **Python** — the server reaches the Python runner again after the address of the runner changed. Scripts failed with "flight server is not healthy" until KAWA was restarted.
* **Monitoring** — the **Warehouse Tables** monitoring sheet is written again. Its hourly job failed as soon as a sheet had a computed column, and the sheet was not filled.
* **Data editing** — rows that leave different cells empty are written in one statement per batch. They were written one row at a time, which made loading many rows into an editable data source slow, most visibly on Databricks.
* **Sheets** — the SQL of a view reads the same from one computation to the next. Lookup columns filtered alike are computed with one sub-query; they were sometimes computed twice, depending on the server start.
* **Sheets** — a view on a sheet with many lookup columns or long formulas is prepared faster: formulas are parsed with less work, and the constant key of a lookup is read once per source column.
* **Users** — the appearance a user chooses (light, dark or system) is stored with their profile. `UpdatePrincipalContext` takes an optional `appearance`: `LIGHT`, `DARK` or `SYSTEM`. It is returned with the current user, and an unknown value is refused.

### Patch 1.37.5

**Server**

* **Workflows** — a new step, **Route by filters** (`FILTER_ROUTING`), sends the rows of one shared view down several routes, each with its own filters.
* **Workflows** — an export binds the columns of its step to the columns of its table by their declared tag. A table can be created before its workflow, and several workflows can write the same table.
* **Workflows** — a data source that is reset before each insert can be written by one export only. A second export is refused when the workflow is saved: each load would wipe the rows of the other.
* **Workflows** — a **Save Artifact** task inside a loop is refused when the workflow is saved. It belongs after the loop.
* **Workflows** — the run history gives the type of each task, so a step that was renamed is still shown as what it is.
* **Workflows** — a step starts sooner after the one before it. The fixed wait between two steps falls from about one second to about a quarter of a second.
* **Workflows** — an optional file variable can be left out when a run is started. The launch failed with "File parameter … is missing".
* **Workflows** — an empty text given to a child workflow reaches it, and a text that holds a quote, `<` or `&` is passed as written. The child failed with "Unknown property used in expression".
* **Workflows** — an export step reports on its own load. When two runs shared a pipeline, a run could report on the load of the other.
* **Workflows** — a lock is released when the action it protects fails. A failed deployment could block the next ones with "Could not acquire lock".
* **Formulas** — a new function, `ROUND_HALF_UP`, rounds a half away from zero: 2.5 gives 3, -2.5 gives -3 and 2.675 gives 2.68. `ROUND` is unchanged.
* **Formulas** — an integer next to a decimal in `IF`, `CASE`, `COALESCE`, `GREATEST` or `LEAST` is read as a decimal. The formula was saved, then failed when the sheet was opened.
* **Formulas** — `LIKE` keeps a `%` placed inside its pattern. It was stored escaped and matched nothing.
* **Formulas** — a rank, a running sum or a running count reads a lookup matched on a whole primary key. It read the lookup as empty.
* **Lookups** — a COUNT lookup on its own join key returns the count. It returned the key, as text.
* **Lookups** — a lookup or a mapping joined on a window function is computed. It was accepted, then failed when read.
* **Filters** — a date rule whose value is not a date is refused, when a filter is changed and when a view is created. The rule was dropped without a word and the view returned every row.
* **Filters** — on Snowflake and Trino, "contains", "begins with" and "ends with" match a value that holds `%` or `_` literally.
* **Cache** — a query is no longer served the cached result of another query that has the same hash.
* **Data editing** — a bulk insert binds at most 9,000 values per statement. A large insert into a wide table was refused by Databricks.
* **Scripts** — every change of the code of a script makes a new version, and an update keeps the description of the script.
* **Errors** — an error answer no longer carries the Java stack trace of the server. `STACKTRACE_IN_ERROR=true` brings it back; the server log keeps every trace.
* **AI** — the Anthropic client calls the model chosen in the AI settings. It called a fixed model, which Anthropic has retired.
* **Autopilots** — an autopilot can be created under the same tag in a second workspace.
* **Performance** — deleting an entity, or making it private, is faster on a server that holds many workspaces. The SQL of a view is written faster and reads the same from one computation to the next.

**Interface**

* **Workflows** — the **Route by filters** step: one shared view, and filters on each route. A route without a filter takes every row, and each route says what happens when it gets no row.
* **Workflows** — **Decide with AI** routes rows on the answers to a question, through a Route by filters step, and picks its input table in the action picker.
* **Workflows** — Run history shows a renamed Loop, Routing or Route by filters step by its type.
* **Sheets** — a linked panel filters by every selected row when the join is on a date, a date-time, a boolean or a list.
* **Sheets** — the **Add lookup** dialog no longer lists archived columns or the private columns of other users, and the **Edit lookup** dialog closes without an error.
* **Sheets** — a synonym inherited from the data source is no longer added a second time.
* **Sheets** — dragging the tabs of grouped views is more reliable.
* **Formats** — a number keeps its K, M, B or % unit in the French, Portuguese and German formats.
* **Secrets** — editing only the description of a secret keeps its stored value.
* **Sign-in** — a link opened while signed out is opened again after the login.
* **Dashboards** — in a slides dashboard, Space no longer skips slides.
* **Applications** — an application opened from another application starts on its own first page.

**Workflow engine**

* **History** — the details of a run give the type of each task (`taskType`). A process definition that cannot be read no longer fails the run details with an error 500: the run is listed without its task types.
