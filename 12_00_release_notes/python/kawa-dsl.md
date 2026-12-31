# kawa-dsl

`kawa-dsl` is the `kawa` command line. It keeps a KAWA workspace as files (TOML definitions, scripts, artifacts) and applies those files to a KAWA server: export, import, plan, commit and the release train.

```
pip install --upgrade kawa-dsl
kawa version
```

The versions are listed newest first. Each one lists what a user of the command line can see; internal changes are left out.

## 3.0.4

**Release candidate:** 3.0.4rc2, 31 December 2026 (`pip install kawa-dsl==3.0.4rc2 kywy==3.0.4rc2`). The final version is not released yet.

Connectors, the audit trail, `kawa artifact entities`, the formulas of a workflow step and the selection of an autopilot's runs need KAWA 3.0.4.

**New**

* **Connectors** — `kawa connector` acts in outside services (Slack, Gmail…) through the connections kept in KAWA: `connections`, `services`, `actions`, `guide`, `call`, `create` and `connect`.
* **Workflows** — a computed column with `scope = {workflow = "…", task = "…"}` belongs to one workflow step, and its formula reads the variables of the workflow with `WORKFLOW_VARIABLE('name', 'type')`. The step gives their values in `variables`. `kawa plan` refuses such a formula used anywhere else, and a variable without a value.
* **Playbooks** — `kawa plan` and `kawa check` verify the `check=` function of a playbook. `kawa check` also says when the installed kywy is too old to run it.
* **Artifacts** — `kawa artifact audit` searches the audit trail of the workspace by object, row, person, run or date, and `kawa artifact audit decide` records a decision.
* **Artifacts** — `kawa artifact schema`, `user`, `entities` and `documents`, and `kawa files metadata`, make the same calls as a page does.
* **Autopilots** — `kawa autopilots list` gives the autopilots with their schedule and last run, and `kawa autopilots metrics <tag>` the value of each metric run after run. `kawa autopilots runs` takes `--from`, `--to` and `--outcome`.
* **Autopilots** — `parallel = N` in a flight plan, from 1 to 8, shares the items of a run between several agents.
* **Autopilots** — `as_of` in a flight plan reads the business date from the data. Date filters can be relative to it, such as `lt = { as_of = -14 }`.
* **Autopilots** — a metric with `for = "<list>"` is read once per item.
* **Autopilots** — in a flight plan, `stamp = { <column> = { now = true } }` writes the time of a new row in a date or date and time column. A time sent by the agent is refused.
* **Autopilots** — `pilot` looks for each figure the agent writes in what the run read before. For a figure without a source, the agent says how it got it with `pilot figure`, and the report lists it under **Figures**. The text is never refused.
* **Autopilots** — reading the runs of an autopilot needs the right to run it.
* **Autopilots** — a run remembers: `pilot note` leaves a note to the next run, and `pilot issue` keeps a finding open until a later run closes it.
* **Autopilots** — a run records more: the reason of a write (`--why`), the old and new values of an update, and the certainty of a judgement (`--certainty`).
* **Autopilots** — `pilot validate --live` puts every check of the flight plan to a wrong value, without writing anything, and names those it could not prove.
* **Autopilots** — a new autopilot gets 150,000 AI tokens a day and 3,000,000 a month by default. It was 10,000 and 50,000, less than one real run a day.
* **Agent skills** — `build-kawa-artifact` 4.10.0: a page can read the audit trail, record a decision, show the formula of a column, select the runs of an autopilot and show where its figures come from.

**Fixes**

* **Autopilots** — `pilot run <workflow> key=value` sends the value as it is written. It was read as JSON.
* **Autopilots** — `pilot insert`, `update`, `delete`, `run` and `load` find their step when only one can take them: `--step` can be left out.
* **Autopilots** — a `pilot` command waits for the one before it to finish. It failed at once.
* **Autopilots** — a report that is too long is shortened in its longest lists. Its header and its text stay whole.

## 3.0.3

