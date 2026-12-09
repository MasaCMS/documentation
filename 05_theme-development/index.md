---
layout: default
title: Theme development
nav_order: 6
has_children: true
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/
redirect_from:
  - /front-end-layout-manager/add-a-theme/
---

# Theme development

A theme controls how a Masa CMS site looks: the HTML layout of every page, the CSS and JavaScript, and the markup Masa CMS generates for modules such as navigation, forms and collections. A theme can also add its own modules, content types, image sizes and editor styles.

This section is for front-end developers who build or customize themes. If you are an administrator who wants to install or select a theme, see [Site settings: Theme](/managing-masa/site-settings/theme/).

## What you need to know

Layout templates are CFML (`.cfm`) files. You need to know HTML and CSS, and a little CFML:

* `<cfoutput>` to output dynamic values written between `#` signs
* `<cfinclude>` to include one file in another
* simple `<cfif>` conditions

Dynamic content comes from the Masa scope, available in every template as `m`. For example, `#m.content('title')#` outputs the title of the current page.

{: .note }
The default theme, MasaBootstrap5, still uses `$` instead of `m` in its code. Both refer to the same Masa scope, but `$` is deprecated. Use `m` in new code.

## What a theme contains

The only required part of a theme is a folder with a `templates/` directory containing a `default.cfm` layout template. Everything else is optional.

| Part | What it does | More information |
| --- | --- | --- |
| `templates/` | Layout templates for pages, components and emails | [Templates](/theme-development/templates/) |
| `assets/`, `css/`, `js/`, `images/` | Your CSS, JavaScript, fonts and images | [Folder structure](/theme-development/folder-structure/) |
| `contentRenderer.cfc` | Settings for the markup Masa CMS generates, and your own helper methods | [Styling module output](/theme-development/styling-module-output/), [contentRenderer and eventHandler](/theme-development/contentrenderer-and-eventhandler/) |
| `eventHandler.cfc` | Code that runs on Masa CMS events | [contentRenderer and eventHandler](/theme-development/contentrenderer-and-eventhandler/) |
| `config.xml.cfm` | Image sizes and class extensions the theme needs | [Theme configuration](/theme-development/theme-configuration/) |
| `modules/`, `content_types/` | Theme-specific modules and content type output | [Theme modules and content types](/theme-development/theme-modules-and-content-types/) |
| `css/editor/`, `js/editor/` | Styles and templates for the content editor | [Editor styles](/theme-development/editor-styles/) |
| `resource_bundles/` | Translations of the text in your theme | [Resource bundles](/theme-development/resource-bundles/) |

## Where to start

* New to Masa CMS themes? Follow [Build your first theme](/theme-development/build-your-first-theme/). It takes you from a static HTML page to a working theme.
* Want to start from the default theme? Read [Customizing MasaBootstrap5](/theme-development/customizing-masabootstrap5/).
* Looking for a specific method? See the [Template helper reference](/theme-development/template-helper-reference/) and the [Masa scope](/customizing-extending-masa/m-tag/).

## The default theme

Masa CMS comes with [MasaBootstrap5](https://github.com/MasaCMS/MasaBootstrap5), a theme based on Bootstrap 5. When Masa CMS starts and finds no theme at all, it downloads MasaBootstrap5 into `themes/default`. It is a good reference for how the parts described in this section fit together.
