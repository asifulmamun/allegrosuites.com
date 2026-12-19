# Analysis

## What it is

`allegrosuites` is a WordPress theme made for a hotel website (the footer names Hotel Beach Way, Cox's Bazar; the repo is named after allegrosuites.com). It starts from the Underscores (`_s`) starter theme and adds:

- a Bootstrap 3 header (logo, primary menu with dropdowns, mobile toggle, Book now button) and footer (copyright line, copyright menu), each exposed as a shortcode
- a custom nav walker that adds Bootstrap `dropdown` / `dropdown-menu` classes
- two menu locations: `primary_menu` and `copyright_menu`
- TGMPA (TGM Plugin Activation) that asks the admin to install Elementor and Elementor Pro
- CDN-loaded Bootstrap 3.4.1, jQuery 2.2.4 and a Font Awesome kit

Page content and the site header/footer layout are built in Elementor; the theme templates (`header.php`, `footer.php`) only print `wp_head()` / `wp_footer()`.

## History

Made by Al Mamun (GitHub `asifulmamun`) between 19 and 27 June 2024, 23 commits. Created from Underscores on 19 June, header/menu work on 19-20 June, TGMPA and bundled Elementor Pro on 20 June, header/footer turned into shortcodes on 22 June, jQuery changes on 27 June.

## Quality notes

- Most PHP is stock Underscores and is fine. Custom code is small: `functions.php` (walker, enqueue), `inc/tgmpa.php`, two shortcode files.
- The nav walker class `Custom_Walker_Nav_Menu` is declared inside `allegrosuites_setup()` with a generic name.
- `package.json`, `composer.json` and `readme.txt` still carry Underscores names and text.
- `style-rtl.css` is the stock Underscores file and was not regenerated after the custom styles were added.
- `_S_VERSION` is `1.0.0` while `style.css` says `2.4.0`; the constant is used for cache busting.

## Security notes

- `lib/plugins/elementor-pro.zip` (Elementor Pro 3.19.2) is a license-bypassed copy. Its main file fakes license checks and, when a template is imported from the library, downloads template JSON from a third-party site over plain HTTP with SSL checks off. Anyone on that path, or that site, could inject content into the site. It is also a paid product published in a public repo.
- jQuery 2.2.4 has known XSS issues (CVE-2015-9251, CVE-2019-11358, CVE-2020-11022, CVE-2020-11023). It replaces WordPress's own jQuery.
- Bootstrap 3.3.6 XSS issues fixed in commit 94b74c7 by moving to 3.4.1.
- No secrets (passwords, keys, tokens) in current files. The Font Awesome kit id is public by design.

See README.md "Known issues / security notes" for what is still open.