**Release date:** 21 December 2026

**Needs KAWA 3.0.** From this version kawa-dsl carries the version number of the KAWA it is released with: 3.0.3 follows 2.6.0. It is distributed under KAWA's proprietary licence; the versions up to 2.6.0 stay under the MIT licence.

**New**

* **Export** — `kawa export --all-data` also puts in the bundle the rows of every table a workflow writes. `kawa import --load-workflow-tables all`, or a list of datasource tags, empties each of those tables in the target and loads the rows of the bundle.
* **Export** — `kawa export --row-cap none` removes the limit of 100,000 rows per table, and `--row-cap <rows>` sets another one. The default is unchanged, and the warning of a table that is cut names the option.
* **Seed** — a new command, `kawa seed <bundle> --workspace-id=N --tables=<all|tag,tag>`, puts back the rows of the tables it names and changes nothing else. A table is an editable one or one a workflow writes. It lists the tables with their row counts and asks before it empties them; `--plan-only` stops there.
* **Train** — `kawa train save --all-data` commits the rows the workflows wrote with the tree, and `kawa train deploy <env> --load-workflow-tables <all|tag,tag>` loads them once the definitions are applied. The plan of the deploy names the tables with their row counts. Without these options no row is touched.
* **Artifacts** — an export keeps what an app says of a document it created: `kind`, `origin` and `[labels]` in the artifact's file. After an import, the app still finds its documents.
* **Autopilots** — an autopilot can name the model it runs on, `model_id`, next to its size. A run uses it while the deployment offers it, else the size.
* **Autopilots** — a flight plan names the artifacts its run reads in `[documents]`, and the run reads each one with `pilot fetch <name>`. A gate waits for that read as it does for a sheet, and the report lists it.
* **Agent skills** — `build-kawa-artifact` 4.6.5: an app keeps the files its users upload as documents (upload, labels, versions, sharing), and a page shows the history of an autopilot's runs.

**Fixes**

* **Import** — a bundle exported by a kawa-dsl older than 2.6.0 is imported as it is. Where an export step of a script that returns several tables named no `output`, the table is found from the columns of the step.
* **Sheets** — a sheet on a SQL datasource that reads tables written by workflows of the same commit is created in that commit. The commit stopped with `commit stuck`.
* **Access** — a block of `dsl/access.toml` whose entity is no longer in the tree is taken out by the plan and by `kawa pull`. Deleting a workflow, or renaming its export, made the plan refuse the file.
* **Removed** — `kawa sox` is removed. `kawa train` replaces it.

## 2.6.0

**Release date:** 15 December 2026

**Needs KAWA 3.0 or later.** With an older KAWA, stay on kawa-dsl 2.5.12 (`pip install kawa-dsl==2.5.12`).

**New**

