# Labels

Redmine includes a built-in label/tag system for issues with colored badges. Labels are project-scoped, support multiple assignments per issue, and integrate into issue forms, detail views, list columns, and filters.

## Features

- **Colored Labels** - Create project-scoped labels with custom colors and automatic contrast text
- **Tag-Input Selector** - Modern autocomplete widget for adding/removing labels on issues, with inline label creation
- **Issue List Integration** - Labels available as a column and filter in issue lists (supports `is`, `is not`, `any`, `none` operators)
- **Bulk Edit** - Assign labels across multiple issues at once
- **CSV Export** - Labels included in CSV exports as comma-separated values
- **Project Settings** - Manage labels (create, edit, delete) from the project Settings tab

## Screenshots

### Issue Detail View

Labels are displayed as colored badges on the issue detail page.

![Issue detail view with labels](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/issue_show.png)

### Editing Labels on an Issue

A modern tag-input widget lets you add and remove labels. Click the **x** on a badge to remove it, or type to search and add labels.

![Tag-input label selector](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/issue_edit_labels.png)

### Autocomplete Dropdown

Clicking the input field shows a dropdown of available labels as colored badges. Already-assigned labels are excluded.

![Autocomplete dropdown](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/issue_edit_autocomplete.png)

### Inline Label Creation

Type a label name that doesn't exist yet, and a **+ Create** option appears. Clicking it creates the label via AJAX and assigns it immediately.

![Inline label creation](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/issue_edit_create.png)

### Issue List with Labels Column

Labels appear as colored badges in the issue list when added as a column.

![Issue list with labels column](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/issue_list.png)

### Label Management in Project Settings

Create, edit, and delete labels from the **Labels** tab in project settings.

![Labels settings tab](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/labels_settings.png)

### Label Form with Color Picker

Each label has a name and color. A live preview shows how the badge will look.

![Label form with color picker](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/labels/label_form.png)

## Usage

### Managing Labels

1. Navigate to a project's **Settings** page
2. Click the **Labels** tab
3. Click **New label** to create a label with a name and color

### Assigning Labels to Issues

1. Edit an issue (or create a new one)
2. In the **Labels** field, click the text input and type to search existing labels
3. Select a label from the autocomplete dropdown to assign it
4. To create a new label on the fly, type a name that doesn't exist and select the **+ Create 'name'** option
5. Click the **x** on any label badge to remove it

### Filtering Issues by Label

1. On the issue list, click **Add filter** and select **Labels**
2. Choose an operator (`is`, `is not`, `any`, `none`) and select labels to filter by

### Adding Labels as a Column

1. On the issue list, click **Options** and add **Labels** to the selected columns
2. Labels appear as colored badges in the list

## Permissions

| Action | Permission |
|--------|-----------|
| View labels on issues | View issues |
| Add/remove labels on issues | Edit issues |
| Create labels inline from issue form | Edit issues |
| Create/edit/delete labels in settings | Manage labels |

## REST API

Labels are accessible via the REST API. See [[Labels-REST-API]] for details.
