# Architecture

## Runtime flow

1. WordPress loads `functions.php`.
   - `allegrosuites_setup()` (on `after_setup_theme`): text domain, theme supports, menus `primary_menu` and `copyright_menu`, and declares `Custom_Walker_Nav_Menu`.
   - `allegrosuites_scripts()` (on `wp_enqueue_scripts`): theme `style.css`, Bootstrap 3.4.1 CSS/JS (jsDelivr), jQuery 2.2.4 (code.jquery.com, replaces WordPress's jQuery, loaded in the footer), `js/navigation.js`, Font Awesome kit.
   - Requires the Underscores `inc/` files, `inc/tgmpa.php`, and the two shortcode files.
2. `inc/tgmpa.php` registers required plugins with TGMPA: Elementor (from wordpress.org) and Elementor Pro (from `lib/plugins/elementor-pro.zip`). The admin sees an install notice.
3. Elementor Theme Builder renders the site header and footer templates. Those templates contain the shortcodes:
   - `[allegrosuites_header_part]` -> `allegrosuites_header_part()` in `template-parts/global/header-part.php`: logo or site title, `primary_menu` rendered with `Custom_Walker_Nav_Menu`, Bootstrap mobile toggle, Book now link to `/book`.
   - `[allegrosuites_footer_part]` -> `allegrosuites_footer_part()` in `template-parts/global/footer-part.php`: copyright text and `copyright_menu`.
4. Page bodies come from Elementor. The Underscores templates (`index.php`, `page.php`, `single.php`, ...) are used only where Elementor does not take over.

## Styles

`sass/` compiles to `style.css` (`npm run compile:css`) and `style-rtl.css` (`npm run compile:rtl`). Custom header and footer styles live in `sass/layouts/_header.scss` and `_footer.scss`. `woocommerce.css` comes from `sass/woocommerce.scss` and is only used when WooCommerce is active.

## External dependencies

| What | Where loaded | Version |
|---|---|---|
| Bootstrap CSS/JS | cdn.jsdelivr.net | 3.4.1 |
| jQuery | code.jquery.com | 2.2.4 |
| Font Awesome | kit.fontawesome.com kit | kit |
| Elementor | wordpress.org via TGMPA | latest |
| Elementor Pro | bundled zip via TGMPA | 3.19.2 (modified) |
