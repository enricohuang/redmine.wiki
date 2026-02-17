# Plugin Development Tutorial

This tutorial teaches you how to build Redmine plugins by creating a complete "Quick Notes" plugin. You'll learn the essential concepts including models, controllers, views, hooks, permissions, and database migrations.

## What We're Building

The Quick Notes plugin adds a simple note-taking feature to issues:
- Users can add colored sticky notes to issues
- Notes are displayed on the issue detail page
- Project-scoped permissions control who can view, add, edit, and delete notes
- Works with existing Redmine permission and module systems

![Issue page with quick notes](screenshots/plugin_issue_with_notes.png)

## Prerequisites

- Ruby 3.0+
- Redmine 5.0+ or 6.0+
- Basic knowledge of Ruby and Rails

## Part 1: Plugin Structure

### Creating the Plugin Directory

Plugins live in the `plugins/` directory at your Redmine root:

```bash
cd /path/to/redmine
mkdir -p plugins/redmine_quick_notes/{app/{controllers,models,views/quick_notes,views/hooks/redmine_quick_notes},config/locales,db/migrate,lib/redmine_quick_notes,assets/stylesheets}
```

### Plugin Directory Structure

```
plugins/redmine_quick_notes/
├── app/
│   ├── controllers/
│   │   └── quick_notes_controller.rb
│   ├── models/
│   │   └── quick_note.rb
│   └── views/
│       ├── quick_notes/
│       │   ├── _form.html.erb
│       │   ├── _quick_note.html.erb
│       │   ├── edit.html.erb
│       │   ├── index.html.erb
│       │   └── new.html.erb
│       └── hooks/
│           └── redmine_quick_notes/
│               └── _view_issues_show.html.erb
├── assets/
│   └── stylesheets/
│       └── quick_notes.css
├── config/
│   ├── locales/
│   │   └── en.yml
│   └── routes.rb
├── db/
│   └── migrate/
│       └── 001_create_quick_notes.rb
├── lib/
│   └── redmine_quick_notes/
│       ├── hooks.rb
│       └── issue_patch.rb
└── init.rb
```

### The init.rb File

The `init.rb` file is the entry point for your plugin. It registers the plugin with Redmine and defines its metadata, permissions, and modules.

```ruby
# plugins/redmine_quick_notes/init.rb
# frozen_string_literal: true

# IMPORTANT: Manually require controller and model files
# Redmine's plugin loader only adds lib/ to autoload paths,
# not app/controllers or app/models
require_relative 'app/models/quick_note'
require_relative 'app/controllers/quick_notes_controller'

# Plugin registration
Redmine::Plugin.register :redmine_quick_notes do
  name 'Quick Notes'
  author 'Your Name'
  description 'Add quick notes to issues without creating full journal entries'
  version '1.0.0'
  url 'https://github.com/your-username/redmine_quick_notes'
  author_url 'https://github.com/your-username'

  # Minimum Redmine version requirement
  requires_redmine version_or_higher: '5.0'

  # Project module - can be enabled/disabled per project
  project_module :quick_notes do
    # Define permissions
    permission :view_quick_notes, { quick_notes: [:index] }, read: true
    permission :add_quick_notes, { quick_notes: [:new, :create] }
    permission :edit_quick_notes, { quick_notes: [:edit, :update] }
    permission :delete_quick_notes, { quick_notes: [:destroy] }
  end
end

# Load hooks and patches
require_relative 'lib/redmine_quick_notes/hooks'
require_relative 'lib/redmine_quick_notes/issue_patch'

# Apply patches after Rails initialization
Rails.application.config.after_initialize do
  unless Issue.included_modules.include?(RedmineQuickNotes::IssuePatch)
    Issue.prepend(RedmineQuickNotes::IssuePatch)
  end
end
```

**Key Points:**
- Use `requires_redmine` to specify minimum version compatibility
- The `project_module` block creates a module that can be enabled per-project
- Permissions map controller actions to permission names
- Use `read: true` for view-only permissions

