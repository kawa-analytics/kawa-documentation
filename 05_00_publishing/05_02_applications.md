---
title: Applications
parent: Reporting and Publishing
nav_order: 23
---

# Applications

Applications in KAWA let you create and deploy full-featured web apps directly on your datasets, using Views, Dashboards, Slides and Docs as pages. Each page can be customized to control user interactions such as filtering, sorting, grouping, and deploying/folding nodes. KAWA Applications make it quick and simple to turn raw data set into tailored interfaces that speed up work and help you make better decisions.

## 1. Creating applications

To create a new application, go to the Applications section and click on (+ Application).

<div data-with-frame="true"><img src="../.gitbook/assets/application1.png" alt=""></div>

The next step after clicking the + Application button is to choose the sheets that your application will be based on. Keep **Add default grid as pages for selected sheets** on to create a View page from the default grid of each selected sheet.

<div data-with-frame="true"><img src="../.gitbook/assets/application2.png" alt=""></div>

## 2. Editing applications

Once your application is created, you’ll arrive at the Page Editor, which is organized into four main areas:

<div data-with-frame="true"><img src="../.gitbook/assets/application4.png" alt=""></div>

### 2.1 Left Sidebar (Navigation)

The left sidebar lets you fully control your application’s structure:

#### a. Application Title & Rename

* Your application’s name appears at the top.
* Click the pencil icon next to the title (e.g. “Events App”) to rename it in place.

#### b. Add New Pages

Click the **+** button next to the application title and choose the type of page to add:

* **View**: a view of one of the application's sheets.
* **Dashboard**: a free canvas of widgets, with unlimited height.
* **Slides**: a set of fixed-size slides with widgets, similar to PowerPoint.
* **Doc**: a document-style page that combines formatted text and widgets.

To learn more about dashboards, slides and docs, see [Reports](05_01_reports.md).

<div data-with-frame="true"><img src="../.gitbook/assets/application5.png" alt=""></div>

#### c. Manage Existing Pages

* Each page (e.g. “events”, “orders”, “% of sales per segment”) is listed below the title.
* Click the three-dot kebab menu ⋮ on any page to Rename or Delete it.

#### d. Reorder Pages

* Drag any page up or down the list to change its position.
* The sidebar—and your app’s navigation—will update immediately to reflect the new order.

### 2.2 Main Canvas (Content Area)

Renders your active page - whether it’s a view, dashboard, slides or doc - in a live, fully interactive workspace.

Above it, the toolbar gives you one-click access to:

* Configure: after clicking the Configure button, the Add new control panel opens from the right side of the screen. You can read more about this in the [Control Panel](../02_00_modeling/02_01_control_panel.md) section.
* Added active Controls.

Within the canvas itself, users can filter, sort, group, collapse/expand nodes, and even edit records directly. Which of these features are available at any moment depends on your settings in the Right Sidebar (Page Settings): toggling off “Add/Remove filters” removes the **Filters** and **Top** buttons from the toolbar and the filter icon of each column, and blocks the creation of new filters, and disabling the "Change Aggregation" feature will prevent you from changing the aggregation of each column. In this way, every control on the canvas reflects the toggles you choose, ensuring that the page’s behavior always matches your configuration.

### 2.3 Right Sidebar (Page Settings)

Provides on/off toggles and text fields to customize the active page. The right sidebar offers context-sensitive controls for tweaking the active page. Depending on whether you’re editing a View, Dashboard, Slides or Doc, you’ll see options to rename the page, turn on or off interactive features (like filtering, grouping or changing data in the grid), adjust aggregation and field visibility, and configure other page-specific behaviors. Use these settings to fine-tune both the look and functionality of each page in your application.

<div data-with-frame="true"><img src="../.gitbook/assets/application6.png" alt=""></div>

<div data-with-frame="true"><img src="../.gitbook/assets/application7.png" alt=""></div>

### 2.4 Header (Page Toolbar)

Above the canvas, the header gives you quick access to global page actions:

#### a. Sheets

Delete or add the underlying data source for this page.

<div data-with-frame="true"><img src="../.gitbook/assets/application8.png" alt=""></div>

#### b. Share

Adjust who can access the application. In the **Share application** dialog, add people, AI agents or teams, give each one the **Viewer**, **Editor** or **Admin** level, and set the **General access** for the workspace. See [Sharing Apps](../08_00_administration/08_01_permissions.md#id-2.4-sharing-apps).

<div data-with-frame="true"><img src="../.gitbook/assets/application9.png" alt=""></div>

#### c. Done

When you’ve finished configuring, click Done in the top-right corner to save and exit the editor.

## 3. Viewer Mode

KAWA will save your changes and automatically switch from the editor into Viewer Mode, displaying the production-ready interface of your application.

<div data-with-frame="true"><img src="../.gitbook/assets/application11.png" alt=""></div>

In Viewer Mode, your team sees the clean, final version of the app—no editing tools, just the controls you’ve exposed:

### 3.1 Left Sidebar

#### a. App Title:

Shows your application’s name.

#### b. ⋮ Menu:

Next to the title. **Edit application** opens the Page Editor (it is disabled if you cannot edit the application). **Go to home page** returns to the Home - Applications page. On a shared application, the menu also offers **Revert changes**, which goes back to the last published version.

#### c. Page List:

Navigate between all published pages (Views, Dashboards, Slides, Docs) in the order you defined.

### 3.2 Main Canvas (Content Area)

* Renders the selected page (view, dashboard, slides or doc) in a fully interactive layout. The data is read-only unless data editing is enabled in the page settings (**Patch data in grid** or **Edit data in grid**, depending on the data source).
* Users can filter, sort, group, collapse/expand nodes, and drill down into details according to the toggles you enabled during editing.

This Viewer Mode is what your end users will interact with day-to-day: a streamlined, secure interface for exploring data without any editing distractions.

#### a. Exploration mode

The Explore button (binoculars icon) in the toolbar opens a menu with three ways to explore the data of the page: **Explore in grid**, **Explore in chart** and **Explore in pivot**. The button is available when **Explore view** is on in the page settings.

<div data-with-frame="true"><img src="../.gitbook/assets/application14.png" alt=""></div>

Your choice opens in **Exploration mode**, without changing the page. Click **Save** to keep it as an exploration view, or **Cancel** to return to the page. For example, **Explore in chart** lets you ask a question to get a chart, or build one yourself in **Chart configuration**.

<div data-with-frame="true"><img src="../.gitbook/assets/application16.png" alt=""></div>
