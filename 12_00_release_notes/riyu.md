# Riyu

Release notes of Riyu, KAWA's AI co-builder. See [Riyu — AI co-builder](../riyu-ai-co-builder.md).

Riyu is delivered as one image. Each version is named after the tag of that image. The versions are listed newest first.

## 3.0.4

**Release candidate:** 3.0.4rc2, 31 December 2026. The final version is not released yet.

**New**

* **Guided build** — a new mode in the mode menu, to build a new process, or to replace, move or document an existing one. Riyu describes how the process works today and how it must work, proves its rules against the old results, and builds in KAWA only after you approve. It reads Excel, VBA, Alteryx and Oracle Forms files, and other formats through a script it writes. This is a first version.
* **Connectors** — a project has a **Connectors** tab: it lists the connections of the workspace to outside services, and **New connection** adds one. Riyu can then act in these services from the chat. Your administrator sets up connections in KAWA first.
* **Autopilots** — up to eight agents can share the items of a run, which makes long runs faster.
* **Autopilots** — a run starts from what the previous one left: its notes, the items not done and the findings still open.
* **Autopilots** — a flight plan can take its business date from the data instead of today's date.
* **Autopilots** — the page of a run shows everything the run recorded, such as the old and new values of a change, its reason, and why an action was refused.
* **Autopilots** — the AI allowance is checked while a run works. A run that uses it up is stopped and marked as incomplete. A new autopilot gets 150,000 tokens a day and 3,000,000 a month by default.
* **Autopilots** — in the chat, you can ask what an autopilot did, why a run stopped or what its report said.
* **Autopilots** — each figure an autopilot writes is traced to the data it read. The report of a run counts them under **Figures**, and lists those without a source with the explanation of the autopilot.
* **Autopilots** — a flight plan can have the time of a new row written for the autopilot, which has no clock and guessed it.
* **Autopilots** — only the people who can run an autopilot see its runs. The others read why, and whom to ask.
* **Projects** — **More**, then **Rename project**, changes the name of a project from its page.
* **Artifacts** — in the gallery of a project, **Others** groups the images, videos, archives and other files.
* **Models** — in the account menu, **Model** is one list, grouped by maker, with a description of each model.
* **Administration** — `GET /health` and `GET /version` answer for Riyu itself, without a login.
* **Command line** — the `kawa` command line of the agent carries the changes of kawa-dsl 3.0.4. See the [kawa-dsl release notes](python/kawa-dsl.md).

**Fixes**

* **Appearance** — a change between light and dark made in another tab is followed.
* **Themes** — an older theme that lacks some colors or text styles is completed when you edit it with Riyu.
* **Scripts** — the scripts Riyu writes open a sheet by its tag. A script failed when it was run by an autopilot or a person the sheet was not shared with.
* **Security** — a library of the image is upgraded to a version without known vulnerabilities.

## 3.0.3

**Release date:** 21 December 2026

From this version a Riyu image carries the version of the KAWA it is released with: `kawa-dsl:3.0.3`.

**New**