* **Versions** — KAWA and kawa-dsl check each other when a command connects. A KAWA older than 3.0 stops the command with `This KAWA is older than kawa-dsl 2.6.0 needs. Upgrade KAWA, or install kawa-dsl 2.5.12.` A KAWA that needs a later kawa-dsl says which one. No option skips the check.
* **Access** — `dsl/access.toml` holds one block per entity, `[entities.<tag>]`, with `read`, `run`, `write` and `admin`. An entity with no block is private. `kawa pull` writes the file in blocks.
* **Access** — `run` says who runs a workflow, loads a datasource or runs an autopilot. Seeing one no longer gives the right to run it.
* **Access** — `rows` on a datasource says who reads its rows: `"everyone"`, `"nobody"`, or a list of teams and autopilots. Sharing a sheet or a dashboard shows it; the rows go to the readers of the datasource under it.
* **Access** — a file in the former layout is still read, and keeps what it gave: `read` on a workflow or an autopilot is applied as `run`, a skill it does not list stays read by everyone, an autopilot it does not list stays read and run by everyone. The plan says so in one line, and the next `kawa pull` rewrites the file in blocks.
* **Datasources** — a column of an editable datasource takes an editing constraint in `columns`: `allowed_values` on a text column, `min` and `max` on an integer or decimal one. `kawa plan` checks them, `kawa commit` sends them, `kawa pull` writes them back.
* **Views** — one grouping level can be made of several fields: a grouping entry with `fields = ["Country", "Sector"]`, and an optional `separator`, groups a grid, a dashboard table or a workflow compute step on the combination. In a workflow compute step, `kawa plan` refuses two grouping levels and gives the one-level line to write.
* **Smoke test** — `kawa smoke` proves that a deployed KAWA works end to end: health and versions, login, a datasource and a sheet read back by a query, the readers of its rows, a workflow with a Python step, an artifact and its API. It works in a workspace reserved for it and deletes what it created. `--json` prints one line per step; the exit code is 0 when every step passed.
* **Artifacts** — `kawa artifact autopilot list`, `runs <tag>`, `run <tag> <traceId>` and `events <tag>` read the runs of an autopilot through the artifact API, as a page does.
* **Autopilots** — `pilot fail <gate> '<reason>'` closes a gate as failed when its check could not be made or did not hold. The gates after it go on, the run still closes, and its report says what failed. A gate that blocks cannot be failed.
* **Autopilots** — in a flight plan, a judgement gate can name the sheets its finding is made from: `judgement = { reads = ["payments"] }`. The finding is accepted only after each of them was read.
* **Autopilots** — a flight plan rule can span rows: `unique_where`, `must_not_exist`, `must_exist_where`, `must_not_exist_where`, and `final`, a value an update never leaves. `unique` now also holds on an update. A `none` gate is cleared while its query finds no row, and is asked again when the run closes.
* **Autopilots** — `pilot validate --live` also puts each `unique`, `must_not_exist` and `final` rule to a write that breaks it, without writing anything, and names the rules it could not try.
* **Autopilots** — `pilot start` reads one row of each sheet the flight plan names. A sheet whose rows KAWA refuses stops the run there, in KAWA's words.

**Fixes**

* **Datasources** — `kawa plan` refuses a CSV file that holds a header and no data row, and says what to do: add a row, or declare the columns with their types, in which case the table is created empty. Such a file created a datasource with no column, and its load failed without a reason.
* **Files** — `kawa files put` keeps a `.zip` or a `.gz` as it was put. A zip was stored as its first CSV and a gz was unpacked.
* **Data editing** — `kawa patch` sends a number as a number, which a column with `min` or `max` requires.
* **Autopilots** — `pilot query` and `pilot describe` answer a sheet name the flight plan does not hold with the names it does hold.

## 2.5.12

**Release date:** 10 December 2026

**Fixes**

* **Data editing** — 2.5.11 did not work with KAWA 1.37.5 and before, which give adding and removing rows together: every plan proposed to give the row rights back, and a commit that changed who edits a datasource was sent without the key these servers read. 2.5.12 reads and writes both forms. If you declare data editing in `dsl/access.toml`, skip 2.5.11.
* **Data editing** — on KAWA 1.37.5 and before, a file that gives `add_rows` without `remove_rows`, or the reverse, is refused at plan: these servers take both or neither.

## 2.5.11

**Release date:** 10 December 2026

**New**

* **Autopilots** — an autopilot is a kind of the tree, like a sheet or a workflow: `dsl/autopilots/<tag>.toml` holds its operating skill, its schedule, its artifacts, its priority skills, its prompt and its model. `kawa plan`, `commit`, `pull`, `export` and `import` handle it.
* **Autopilots** — `dsl/access.toml` says what an autopilot reads and writes, and who the autopilot itself is shared with.
* **Autopilots** — `kawa autopilots runs <tag>` lists the runs of an autopilot, newest first, and `kawa autopilots run <tag> <trace-id>` shows one run with its steps and its report. Both take `--json`.
* **Autopilots** — `pilot` is the command an autopilot operates an artifact with. It follows the flight plan the operating skill carries (`references/autopilot.toml`): the items to deal with, the steps, the gates to clear before the run closes, the metrics to read and the rules on what is written. It records every call and writes the run's report.
* **Skills** — `kawa skills register` checks the flight plan of an operating skill against KAWA: its sheets, columns, datasources and workflows, and the parameters each run step passes. A plan that does not match is refused, with each mismatch named.
* **Sheets and datasources** — `scope_filters` declares filters that KAWA applies to every computation on a sheet (every view, widget and query), or, on a datasource, to every sheet built on it. Columns are named by tag. Removing the key clears the scope.
* **Data editing** — `dsl/access.toml` gives adding rows and removing rows apart, with `add_rows` and `remove_rows`. A file that still says `add_remove_rows` is read as both. Giving one without the other needs a KAWA later than 1.37.5.

