# Riyu

Release notes of Riyu, KAWA's AI co-builder. See [Riyu — AI co-builder](../riyu-ai-co-builder.md).

Riyu is delivered as one image. Each version is named after the tag of that image. The versions are listed newest first.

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