* **Autopilots** — an autopilot now operates one artifact by following a flight plan carried by its operating skill: the steps to do and the gates to clear, with the rows it may write and the workflows it may start. It used to be a read-only advisor.
* **Autopilots** — autopilots are kept in KAWA: each one acts under its own identity, and a person sees, edits or deletes it as KAWA shares it.
* **Autopilots** — **Access** lists what the autopilot needs and whether it has it, and **Fix** gives what is missing.
* **Autopilots** — **Flight plan** draws the plan, places the autopilot on the application graph with the permissions it needs, and replays a run on it step by step.
* **Autopilots** — **Run now** starts a run with your own KAWA rights (**Run as me**) or with the autopilot's (**Run as the autopilot**). Scheduled runs always use the autopilot's.
* **Autopilots** — an autopilot has its own daily and monthly AI allowance, and runs on **Quickest**, **Quicker** or **Harder**, or on a model picked from the administrator's list.
* **Autopilots** — the list of runs shows the tokens used, who started each run, whose rights it used and its model. A run's report folds by section and downloads as Markdown.
* **Autopilots** — a flight plan can name documents (a page, a PDF, an image) that the run reads.
* **Autopilots** — the creation wizard picks one artifact, then an operating skill written for it, or generates one with its flight plan. Operating skills carry an **Operating** badge.
* **Models** — where the administrator offers several models, each user picks the one Riyu runs on, in the account menu (**Model**) or on the model pill of the composer.
* **Chat** — the composer is simpler: **+** holds **Upload file**, **Use skill** and **Theme**, and one pill sets the mode and whether Riyu asks before a commit. **Pull from KAWA** and **Open in KAWA** are now in the display menu of the chat header.
* **Chat** — in a project, the chat header shows the project, and the chat title opens a menu to start a new chat or open another chat of the project.
* **Chat** — the chat pane can be widened up to 90% of the Building view.
* **Projects** — a project can be starred on its card, and the Projects page has a **Favorites** filter.
* **Projects** — in the page header, the name of the open artifact, skill or autopilot is a menu with a search, to switch to another one of the project. Browser tabs are named after the page.
* **Topology** — the Topology tab has an explorer: **Overview**, **Workflows** and **Resources** list what the workspace holds and show the direct connections of the selected item, beside the **Full graph**. A project has its own **Topology** tab, and **Open in KAWA** opens the selected item in KAWA.
* **Design** — a theme can be created and refined in a chat (**New theme**, then **Create with AI**), with the theme editor beside the conversation. An existing theme is changed the same way (**Edit**, then **Edit with AI**).
* **Design** — a theme can be installed from a `DESIGN.md` file (**New theme**, then **From DESIGN.md**), and the active theme is a pill in the composer, cleared in one click.
* **Artifacts** — an artifact Riyu builds can keep the files people upload as documents (labels, versions, sharing), follow the runs of an autopilot, and show figures computed by a formula or a lookup without saving a column.
* **Administration** — a KAWA administrator can run a **Smoke test** from the account menu: it checks the deployment end to end and shows each step as it passes or fails.
* **Sidebar** — Autopilots and Workflows are no longer listed in the sidebar. Autopilots are opened from their project.
* **Command line** — the `kawa` command line of the agent carries the changes of kawa-dsl 2.5.11 to 3.0.3. See the [kawa-dsl release notes](python/kawa-dsl.md).

**Fixes**

* **Performance** — Riyu no longer freezes for everyone on a deployment with many projects and open chats. Pages could stay on "Connecting…".
* **Autopilots** — runs are quicker and use fewer tokens, and a run that could not make one of its checks ends as **Incomplete** instead of as a success.
* **Chat** — a chat that is working, or waiting for the answer to a question, is no longer put to sleep as idle.
* **Chat** — while Riyu works, the Stop button becomes **Send** as soon as a message is typed, and an open question sits at the bottom of the conversation.
* **Files** — a file of an unknown type offers a download instead of showing unreadable text, a workbook follows the dark mode with its sheet tabs at the bottom, and the bullets of a PowerPoint preview display correctly.

## 2.5.9-3901

**Release date:** 3 December 2026

**New**

* **Design** — a theme can be drafted by AI from a public website or from an image (**New theme**, then **From website** or **From image**), and edited afterwards.
* **Skills** — a personal skill shows its versions and follows the publications of its Marketplace skill.
* **Command line** — the `kawa` command line of the agent carries the changes of kawa-dsl 2.5.9 and 2.5.10. See the [kawa-dsl release notes](python/kawa-dsl.md).

**Fixes**

* **Chat** — a reopened chat loads its whole history. A very long chat showed only its beginning.
* **Chat** — a question Riyu asked can still be answered after the computer was on standby.
* **Chat** — the queue of pending messages is simpler: it folds while a question is open, and the messages written meanwhile are sent together.
* **Performance** — one busy project no longer slows the others down. Pages could stay on "Connecting…".

## 2.5.8-3733

**Release date:** 27 November 2026

**New**

* **Files** — Word, Excel and PowerPoint files (`.docx`, `.xlsx`, `.pptx`) are previewed in the file browser, with zoom, and with sheet tabs for a workbook.
* **Design** — a theme can be created and edited on the Design page: from scratch, from the address of a website, or as a copy of a built-in theme. It holds the brand's colours, fonts, logos and images, in Light and Dark, with a live preview.
* **Design** — the active theme is applied to the HTML applications that Riyu generates.
* **Chat** — a message sent during a run is either queued or steers the run at its next step; the Send button chooses which. A message not delivered when a run is stopped shows as **Not sent**, with a **Send** action.
* **Errors** — an action that fails is reported in an error toast.

**Fixes**

* **Files** — long lines wrap in a file preview, and a PDF scrolls continuously.