**Fixes**

* **Data editing** — with a KAWA that grants adding and removing rows apart (later than 1.37.5), every plan proposed to give the row rights back, and a pull wrote a data editing entry for each datasource. Both are gone. With KAWA 1.37.5 and before, use 2.5.12: 2.5.11 breaks data editing there.
* **Commit** — `kawa commit` leaves alone what was given to an autopilot the tree does not hold, such as one created from Riyu since the last pull. `kawa pull` brings the autopilot and its grants into the tree.
* **Pull** — a pull keeps the `output` of every workflow that exports one table of a two-table step into a table another workflow also writes. It kept it for one workflow only, and the next commit of the other was refused.

## 2.5.10

**Release date:** 3 December 2026

**New**

* **Import** — `kawa import <bundle> --files-dir PATH` supplies the files of the file datasources of a bundle exported with `--no-data`. Without them, the import stops at the plan and names each missing file.
* **Import** — `kawa import <bundle> --empty-files` creates empty each file datasource whose file is neither in the bundle nor in `--files-dir`, so that its table, its sheet and what reads them are imported. The import names each file to put in place; `kawa commit` loads them afterwards.
* **Workflows** — a compute or a stack step can write a table that another workflow writes, when its export declares every column of the table with the table's own tags. This needs KAWA 1.37.5; on an older server the plan still refuses it and says why.
* **Export** — `kawa export` and `kawa pull` write every column a workflow export sends, each with its tag and its type.
* **Sheets** — MIN and MAX are accepted on a text column: in lookups, grids, pivots, charts, top filters and workflow operands.

**Fixes**

* **Import** — a workspace whose workflow reads, through a lookup, the sheet on a table it makes itself is imported. The commit stopped with "commit stuck".
* **Import** — a workspace whose export reads its own table back through a lookup is imported. This needs KAWA 1.37.5.
* **Import** — a workflow that fills several tables in a row, each step reading the table of the step before, is imported. So are tables that form a loop through stack steps.
* **Plan** — an archived lookup joined on a window formula no longer stops the plan when no live column reads it.
* **Plan** — a file that declares only part of the columns of an export no longer plans an update.

## 2.5.9

**Release date:** 30 November 2026

**New**

* **Import** — `kawa import <bundle> --workspace-id=N --reseed` replaces the rows of the editable datasources with those of the bundle. Their rows are deleted, then the bundle's are loaded; no definition changes. `--plan-only` shows the row counts first.
* **Import** — the rows of a bundle are also loaded into a datasource the target holds with no row, when the import applies a change. A datasource that holds rows keeps them.
* **Import** — each data file is named, with its number of rows, before it is loaded.
* **Export** — `kawa export --latest-skill-only --latest-artifact-only` carries only the latest version of each skill and each artifact.
* **Access** — `dsl/access.toml` says who edits the rows of an editable datasource, and which columns (`[data_editing.<datasource tag>]`).
* **Access** — a team can be given the admin level of sharing (`admin = [...]`).
* **Workflows** — a `loop` task runs its tasks once per row of a table, one row at a time or all at once.
* **Train** — `kawa train diff` lists what the development workspace holds that the open train does not. `--json` and `--exit-code` are for scripts.
* **Plan** — `kawa plan` lists first what `kawa commit` applies, then, apart, what differs on KAWA while its file is unchanged.
* **Plan** — the server validates new and changed formulas at plan, those of a new sheet included.
* **Plan** — a changed workflow names the tasks and the keys that differ.
* **Plan** — a warning names each formula that reads an archived column, and each `num_rows_limit` that is ignored.
* **Artifacts** — `kawa artifact user tasks` lists the workflow forms and approvals waiting for you, reads one, and completes it.