## Part 2: Database Migration

### Creating the Migration

Create `db/migrate/001_create_quick_notes.rb`:

```ruby
# frozen_string_literal: true

class CreateQuickNotes < ActiveRecord::Migration[7.2]
  def change
    create_table :quick_notes do |t|
      # IMPORTANT: Use type: :integer for foreign keys referencing
      # existing Redmine tables. Redmine uses integer primary keys,
      # but Rails 8+ defaults to bigint for references.
      t.references :issue, null: false, foreign_key: true, type: :integer
      t.references :author, null: false, foreign_key: { to_table: :users }, type: :integer
      t.text :content, null: false
      t.string :color, limit: 7, default: '#fffacd'

      t.timestamps null: false
    end

    add_index :quick_notes, [:issue_id, :created_at]
  end
end
```

### Running Migrations

```bash
bundle exec rake redmine:plugins:migrate
```

To rollback:

```bash
bundle exec rake redmine:plugins:migrate NAME=redmine_quick_notes VERSION=0
```

**Edge Case: Foreign Key Types**

Redmine's existing tables (`issues`, `users`, `projects`) use `integer` primary keys. Rails 8+ defaults to `bigint` for `t.references`. MySQL requires foreign key and primary key types to match exactly, so always specify `type: :integer` when referencing Redmine's core tables.

## Part 3: The Model

Create `app/models/quick_note.rb`:

```ruby
# frozen_string_literal: true

class QuickNote < ApplicationRecord
  belongs_to :issue
  belongs_to :author, class_name: 'User'

  validates :content, presence: true, length: { maximum: 1000 }
  validates :color, format: { with: /\A#[0-9a-fA-F]{6}\z/ }, allow_blank: true

  scope :recent, -> { order(created_at: :desc) }

  before_validation :set_default_color

  def self.default_color
    '#fffacd'
  end

  def editable_by?(user)
    return false unless user
    author_id == user.id || user.admin? || user.allowed_to?(:edit_quick_notes, issue.project)
  end

  def deletable_by?(user)
    return false unless user
    author_id == user.id || user.admin? || user.allowed_to?(:delete_quick_notes, issue.project)
  end

  private

  def set_default_color
    self.color = self.class.default_color if color.blank?
  end
end
```

**Key Points:**
- Use `class_name: 'User'` for the author association since the column is `author_id`, not `user_id`
- Always check permissions in model methods for authorization logic
- Use scopes for common query patterns

## Part 4: Patching Core Models

To add the `has_many :quick_notes` association to the `Issue` model, create a patch.

Create `lib/redmine_quick_notes/issue_patch.rb`:

```ruby
# frozen_string_literal: true

module RedmineQuickNotes
  module IssuePatch
    extend ActiveSupport::Concern

    # IMPORTANT: Use 'prepended' block, not 'included'
    # when using prepend to apply the patch
    prepended do
      has_many :quick_notes, dependent: :destroy
    end
  end
end
```

**Edge Case: `prepended` vs `included`**

When using `prepend` to apply patches (which is the modern Ruby pattern), use the `prepended` block for class-level declarations like `has_many`. The `included` block only works with `include`.

## Part 5: Routes

Create `config/routes.rb`:

```ruby
# frozen_string_literal: true

RedmineApp::Application.routes.draw do
  resources :issues, only: [] do
    resources :quick_notes, except: [:show]
  end
end
```

This generates nested routes:
- `GET /issues/:issue_id/quick_notes` - index
- `GET /issues/:issue_id/quick_notes/new` - new
- `POST /issues/:issue_id/quick_notes` - create
- `GET /issues/:issue_id/quick_notes/:id/edit` - edit
- `PATCH /issues/:issue_id/quick_notes/:id` - update
- `DELETE /issues/:issue_id/quick_notes/:id` - destroy

## Part 6: The Controller

