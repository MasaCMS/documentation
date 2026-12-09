---
layout: default
title: Customizing MasaBootstrap5
nav_order: 2
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/customizing-masabootstrap5/
---

# Customizing MasaBootstrap5

[MasaBootstrap5](https://github.com/MasaCMS/MasaBootstrap5) is the default theme of Masa CMS. It is based on [Bootstrap 5](https://getbootstrap.com/) and [Font Awesome](https://fontawesome.com/). Many sites start by copying it and changing the styles and templates. This page explains how the theme is organized and how to build its CSS.

## Make your own copy

When Masa CMS starts and finds no theme at all, it downloads MasaBootstrap5 into `themes/default`. Instead of changing that folder, copy it:

1. Copy `themes/default` to a new folder, for example `themes/mysite`. Use only letters, numbers, hyphens and underscores in the name.
2. Select the new theme in **Site Settings → Edit Settings → Basic → Theme**. See [Site settings: Theme](/managing-masa/site-settings/theme/).
3. Reload the application, because the theme has an `eventHandler.cfc` and a `config.xml.cfm`.

Keeping the original makes it easy to compare your theme with newer versions of MasaBootstrap5.

## What's in the theme

| Directory or file | Contents |
| --- | --- |
| `assets/` | The compiled CSS (`css/styles.css`, `css/styles.min.css`), JavaScript (`js/theme.js`) and Font Awesome fonts. These files are included, so the theme works without building. |
| `scss/` | The SCSS sources of `assets/css/`. See [Change the styles](#change-the-styles). |
| `templates/` | The layout templates. See [Layout templates](#layout-templates). |
| `templates/inc/` | Parts shared by the layout templates. See [Template parts](#template-parts). |
| `templates/components/` | Templates for components. `example.cfm` shows the basic structure. |
| `content_types/page/` | The body output for content of type Page: title, release date, credits, tags, categories, associated image and the body. See [Theme modules and content types](/theme-development/theme-modules-and-content-types/). |
| `modules/` | Theme modules. `collection/layouts/` adds the `cards` and `custom` layouts to the Collection module. |
| `js/editor/` | Styles and templates for the content editor. See [Editor styles](/theme-development/editor-styles/). |
| `resource_bundles/` | Translations (`en.properties`). See [Resource bundles](/theme-development/resource-bundles/). |
| `images/` | Images used by the theme. |
| `config.xml.cfm` | Registers the `carouselimage` image size. See [Theme configuration](/theme-development/theme-configuration/). |
| `contentRenderer.cfc` | Bootstrap 5 classes for the markup Masa CMS generates, plus the theme's own methods. See [Styling module output](/theme-development/styling-module-output/). |
| `eventHandler.cfc` | An empty event handler with a commented example. |
| `package.json`, `gulpfile.js` | The build setup. See [Build the CSS and JavaScript](#build-the-css-and-javascript). |

## Layout templates

| Template | Layout | Display regions used |
| --- | --- | --- |
| `default.cfm` | Includes `two_column_SL.cfm` | 1, 2 |
| `home.cfm` | Carousel, full-width region, body | 1 (below the carousel), 2 (below the body) |
| `one_column.cfm` | Body only | 2 |
| `two_column_SL.cfm` | Sidebar on the left | 1 (sidebar), 2 (below the body) |
| `two_column_SR.cfm` | Sidebar on the right | 2 (below the body), 3 (sidebar) |
| `three_column.cfm` | Sidebars on both sides | 1 (left), 2 (below the body), 3 (right) |
| `blank.cfm` | Only the body, without `<html>`, `<head>` or `<body>` | none |

The display regions match the three regions every new site has: 1 "Left Column", 2 "Main Content" and 3 "Right Column".

`blank.cfm` outputs no `</head>` or `</body>` tag, so Masa CMS cannot add its CSS and JavaScript to it. Use it for content that is loaded into another page, not for full pages.

## Template parts

Each full-page layout template is built from the parts in `templates/inc/`:

| File | Contents |
| --- | --- |
| `html_head.cfm` | The `<head>`: meta tags, page title, Masa CMS base styles (`outputMuraCSS()`), the theme CSS and RSS feed links |
| `navbar.cfm` | The Bootstrap navbar with the primary navigation (`dspPrimaryNav()`) |
| `breadcrumb.cfm` | The breadcrumb trail (`dspCrumbListLinks()`) |
| `footer.cfm` | The page footer |
| `html_foot.cfm` | The theme JavaScript (`assets/js/theme.js`) |

{: .screenshot-title }
> How MasaBootstrap5 builds a page
>
> **Show:** A content page that uses the `two_column_SL.cfm` template (the default), in a desktop browser window, with a module placed in the left sidebar and one below the body. Not logged in, so the front-end toolbar is not visible.
>
> **Annotate:** Draw a box around each part and label it with the file or method that renders it: "`inc/navbar.cfm`", "`inc/breadcrumb.cfm`", "`m.dspObjects(1)`" (left sidebar), "`m.dspBody()`" (title and body), "`m.dspObjects(2)`" (below the body) and "`inc/footer.cfm`".
>
> **Save as:** `/assets/05_theme-development/customizing-masabootstrap5/page-parts.png`

## Change the styles

The theme CSS is compiled from `scss/styles.scss`, which imports:

| File | Contents |
| --- | --- |
| `scss/bootstrap/_bootstrap.scss` | Imports `_variables.scss`, then Bootstrap from `node_modules`, then `_custom.scss` |
| `scss/bootstrap/_variables.scss` | Your Bootstrap variable overrides, such as colours and fonts |
| `scss/bootstrap/_custom.scss` | Your additions after Bootstrap |
| `scss/fontawesome/_fontawesome.scss` | Font Awesome |
| `scss/site/_site.scss` | The theme's own styles, from `scss/site/partials/` |
| `scss/site/_editor.scss` | Typography, imported into `styles.css`. MasaBootstrap5 has no separate stylesheet for the content editor; see [Editor styles](/theme-development/editor-styles/#editor-css) to add one. |

To change the look of the site, start with `_variables.scss`. Change the styles of specific parts of the site in the files in `scss/site/partials/theme/`, such as `_header.scss`, `_navigation.scss` and `_footer.scss`.

## Build the CSS and JavaScript

You need [Node.js](https://nodejs.org/) with npm. Open a terminal in the theme folder and install the dependencies once:

```bash
npm install
```

Then build:

```bash
npm run build
```

| Command | What it does |
| --- | --- |
| `npm run build` | Runs all of the tasks below |
| `npm run buildCSS` | Compiles `scss/` into `assets/css/styles.css` and `styles.min.css`, with source maps |
| `npm run buildJS` | Copies Bootstrap's JavaScript to `assets/js/theme.js` |
| `npm run buildFont` | Copies the Font Awesome fonts to `assets/fonts/` |
| `npm run serve` | Watches `scss/` and `js/` and rebuilds when a file changes |

You don't need to upload `node_modules/`, `scss/`, `package.json` or `gulpfile.js` to your server. The site only uses the files in `assets/`.

## Change the templates

* To change the layout of all pages, edit the parts in `templates/inc/`.
* To add a layout, copy one of the layout templates and give it a new name. Editors can then select it for a page. See [Templates](/theme-development/templates/).
* To change the classes on navigation, forms, pagination and other generated markup, change the settings in `contentRenderer.cfc`. See [Styling module output](/theme-development/styling-module-output/).

## The theme's own methods

The theme's `contentRenderer.cfc` adds `m.dspCarouselByFeedName()`, which you can call in templates and in `[m]` tags. It shows a Bootstrap carousel of the content in a collection (feed). `home.cfm` uses it with the feed `Slideshow` and the image size `carouselimage`. Only content with an associated image is shown.

See [contentRenderer and eventHandler](/theme-development/contentrenderer-and-eventhandler/) for how to add your own methods.