**Now refused at plan**

These were accepted, then failed at commit or at the next run. The refusal names the entity and the cause.

* **Datasources** — `editable = true` on a datasource of another kind.
* **Workflows** — an export without its table name, or two exports naming one table without the same tag.
* **Workflows** — an export that would change a table another workflow writes.
* **Workflows** — an export pointed at another step once it fills its table, or whose table loses its key.
* **Workflows** — an export column declared with another type than its step delivers, or with a new tag for a name its table already holds.
* **Workflows** — dropping or renaming a stacked column that an export declares.
* **Workflows** — a python step fed a column of another type than its script declares.
* **Workflows** — an input given to a child workflow that does not declare it, and dropping an input that a parent fills.
* **Workflows** — a chart task on a sheet that names a column by its display name, and a filter on a workflow variable that no step binds.
* **Sheets** — a new lookup declared with a number type KAWA does not store, a lookup joined on a column calculated from a window column, and a lookup filter without `enabled`.

**Fixes**

* **Commit** — `kawa commit <path>` records in git only the files it applied. Other pending changes were recorded without being applied.
* **Commit** — a delete the server refuses fails the commit and stays pending. It was counted as done.
* **Commit** — a workflow delete the server does not answer in time fails the commit and stays pending.
* **Commit** — on a clean tree, `kawa commit --delete` applies the deletions that `kawa plan` lists.
* **Commit** — after a commit that stops on an error, the next plan lists what the next commit applies.
* **Import** — a commit that fails during an import no longer leaves the datasources it created without their rows.
* **Export** — rows the key may not read are skipped and reported. They stopped the export.
* **Plan** — a formula that the server only rewrites in its own form no longer appears as changed.
* **Plan** — chart tasks, dashboard widgets, forms, routing branches and exports left as they were no longer appear as changed after a refresh.
* **Plan** — date rules, text filters, and filters written `filters = []` no longer appear as changed after a refresh.
* **Plan** — a workflow filter moved to another variable, and a `group_by` deleted from a compute, are planned changes. They were ignored.
* **Pull** — local files are put back byte for byte. A zip could come back corrupted.
* **Pull** — the local changes it sets aside and puts back are named.
* **Pull** — an archived artifact or skill leaves the tree.
* **Pull** — the columns of an export are named by their label, never by an internal id.
* **Workflows** — a workflow with a JOIN on a typed column can be saved again.
* **Workflows** — a compute on another task applies its grouping, its sorting and its filters.
* **Workflows** — a compute on another task takes its fields by the column names of that task.
* **Workflows** — steps nested in a routing or if/else branch keep their columns when the workflow is saved. The next run failed at the export.
* **Workflows** — a stacked column that is removed and added back keeps its identity, and the export keeps working.
* **Workflows** — a key column of an export table can be renamed in KAWA without blocking later saves of its workflow.
* **Workflows** — a new export table has the key order its definition declares.
* **Workflows** — an export that lost its `datasource_tag` gets the tag of its table back, not a new one.
* **Workflows** — a parent workflow hands its child a date, a date-time or a number as the value, not as its display text.
* **Workflows** — a change to the inputs of a child workflow also saves the workflows that call it.
* **Workflows** — a parent bound to an input that its child no longer has can be read and saved again. It blocked every command on the workspace.
* **Workflows** — a refused workflow creation no longer leaves hidden layouts and datasources behind. A table it leaves is listed by the plan, and `kawa commit --delete` removes it.
* **Charts** — scatter, pie and boxplot tasks written by `kawa pull` can be edited and committed. A scatter lost its axes; a pie or a boxplot stopped the commit.
* **Charts** — the name given to the grouping of a scatter chart reaches KAWA.
* **Run** — `kawa run workflow --wait` follows the run it started. It could report the success of the run before.
* **Run** — `kawa run workflow --wait` ends at once, with an error, when the run is interrupted.
* **Run** — when the wait reaches its limit, the message says the run goes on and how to follow it.
* **Run** — `kawa workflows status` and `kawa workflows logs` explain a run that failed to launch. They crashed.
* **Scripts** — `kawa scripts register` no longer reports a failure for a workflow that has an export.
* **Patch** — `kawa patch` works on a sheet moved to another datasource.
* **Patch** — `kawa patch` updates and deletes the rows of a table that has a key of its own.
* **Datasources** — a live connect waits for the first load of the datasource it reads.
* **Datasources** — a column added to the file of a file datasource keeps the tag that `kawa plan` gave it.
* **Sheets** — a text label that looks like a function, such as `'rank (1)'`, is accepted in a formula.
* **Sheets** — a lookup of a sheet into itself waits for the column its filter reads. It was created without its filter.
* **Sheets** — a lookup of another sheet's column is no longer refused as a circular dependency because a local column has the same tag.
* **Train** — `status`, `save`, `pull`, `diff` and the ticket edits read the remote first, and `save` refuses a train that is already merged.
* **Help** — `--help` on `plan`, `refresh`, `status`, `pull`, `list` and `checkout` prints the help instead of running the command.