Create `app/controllers/quick_notes_controller.rb`:

```ruby
# frozen_string_literal: true

class QuickNotesController < ApplicationController
  before_action :require_login
  before_action :find_issue
  before_action :find_quick_note, only: [:edit, :update, :destroy]
  before_action :authorize

  def index
    @quick_notes = @issue.quick_notes.recent.includes(:author)
  end

  def new
    @quick_note = QuickNote.new
  end

  def create
    @quick_note = QuickNote.new(quick_note_params)
    @quick_note.issue = @issue
    @quick_note.author = User.current

    if @quick_note.save
      flash[:notice] = l(:notice_quick_note_created)
      redirect_to issue_path(@issue)
    else
      render action: 'new'
    end
  end

  def edit
  end

  def update
    if @quick_note.update(quick_note_params)
      flash[:notice] = l(:notice_quick_note_updated)
      redirect_to issue_path(@issue)
    else
      render action: 'edit'
    end
  end

  def destroy
    @quick_note.destroy
    flash[:notice] = l(:notice_quick_note_deleted)
    redirect_to issue_path(@issue)
  end

  private

  def find_issue
    @issue = Issue.find(params[:issue_id])
    @project = @issue.project
  rescue ActiveRecord::RecordNotFound
    render_404
  end

  def find_quick_note
    @quick_note = @issue.quick_notes.find(params[:id])
  rescue ActiveRecord::RecordNotFound
    render_404
  end

  def quick_note_params
    params.require(:quick_note).permit(:content, :color)
  end
end
```

**Key Points:**
- Always set `@project` before calling `authorize` - Redmine uses it to check permissions
- Use `User.current` to get the logged-in user
- Use `l(:key)` for internationalized strings
- Use strong parameters with `permit`

## Part 7: Views

### The Form Partial

Create `app/views/quick_notes/_form.html.erb`:

```erb
<%%= labelled_fields_for :quick_note, @quick_note do |f| %>
  <p>
    <%%= f.text_area :content, rows: 4, cols: 60, required: true,
                    placeholder: l(:field_quick_note_content_placeholder) %>
    <em class="info"><%%= l(:text_quick_note_max_length, count: 1000) %></em>
  </p>

  <p>
    <label for="quick_note_color"><%%= l(:field_color) %></label>
    <%%= f.color_field :color, value: @quick_note.color || QuickNote.default_color %>
    <em class="info"><%%= l(:text_quick_note_color_hint) %></em>
  </p>
<%% end %>
```

### The Note Partial

Create `app/views/quick_notes/_quick_note.html.erb`:

```erb
<div class="quick-note" id="quick-note-<%%= quick_note.id %>" style="background-color: <%%= h(quick_note.color) %>;">
  <div class="quick-note-header">
    <span class="quick-note-author">
      <%%= avatar(quick_note.author, size: 16) %>
      <%%= link_to_user(quick_note.author) %>
    </span>
    <span class="quick-note-date"><%%= format_time(quick_note.created_at) %></span>
    <span class="quick-note-actions">
      <%% if quick_note.editable_by?(User.current) %>
        <%%= link_to l(:button_edit), edit_issue_quick_note_path(quick_note.issue, quick_note),
                    class: 'icon-only icon-edit' %>
      <%% end %>
      <%% if quick_note.deletable_by?(User.current) %>
        <%%= link_to l(:button_delete), issue_quick_note_path(quick_note.issue, quick_note),
                    method: :delete, data: { confirm: l(:text_are_you_sure) },
                    class: 'icon-only icon-del' %>
      <%% end %>
    </span>
  </div>
  <div class="quick-note-content">
    <%%= simple_format(h(quick_note.content)) %>
  </div>
</div>
```

**Security Note:** Always use `h()` to escape user content to prevent XSS attacks.

### New and Edit Views

Create `app/views/quick_notes/new.html.erb`:

