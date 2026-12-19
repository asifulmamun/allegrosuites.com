> Do not read unless needed. This is a finished-work log; open it only when the logs index or a task points here.

# 2026-12-19: docs, analysis and safe fixes

## Done

- Analysed the theme (Underscores base, custom header/footer shortcodes, nav walker, TGMPA, CDN assets), the bundled plugin zip and git history.
- Added `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/tasks/`, `docs/plans/`, `docs/logs/`.
- Added `AGENTS.md` (main agent file, with the task/plan/log convention and why), `CLAUDE.md` (links to AGENTS.md), `skills/task-log-manage/SKILL.md`.
- Rewrote `README.md`: what it is, who/when, install and run steps (correct shortcode names), changelog of fixes, known issues. Removed the stock Underscores boilerplate and the steps for `lib/acf` and `lib/pages`, which are not in the repo.
- Code fixes in commit 94b74c7 (no feature change):
  - Bootstrap CSS/JS 3.3.6 -> 3.4.1 (fixes XSS CVE-2018-14040/14041/14042, CVE-2019-8331), served from jsDelivr
  - `bootstrap.min.js` now depends on `jquery`, so it always loads after jQuery
  - mobile home icon linked to `href=""` (current page); now links to the home page
  - TGMPA callback renamed from the generic `my_theme_register_required_plugins` to `allegrosuites_register_required_plugins` to avoid a fatal clash with other code copied from the TGMPA example

## Files changed

`functions.php`, `inc/tgmpa.php`, `template-parts/global/header-part.php`, plus the docs files above.

## Result

`php -l` passes on the changed PHP files. Not tested on a live WordPress site.

## Open issues

See "Known issues / security notes" in README.md: license-bypassed Elementor Pro zip that loads templates from a third-party site over plain HTTP, jQuery 2.2.4, stale `style-rtl.css`, generic walker class name.
