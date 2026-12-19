# AGENTS.md

Main guide for AI coding agents working on **allegrosuites** (the allegrosuites.com WordPress theme).

## Project in one line

A custom WordPress theme for a hotel website (Hotel Beach Way, Cox's Bazar), built on the Underscores (`_s`) starter. Pages are built with Elementor; the theme supplies a Bootstrap 3 header and footer as shortcodes that Elementor's Theme Builder places on every page.

## Read first

- [docs/analysis.md](docs/analysis.md): what it does, quality notes, known issues.
- [docs/architecture.md](docs/architecture.md): how the theme, shortcodes, Elementor and TGMPA fit together.
- [docs/structure.md](docs/structure.md): full file map.
- [docs/tasks/index.md](docs/tasks/index.md) and [docs/plans/index.md](docs/plans/index.md): open work.

Do not read `docs/logs/` by default (see below).

## How to run

Copy the repo folder into `wp-content/themes/`, activate **allegrosuites**, install the required plugins from the admin notice, then add the `[allegrosuites_header_part]` and `[allegrosuites_footer_part]` shortcodes in Elementor's Theme Builder. Full steps are in [README.md](README.md).

## Rules

- Theme code: `functions.php` (setup, menus, nav walker, asset enqueue), `inc/tgmpa.php` (required plugins), `template-parts/global/header-part.php` and `footer-part.php` (the two shortcodes). The rest is stock Underscores.
- Styles: edit `sass/`, then `npm run compile:css` and `npm run compile:rtl`. Do not hand-edit `style.css` only; keep `sass/` and `style.css` in step.
- Escape every value you print (`esc_html`, `esc_attr`, `esc_url`). Prefix new functions, hooks and options with `allegrosuites_`.
- Front-end libraries come from CDNs in `allegrosuites_scripts()`. jQuery is replaced with 2.2.4 on purpose (see Known issues in README.md); test the header menu and Elementor widgets after any change there.
- `lib/plugins/elementor-pro.zip` is a modified (license-bypassed) copy. Do not update, extract or extend it; see README.md Known issues.
- No automated tests. Test by hand on a WordPress site: header menu and dropdowns, mobile toggle, Book now link, footer menu.
- Do not rewrite git history or force-push. Write docs and code comments in English.

## Docs, tasks, plans and logs (the release-log convention)

The owner uses the same convention in all their projects:

- `docs/tasks/` holds one file per task plus `docs/tasks/index.md`. Prepare frontend and backend tasks before starting work.
- `docs/plans/` holds larger designs, linked from `docs/plans/index.md` and from the tasks they create.
- When a task is finished it becomes a **log**: `docs/logs/YYYY-MM-DD-slug.md` (what was done, files, result, open issues), with a row added to `docs/logs/index.md`. Together the logs are the project's release log.
- Log files and the logs index start with a **"do not read unless needed"** header.

Why: tasks and plans keep the next agent focused on what is open; the logs keep a full history of what changed and why without anyone having to dig through git; and the "do not read" header stops agents from loading old logs into context on every run, which saves tokens. Open a log only when the index or a task points to it.

Future agents must keep this going: every finished task gets a log and an index row. Use the skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md).