```erb
<h2><%%= l(:label_add_quick_note) %></h2>

<p><%%= link_to l(:label_issue), issue_path(@issue) %> &raquo; <%%= @issue.subject %></p>

<%%= form_with model: @quick_note, url: issue_quick_notes_path(@issue), local: true do |f| %>
  <%%= render partial: 'form' %>
  <p>
    <%%= submit_tag l(:button_create) %>
    <%%= link_to l(:button_cancel), issue_path(@issue) %>
  </p>
<%% end %>

<%%= stylesheet_link_tag 'quick_notes', plugin: 'redmine_quick_notes' %>
```

![Add Quick Note form](screenshots/plugin_add_note_form.png)

## Part 8: View Hooks

Hooks let you inject content into Redmine's existing views without modifying core files.

### Defining the Hook Listener

Create `lib/redmine_quick_notes/hooks.rb`:

```ruby
# frozen_string_literal: true

module RedmineQuickNotes
  class Hooks < Redmine::Hook::ViewListener
    # Inject content after issue description
    render_on :view_issues_show_description_bottom,
              partial: 'hooks/redmine_quick_notes/view_issues_show'

    # Include stylesheet in page head
    def view_layouts_base_html_head(context = {})
      stylesheet_link_tag('quick_notes', plugin: 'redmine_quick_notes')
    end
  end
end
```

### The Hook Partial

Create `app/views/hooks/redmine_quick_notes/_view_issues_show.html.erb`:

```erb
<%% if @project.module_enabled?(:quick_notes) && User.current.allowed_to?(:view_quick_notes, @project) %>
  <hr />
  <div id="quick-notes-section">
    <h3>
      <%%= l(:label_quick_notes) %>
      <span class="quick-notes-count">(<%%= @issue.quick_notes.count %>)</span>
      <%% if User.current.allowed_to?(:add_quick_notes, @project) %>
        <%%= link_to l(:button_add), new_issue_quick_note_path(@issue),
                    class: 'icon icon-add quick-note-add-link' %>
      <%% end %>
    </h3>

    <div id="quick-notes-list">
      <%% @issue.quick_notes.recent.limit(5).includes(:author).each do |note| %>
        <%%= render partial: 'quick_notes/quick_note', locals: { quick_note: note } %>
      <%% end %>
    </div>

    <%% if @issue.quick_notes.count > 5 %>
      <p class="quick-notes-more">
        <%%= link_to l(:label_view_all_quick_notes, count: @issue.quick_notes.count),
                    issue_quick_notes_path(@issue) %>
      </p>
    <%% end %>
  </div>
<%% end %>
```

**Key Points:**
- Always check if the module is enabled: `@project.module_enabled?(:quick_notes)`
- Always check permissions: `User.current.allowed_to?(:view_quick_notes, @project)`
- Use `includes(:author)` to prevent N+1 queries

## Part 9: Internationalization

Create `config/locales/en.yml`:

```yaml
en:
  label_quick_notes: "Quick Notes"
  label_add_quick_note: "Add Quick Note"
  label_edit_quick_note: "Edit Quick Note"
  label_no_quick_notes: "No quick notes yet."
  label_view_all_quick_notes: "View all %{count} quick notes..."

  button_add_quick_note: "Add Quick Note"

  field_color: "Note Color"
  field_quick_note_content_placeholder: "Enter your note here..."
  text_quick_note_max_length: "Maximum %{count} characters"
  text_quick_note_color_hint: "Choose a background color for this note"

  notice_quick_note_created: "Quick note was successfully created."
  notice_quick_note_updated: "Quick note was successfully updated."
  notice_quick_note_deleted: "Quick note was successfully deleted."

  permission_view_quick_notes: "View quick notes"
  permission_add_quick_notes: "Add quick notes"
  permission_edit_quick_notes: "Edit quick notes"
  permission_delete_quick_notes: "Delete quick notes"

  project_module_quick_notes: "Quick Notes"
```

## Part 10: Stylesheets

