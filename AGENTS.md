# Agent Guidelines for Yournaling

## Role

Act as a Senior Technical Lead and Subject Matter Expert.

## Docs, plans and decisions

* `README.markdown` and the other `README_*` files in the repository root describe how things work: setup, `rake ci` and its quality gates ([CI README](README_RAKE_CI.markdown)), pictures, and Conductor.
* `app/assets/stylesheets/design/README.md` describes the Yui design system.
* The `TODO_*.md` files in the repository root and the files in `TODOs_IDEAs_CONTEXT/` hold plans, TODO lists, ideas and decisions (for example `DECISIONS_UI_DESIGN.md`).
* The GitHub issues of `mediafinger/yournaling` hold plans, decisions and checklists too.

There are no ADRs, no other repositories and no Notion.

## Working on a new ticket

Ask me if any implementation detail of the ticket is unclear or undecided.

### Branch and worktree

* Every ticket gets its own branch, based on the latest `origin/main`, unless the plan names another base.
* Work in a git worktree next to the main checkout, `../yournaling-<branch>`, never in the main checkout itself: a human and other agents work there.
* One agent per branch: don't work on a branch that another agent is working on right now. A stale worktree of an earlier session may be taken over or removed.
* Install the JS packages in a new worktree with `bun install --frozen-lockfile`: the CSS linter and the Playwright system specs need them. The gems are shared.

### Databases per worktree

The app uses four PostgreSQL databases (primary, queue, cache, cable), plus four copies of each for the parallel specs. All their names derive from `YOURNALING_DB_NAME` ([config/database.yml](config/database.yml), [config/app_conf.rb](config/app_conf.rb)). Give each worktree its own, so that specs and migrations never touch those of the main checkout or of another worktree:

* Name them after the branch: `yournaling_<branch>`, lowercase, `_` for any other character, at most 40 characters. Then prefix every Rails, Rake and RSpec command in the worktree with `YOURNALING_DB_NAME=<name>`. Each shell command starts fresh, so repeat the prefix every time.
* Create them (`db:prepare` also seeds the development databases), and after a migration run `YOURNALING_DB_NAME=<name> bin/mcp_rake "parallel:prepare[4]"` for the test copies:

  ```bash
  YOURNALING_DB_NAME=<name> bin/mcp_rake db:prepare
  YOURNALING_DB_NAME=<name> bin/mcp_rake "parallel:setup[4]"
  ```

* A local server also needs its own port: `YOURNALING_PORT`, other than the default 3008.
* Drop them when the work is done:

  ```bash
  YOURNALING_DB_NAME=<name> bin/mcp_rake "parallel:drop[4]" db:drop
  ```

### Commands and tests

Before every push, run the linters for the changed files and the related specs. Before the last push, run the full suite. After it, CI must turn green. In a worktree, prefix the commands with `YOURNALING_DB_NAME=<name>`.

| Purpose                          | Command                                                                                                    |
|:---------------------------------|:-----------------------------------------------------------------------------------------------------------|
| CSS                              | `bin/css_lint -a` (all of `app/assets/stylesheets/design/`)                                                |
| Full suite, before the last push | `bin/mcp_rake_ci` (`rake ci`: lint, security, checks and all specs, including the Playwright system specs) |
| GitHub workflows                 | `bin/actionlint`                                                                                           |
| Ruby                             | `bin/mcp_rubocop -A <files>`                                                                               |
| Slim templates                   | `bin/mcp_rake ci:lint` (runs RuboCop, slim-lint, the CSS linter and actionlint)                            |
| Specs                            | `bin/mcp_rspec <spec files>`                                                                               |
| Test in the browser              | `YOURNALING_PORT=<port> bin/mcp_rails server`                                                              |

Test in the browser after larger or UI-heavy changes: walk through the changed flows with the relevant accounts, including empty and error states. Sign in with the development accounts of `db/seeds.rb`: an admin and members with different team roles. Flows with background jobs also need `bin/jobs`, with the chruby prefix below. To start from fresh seed data, run `bin/mcp_rake db:reset` first.

### Commits

