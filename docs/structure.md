# Project structure

```
allegrosuites.com/
├── AGENTS.md                 Main agent guide
├── CLAUDE.md                 Points to AGENTS.md
├── README.md                 What it is, setup, changelog, known issues
├── LICENSE                   GPL v2
├── readme.txt                WordPress theme readme (Underscores text)
├── style.css                 Theme header + compiled styles (from sass/)
├── style-rtl.css             RTL styles (stock Underscores, not regenerated)
├── woocommerce.css           WooCommerce styles (from sass/woocommerce.scss)
├── screenshot.png            Theme screenshot (placeholder)
├── functions.php             Setup, menus, Custom_Walker_Nav_Menu, asset enqueue, includes
├── header.php                <head>, wp_head(), opens <body>
├── footer.php                wp_footer(), closes <body>
├── index.php, archive.php, single.php, page.php, search.php, 404.php,
│   comments.php, sidebar.php Stock Underscores templates
├── inc/
│   ├── class-tgm-plugin-activation.php   TGMPA library
│   ├── tgmpa.php                         Required plugins: Elementor, Elementor Pro
│   ├── custom-header.php                 Underscores custom header
│   ├── customizer.php                    Customizer tweaks
│   ├── template-functions.php            Body classes, pingback
│   ├── template-tags.php                 Post meta helpers
│   ├── jetpack.php                       Loaded only with Jetpack
│   └── woocommerce.php                   Loaded only with WooCommerce
├── template-parts/
│   ├── content.php, content-page.php, content-search.php, content-none.php
│   └── global/
│       ├── header-part.php   [allegrosuites_header_part] shortcode
│       └── footer-part.php   [allegrosuites_footer_part] shortcode
├── js/
│   ├── navigation.js         Underscores menu toggle
│   └── customizer.js         Customizer live preview
├── sass/                     Source styles (44 files)
│   ├── style.scss, woocommerce.scss
│   ├── abstracts/            mixins, variables (colors, columns, structure, typography)
│   ├── base/                 elements, typography
│   ├── components/           comments, content, media, navigation, widgets
│   ├── generic/              normalize, box-sizing
│   ├── layouts/              _header.scss, _footer.scss (custom), sidebar layouts
│   ├── plugins/              jetpack, woocommerce
│   └── utilities/            accessibility, alignments
├── languages/                allegrosuites.pot, readme.txt
├── lib/plugins/
│   └── elementor-pro.zip     Modified Elementor Pro 3.19.2 (see Known issues)
├── docs/
│   ├── analysis.md, architecture.md, structure.md
│   ├── tasks/index.md        Open tasks
│   ├── plans/index.md        Plans
│   └── logs/index.md         Finished-work logs (do not read unless needed)
├── skills/task-log-manage/SKILL.md   Task and log workflow
├── package.json, package-lock.json   node-sass, rtlcss, @wordpress/scripts
├── composer.json, composer.lock      PHPCS / WPCS, parallel-lint, wp-cli i18n
├── phpcs.xml.dist, .eslintrc, .stylelintrc.json
└── .gitignore                node_modules, vendor, maps, logs
```