## 2.5.8

**Release date:** 12 November 2026

* **Datasources** — the file of a file datasource is sent to the server in pieces. A large file on a slow connection no longer stops `kawa commit`, `kawa import` or `kawa train deploy` with "The write operation timed out".
* **Import** — every call of an import waits up to 300 seconds for the server, from the first one. The first calls waited 60 seconds, which stopped an import on a slow warehouse. `KAWA_READ_TIMEOUT_SECONDS` sets another value.
* **Sheets** — a lookup column filtered on a column that the same import or commit creates waits for that column. Its filter was left out, and the next plan reported a change.

## 2.5.7

**Release date:** 10 November 2026

**New**

* **Train** — only a KAWA administrator can deploy a train.
* **Train** — a saved train holds the whole workspace, whoever saves it, including what other members built.
* **Sheets** — a computed column is private to its author until its definition says `shared = true`.
* **Agent skills** — a second portable skill, `build-kawa-artifact-lite`, builds a read-only application page (grid, charts, filters) without access to a KAWA server.

**Fixes**

* **Import** — a deploy never copies the deployer's own secret values onto the target.
* **Import** — the artifact and skill versions published on the target are kept as its history.
* **Import** — text such as `NA` stays text when the rows of a bundle are loaded.
* **Export** — a table cut at the 100,000-row limit is reported, never cut silently.
* **Export** — a selective export keeps the file of each script it carries.
* **Sheets** — a declared default view is applied again after an import creates columns.
* **Train** — a save refuses files that the repository's `.gitignore` hides.

## 2.5.6

**Release date:** 5 November 2026

**New**

* **Import** — the rows of a bundle are loaded only into the datasources the import creates. A datasource that already exists on the target keeps its data.
* **Train** — a deploy needs an administrator's key, `--plan` included.
* **Access** — `kawa plan` and `kawa commit` are refused, with a clear message, when the key belongs to a user who cannot build in the workspace.

**Fixes**

* **Commit** — a datasource that reads a computed column not built yet waits for it instead of stopping the commit.

## 2.5.5

**Release date:** 4 November 2026

**New**

* **Live connect** — a live-connect datasource on a table managed by another KAWA workspace is addressed by that workspace's tag, so it follows from one environment to the next.
* **Train** — `kawa train deploy <env> --latest` deploys the last train merged on the trunk.
* **Train** — the trunk is never pushed by the tool, and the prefix of the train branches is configurable (`train_branch_prefix`).
* **Train** — the local page was rebuilt: setup check, connection check, pull, system health, and a light / dark switch.
* **Agent skills** — `build-kawa-artifact` 4.0.0 runs on its own, in one working directory.