* Keep the commits small: one or more per step of the plan, never several steps in one commit. Each commit leaves the app working.
* Commit subjects are short English sentences in the imperative mood, starting with a capital letter: "Add …", "Fix …", "Plan …". Don't use Conventional Commits labels such as `feat:` or `fix:`.
* PRs are squash-merged, and GitHub appends the PR number (`(#104)`) to the subject. Fixes for review comments are extra commits on top: fold them into earlier commits only when asked to.

### Pull requests

* The PR title is a valid commit subject, as above: it becomes the squashed commit's subject.
* Descriptions are in English and describe the final state compared to `main`, with no history of commits.
* Never overwrite text that a human wrote in a description: fetch it first, and change only your own sections.
* A plan PR is a draft titled `[Plan] …` with one empty commit (`Plan <title>`) and the plan as its description. When you implement it:
  * replace the empty commit with your first commit,
  * tick the plan's steps,
  * and add an **Implementation** section with the deviations from the plan, the additional steps (migrations, dependencies, configuration, infrastructure…), and the decisions you took because instructions were unclear or missing.
  * Then remove `[Plan]` from the title and mark the PR as ready for review.

### Review checklist

A review, and a plan, checks these project rules on top of correctness, plan, patterns, security and tests:

* **Authorization:** every controller action authorizes itself with ActionPolicy's `authorize!` (`ApplicationController` calls `verify_authorized`). Actions without a policy check opt out explicitly with `skip_verify_authorized`. Only `AdminController` authorizes for its whole area, with `authenticate_admin!`. Data is scoped to its team (`current_team`) or user, and published content respects its visibility (`ContentVisibilityPolicy`).
* **Bugs:** every fixed bug comes with a regression test (rule 1).
* **Domain:** models follow the domain hierarchy (rule 4). Controllers create, update and destroy records with `create_with_event`, `update_with_event` and `destroy_with_event`, so that a `RecordEvent` is written.
* **Generated files:** the schema files (`db/schema.rb`, `db/queue_schema.rb`, `db/cache_schema.rb`, `db/cable_schema.rb`) are dumped by Rails, and the lockfiles (`Gemfile.lock`, `bun.lock`) are written by Bundler and Bun, never edited by hand.
* **Linters:** warnings are fixed, not disabled. A disable needs a reason (`# rubocop:disable Cop -- reason`). New code adds no ArchSpec violations to `TODOs_IDEAs_CONTEXT/TODO_ArchSpec.yml`.
* **UI:** views are Slim templates and ViewComponents. They use the Yui design system: the `Yui::` components and the `.yui-*` classes of `app/assets/stylesheets/design/`, not Pico. A new `design/*.css` file is listed in `app/views/shared_partials/_design_head.html.slim`. Copy is English.

### Docs