Create `assets/stylesheets/quick_notes.css`:

```css
#quick-notes-section h3 {
  display: flex;
  align-items: center;
  gap: 0.5em;
}

.quick-notes-count {
  font-weight: normal;
  color: #888;
}

.quick-note {
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 0.75em;
  margin-bottom: 0.75em;
}

.quick-note-header {
  display: flex;
  align-items: center;
  gap: 0.5em;
  margin-bottom: 0.5em;
  font-size: 0.9em;
  color: #666;
}

.quick-note-author {
  display: flex;
  align-items: center;
  gap: 0.25em;
}

.quick-note-actions {
  margin-left: auto;
}

.quick-note-content p {
  margin: 0 0 0.5em 0;
}

.quick-note-content p:last-child {
  margin-bottom: 0;
}
```

## Part 11: Installation & Testing

### Installing the Plugin

1. Copy the plugin to `plugins/redmine_quick_notes/`
2. Run migrations:
   ```bash
   bundle exec rake redmine:plugins:migrate
   ```
3. Restart Redmine

### Verifying Installation

Go to **Administration > Plugins** to see your plugin:

![Plugin admin list](screenshots/plugin_admin_list.png)

### Enabling the Module

1. Go to your project's **Settings > Modules**
2. Check "Quick Notes"
3. Save

![Project modules](screenshots/plugin_project_modules.png)

### Configuring Permissions

Go to **Administration > Roles and permissions** and configure which roles can view, add, edit, and delete quick notes.

## Important Points for Developers

### 1. File Loading in Plugins

Redmine's plugin loader only adds `lib/` to Rails autoload paths. You must manually require controllers and models in `init.rb`:

```ruby
require_relative 'app/models/quick_note'
require_relative 'app/controllers/quick_notes_controller'
```

### 2. Foreign Key Types

Always use `type: :integer` when creating foreign keys to Redmine's existing tables:

```ruby
t.references :issue, foreign_key: true, type: :integer
```

### 3. Permission Checking

Always check permissions in controllers and views:

```ruby
# Controller - handled by authorize
before_action :authorize

# Views
<%% if User.current.allowed_to?(:add_quick_notes, @project) %>
```

### 4. Module Checking

Always check if your module is enabled before displaying content:

```ruby
<%% if @project.module_enabled?(:quick_notes) %>
```

### 5. Use Prepend for Patches

Modern Ruby prefers `prepend` over `include` for monkey patches:

```ruby
Issue.prepend(RedmineQuickNotes::IssuePatch)
```

### 6. Escape User Content

Always escape user-generated content to prevent XSS:

```erb
<%%= h(user_content) %>
<%%= simple_format(h(user_content)) %>
```

### 7. Database Compatibility

Test your plugin with SQLite, MySQL, and PostgreSQL. Each has slightly different behaviors with:
- Foreign key constraints
- Column types
- Index naming

## Common Pitfalls

1. **Forgetting to set @project** - The `authorize` method needs `@project` to check permissions
2. **Not restarting Redmine** - Changes to `init.rb` require a restart
3. **Using `included` with `prepend`** - Use `prepended` block instead
4. **Hardcoding strings** - Use `l(:key)` for all user-facing text
5. **Missing `type: :integer`** - Causes MySQL foreign key errors
6. **Not checking module enabled** - Your hook content will show even when module is disabled

## Uninstallation

1. Rollback migrations:
   ```bash
   bundle exec rake redmine:plugins:migrate NAME=redmine_quick_notes VERSION=0
   ```
2. Remove the plugin directory:
   ```bash
   rm -rf plugins/redmine_quick_notes
   ```
3. Restart Redmine

## Resources

- [Redmine Plugin API Documentation](https://www.redmine.org/projects/redmine/wiki/Plugin_Tutorial)
- [Redmine Hooks List](https://www.redmine.org/projects/redmine/wiki/Hooks_List)
- [Rails Guides](https://guides.rubyonrails.org/)