**Fixes**

* **Datasources** — on create, the column type written in the definition wins over the type guessed from the data file.
* **Datasources** — two columns whose names differ only by case are kept as two columns.
* **Datasources** — the exported definition records how the server reads a data file.
* **Artifacts** — a workspace works without the large artifact payloads a checkout left on the server.
* **Sheets** — a created lookup column is found by its tag, never by its display name.

## 2.5.3

**Release date:** 2 November 2026

* **Commit** — a datasource written by a workflow and read by a sheet is created before the sheet.
* **Export** — the output datasource of a live workflow is never marked as deleted.
* **Artifacts** — artifact versions download four at a time.

## 2.5.2

**Release date:** 28 October 2026

* **Console** — the output is UTF-8 on every platform, Windows included.

## 2.5.1

**Release date:** 28 October 2026

* **Train** — an environment deploys the commit its predecessor tested: production deploys what UAT tested.

## 2.5.0

**Release date:** 28 October 2026

**New**

* **Train** — `kawa train`, the release train for one shared development workspace, with a local page. See [KAWA Train](../../kawa-flow/README.md).
* **Train** — every deploy records its start and its outcome on a dedicated evidence branch. A deploy that started and never finished holds its environment.
* **Workflows** — two AI tasks: `ai_mapping` (enrich data with AI) and `ai_classify` (decide with AI).
* **Artifacts** — a checkout leaves an artifact payload above 2 MiB on the server, applications excepted.
* **Agent skills** — `build-kawa-artifact` pulls the workspace and publishes the artifact by itself.

**Fixes**

* **Charts** — a sorted chart no longer receives a "top N" limit that its definition does not declare.
* **Apply** — a sheet or a datasource is matched with the server by its tag, never by its display name.
* **Datasources** — the record id of a datasource keeps its tag from one workspace to the next.
* **Commit** — a commit that stops after creating an entity leaves files whose delete works.
* **Train** — a deploy refuses a missing artifact payload before it changes anything.

## 2.4.6

**Release date:** 14 October 2026

**New**

* **Access** — access lives in one file, `dsl/access.toml`: who can read or write each entity, for everyone and per team.
* **Import** — `kawa import --append` adds a bundle to a workspace that holds other content. Only the entities of the bundle are created or updated.
* **Plugins** — `kawa plugin` packages one artifact, the sheets it reads and their editable datasources as an installable zip: `export`, `install`, `list`, `enable`, `disable`.
* **Parameters** — a control-panel parameter is addressed by its immutable tag.
* **Live connect** — a live-connect query addresses datasources by tag: `{{<datasource-tag>}}`.
* **Rollback** — an entity deleted on the target is brought back when the files describe it as live, so a workspace can be rolled back to an earlier version.

**Fixes**

* **Plan** — the plan lists the views deleted with a sheet and the datasources removed with a workflow.
* **Plan** — a deploy that stopped halfway can be run again on the same workspace.
* **Datasources** — a data load that outlives the wait no longer fails the commit; the plan says it is still loading.
* **Datasources** — a column removed from an editable datasource travels with the files.
* **Datasources** — a file re-upload keeps the primary key of a column whose name has an underscore.
* **Workflows** — a failed update leaves the workflow readable.

## 2.4.5

**Release date:** 29 September 2026

**New**

* **Workflows** — `interrupt_workflow` can stop the run in error: `throw_error = true` and `error_message`.
* **Commit** — an apply is up to 4.6 times faster on wide workspaces.
* **Flow** — `kawa flow` opens a local page with the map of environments, a check of each server's key and a first-run wizard. `kawa flow adhoc` deploys any commit into a new workspace.

**Fixes**

