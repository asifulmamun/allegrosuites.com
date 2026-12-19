# allegrosuites (allegrosuites.com WordPress theme)

A custom WordPress theme for a hotel website (Hotel Beach Way, Cox's Bazar). It is built on the [Underscores](https://underscores.me/) starter theme. Pages are built with Elementor, and the theme provides a Bootstrap 3 header and footer as two shortcodes.

- **Made by:** Al Mamun ([@asifulmamun](https://github.com/asifulmamun))
- **When:** 19 to 27 June 2024 (23 commits)
- **Stack:** WordPress theme (PHP), Bootstrap 3.4.1, jQuery 2.2.4, Font Awesome, Elementor + Elementor Pro, Sass

More detail: [docs/analysis.md](docs/analysis.md), [docs/architecture.md](docs/architecture.md), [docs/structure.md](docs/structure.md). Agents start at [AGENTS.md](AGENTS.md).

## Requirements

- WordPress 5.4 or newer, PHP 7.4 or newer recommended (the theme header says PHP 5.6)
- Elementor and a licensed Elementor Pro (needed for Theme Builder)
- For editing styles only: Node.js and npm; for linting only: Composer

## Install and run

1. Download or clone this repo into `wp-content/themes/allegrosuites`.
2. In WordPress admin go to **Appearance > Themes** and activate **allegrosuites**.
3. A notice asks you to install the required plugins. Install and activate **Elementor**. For **Elementor Pro**, install your own licensed copy from your Elementor account (see Known issues about the zip in `lib/plugins/`).
4. Go to **Appearance > Menus**. Create the main menu and assign it to **Primary Menu**; create the footer menu and assign it to **Copyright Menu**.
5. Go to **Appearance > Customize > Site Identity** and set the logo and site title.
6. Create your pages (for example Home and Book), then in **Settings > Reading** choose "A static page" and pick the home page. The header's Book now button links to `/book`.
7. In **Templates > Theme Builder** create a Header and a Footer template. In each, add a full-width Shortcode widget:
   - header: `[allegrosuites_header_part]`
   - footer: `[allegrosuites_footer_part]`
   Set both to show on the entire site.
8. Open the site and check the menu, the mobile toggle and the footer.

## Editing styles

```bash
npm install
npm run compile:css   # sass/ -> style.css
npm run compile:rtl   # style.css -> style-rtl.css
npm run watch         # recompile on change
```

Custom header and footer styles are in `sass/layouts/_header.scss` and `sass/layouts/_footer.scss`.

## Linting (optional)

```bash
composer install
composer lint:php
composer lint:wpcs
```

## Changelog — fixes applied

- `94b74c7` (2026-12-19): Bootstrap CSS/JS updated from 3.3.6 to 3.4.1 (fixes XSS CVE-2018-14040, CVE-2018-14041, CVE-2018-14042, CVE-2019-8331), now served from jsDelivr.
- `94b74c7`: `bootstrap.min.js` now depends on jQuery, so it always loads after it.
- `94b74c7`: the mobile home icon linked to the current page (`href=""`); it now links to the home page.
- `94b74c7`: TGMPA callback renamed from `my_theme_register_required_plugins` to `allegrosuites_register_required_plugins`, so it cannot clash with other code that copied the TGMPA example.
- 2026-12-19: added docs, AGENTS.md, CLAUDE.md, task/log skill and this README. The old README steps for `lib/acf/` and `lib/pages/` were removed because those folders are not in the repo, and the shortcode names were corrected.

## Known issues / security notes

- **Modified Elementor Pro zip (high).** `lib/plugins/elementor-pro.zip` (Elementor Pro 3.19.2) is a license-bypassed copy. It fakes the license check and, when a library template is imported, downloads template content from a third-party site over plain HTTP with SSL checks turned off, so that site or anyone on the network path could inject content. It is also a paid product published in this public repo. Recommended: use a licensed Elementor Pro on the live site, replace any site that runs this copy, and remove the zip from the repo (and make the repo private if it should not be public). It was left in place so the theme's install flow does not change without the owner's decision. It also stays in git history.
- **jQuery 2.2.4.** The theme replaces WordPress's jQuery with 2.2.4, which has known XSS issues (CVE-2015-9251, CVE-2019-11358, CVE-2020-11022, CVE-2020-11023). It was chosen after a conflict with 3.7.1 slim, so moving to a newer full jQuery 3 build needs testing with Elementor and the menu first.
- **`style-rtl.css` is out of date.** It is the stock Underscores file. Run `npm run compile:rtl` before using the site in an RTL language.
- **Generic walker class name.** `Custom_Walker_Nav_Menu` could clash with a plugin that declares the same class. Renaming it is safe but was left as is.
- **Leftover Underscores metadata.** `package.json`, `composer.json` and `readme.txt` still use Underscores names; `_S_VERSION` is `1.0.0` while `style.css` says `2.4.0`.
- **CDN assets have no integrity hashes.** Bootstrap, jQuery and Font Awesome load from third-party CDNs without SRI.
- No secrets were found in the current files.

## Credits and license

Based on Underscores, (C) 2012-2020 Automattic, Inc. Licensed under GPL v2 or later (see [LICENSE](LICENSE)).