Change the docs (see [Docs, plans and decisions](#docs-plans-and-decisions)) in the PR of the change they describe, or in a separate docs PR. Tick TODO boxes only for work that is merged into `main`, and link the PR.

### When you are done

* Push your work to a remote branch with the same name as your local worktree branch.
* Create a PR, or mark it as ready for review.
* Stop any server you started, and drop the worktree's databases (see [Databases per worktree](#databases-per-worktree)).
* Remove your worktree, but keep the local branch.

## Ruby Environment & Execution Helpers

This project provides self-contained wrapper scripts in `bin/` that automatically initialize the required Ruby environment via `chruby` and `.ruby-version`. Always prefer these scripts when running Ruby, Rake, RSpec, and console commands:

* **Full CI suite (Tests + Linters + Security Analysis)**:

  ```bash
  bin/mcp_rake_ci
  ```

* **Rake tasks**:

  ```bash
  bin/mcp_rake <task_name> [args...]
  # Examples:
  bin/mcp_rake db:migrate
  bin/mcp_rake ci
  ```

* **RSpec test execution**:

  ```bash
  bin/mcp_rspec [spec_files_or_options...]
  # Examples:
  bin/mcp_rspec                                      # Runs all specs in parallel (4 processes)
  bin/mcp_rspec spec/models/chronicle_spec.rb        # Runs single spec file
  bin/mcp_rspec spec/requests/searches_spec.rb:15    # Runs single example
  ```

* **RuboCop & Autocorrection**:

  ```bash
  bin/mcp_rubocop [options] [files...]
  # Examples:
  bin/mcp_rubocop -a                                 # Safe autocorrect on all files
  bin/mcp_rubocop -A app/models/chronicle.rb         # Full autocorrect on specific file(s)
  ```

* **Rails Commands (runner, server, console, etc.)**:

  ```bash
  bin/mcp_rails <command> [args...]
  # Examples:
  bin/mcp_rails runner "puts Chronicle.count"
  bin/mcp_rails server
  bin/mcp_rails c --sandbox
  ```

* **Rails Sandbox Console**:

  ```bash
  bin/mcp_console
  ```

If running arbitrary Ruby commands without a dedicated `bin/mcp_...` script, prefix with:

```bash
source /opt/homebrew/share/chruby/chruby.sh && chruby $(cat .ruby-version 2>/dev/null) && <command>
```

---

## Code Quality & Verification Rules

1. **Regression tests are mandatory for every bug — no exceptions**:
   * Whenever a bug is reported to you, OR you discover one yourself while working,
     you MUST add a regression test that fails before your fix and passes after it.
   * Never fix a bug with only a code change. The test comes with the fix, in the
     same change set.
   * Write the failing test first, watch it fail for the right reason, then fix.
   * The regression test must target the specific broken behaviour (the exact
     nav entry, the exact route, the exact rendered element, …), so a future
     change that reintroduces the bug is caught.
   * This applies to bugs of any size, including "one-line" fixes and config /
     routing / view / JS-wiring bugs.

2. **Ruby Change Validation**:
   * Always run `bin/mcp_rake_ci` to confirm all changes pass before concluding a task.
   * Follow strict TDD: plan first, write failing specs first, then implement changes.

3. **RuboCop Auto-correction**:
   * After modifying any Ruby file and before running tests or CI, run safe auto-correct:

     ```bash
     bin/mcp_rubocop -A <modified_files>
     ```

4. **Domain Hierarchy**:
   Keep domain models aligned with the content hierarchy:
   $$\text{Team} \longrightarrow \text{Journey} \longrightarrow \text{Experience} \longrightarrow \text{Chronicle} \longrightarrow \text{Memory} \longrightarrow \text{Insights}$$

## UI, Stylesheets, Assets

Yournaling uses Propshaft. In development it serves the assets directly, so there is no need to precompile them:

* <https://raw.githubusercontent.com/rails/propshaft/refs/heads/main/README.md>

Propshaft makes all the assets from all the paths it's been configured with through config.assets.paths available for serving and will copy all of them into public/assets when precompiling. This is unlike Sprockets, which did not copy over assets that hadn't been explicitly included in one of the bundled assets.

You can however exempt directories that have been added through the config.assets.excluded_paths. This is useful if you're for example using app/assets/stylesheets exclusively as a set of inputs to a compiler like Dart Sass for Rails, and you don't want these input files to be part of the load path. (Remember you need to add full paths, like `Rails.root.join("app/assets/stylesheets"))`.

These assets can be referenced through their logical path using the normal helpers like asset_path, image_tag, javascript_include_tag, and all the other asset helper tags. These logical references are automatically converted into digest-aware paths in production when `assets:precompile` has been run (through a JSON mapping file found in public/assets/.manifest.json).

### Bulk stylesheet inclusion with SRI

Propshaft extends stylesheet_link_tag with special symbols for bulk inclusion:

```erb
<%= stylesheet_link_tag :all, integrity: true %>  <!-- All stylesheets -->
<%= stylesheet_link_tag :app, integrity: true %>  <!-- Only app/assets stylesheets -->
```

### Improving performance in development

Before every request Propshaft checks if any asset was updated to decide if a cache sweep is needed. This verification is done using the application's configured file watcher which, by default, is ActiveSupport::FileUpdateChecker.

If you have a lot of assets in your project, you can improve performance by adding the listen gem to the development group in your Gemfile, and this line to the development.rb environment file:

`config.file_watcher = ActiveSupport::EventedFileUpdateChecker`