* **Export** — an export gives the same text every time, in every process.
* **Sheets** — an edit of an existing lookup is never ignored: a changed measure is applied, a changed target sheet is refused at plan.
* **Filters** — a filter written with keys that KAWA does not read is refused at plan instead of being applied as no filter.
* **Filters** — the aggregation of a date filter survives an import.
* **Datasources** — file timestamps load as UTC by default; the time zone is declared in the definition.
* **Workflows** — an email whose recipient is a variable, a join fed by another join and a sub-process nested in a branch are exported correctly.
* **Logs** — a failed workflow task shows the server's reason.

## 2.4.2, 2.4.3 and 2.4.4

**Release date:** 10 September 2026

**New**

* **Flow** — `kawa flow` promotes a workspace between environments from a Git repository: `init`, `doctor`, `seed`, `feature start`, `pull` and `deploy`.
* **Flow** — the environments are declared in `kawa-flow.yml`, with one API key per environment.
* **Flow** — a datasource can be overridden per environment, for instance as a live connect on production.

**Fixes**

* **Plan** — a name over 255 characters or a description over 1000 characters is refused before anything is applied.
* **Windows** — file writes are retried when an antivirus holds a lock.
* **Sheets** — a half-built sheet is picked up again by the next attempt instead of failing.
* **Workflows** — task ids are always long enough to show in the run history.

## 2.4.0

**Release date:** 6 September 2026

**New**

* **Workflows** — each task carries a stable `task_id`: a renamed task keeps its resources.
* **Scripts** — the pre-flight check warns on every `print()`, because its output is not in the run log.

**Fixes**

* **Connection** — every call to KAWA follows the same TLS settings.
* **Scripts** — registering a script updates the workflows that run it.
* **Artifacts** — the file extension decides the artifact type.
* **Workflows** — a script input column without a mapping is an error, not a silent gap.

## 2.3.0

**Release date:** 28 August 2026

* **Workflows** — `variable_referential`: named constants available to every task.
* **Export** — `--anonymize-data` works on Windows when a file is locked.

## 2.2.0

**Release date:** 27 August 2026

**New**

* **Immutable tags** — columns are addressed by their immutable tag everywhere: datasources, sheets, views, computed columns, dashboards, control panels and workflows. A renamed column keeps its references.
* **Export** — `--no-data` exports the definition only, `--anonymize-data` replaces every value and keeps the column types, `--no-deps` exports exactly the named entities.
* **Import** — `--create-workspace` imports into a new workspace, and `--test-stability` checks that the imported bundle exports to the same definition.
* **Import** — the plan is computed against what the target already holds.
* **Secrets** — a bundle carries the names of the secrets, never their values.
* **Datasources** — primary keys can be changed in place.
* **Agent skills** — portable agent skills, installed with `kawa agent-skill install`.
* **Commit** — a commit ends with one verdict line: `COMMIT OK`, `FAILED`, `CANCELLED` or `PENDING`.

**Fixes**

* **Import** — a second import of the same bundle finds nothing to do: no file is uploaded again, no column is archived twice.
* **Scripts** — scripts and their files are addressed by tag, not by name.
* **Workflows** — a workflow is saved again when a script it runs is registered again.

## 2.1.0

**Release date:** 10 August 2026

**New**

* **Transfer** — `kawa inventory` lists every entity with its tag, `kawa export --tags` exports the named entities with what they depend on, and `kawa import` applies a bundle to another workspace or server.
* **Artifacts and skills** — artifacts and skills are versioned entities of the workspace files.
* **Workflows** — `load_artifact` and `save_artifact` tasks.
* **Scripts** — `kawa scripts register` publishes a script; scripts, artifacts and skills share the same `init`, `register` and `checkout` commands.
* **Sharing** — artifacts and skills carry their access like every other entity.

**Fixes**

* **Commit** — a delete is retried when another user edits the entity at the same time.
* **Filters** — a filter on a boolean column accepts a value of another type.
* **Datasources** — the wait for a data load allows for slow warehouses.
