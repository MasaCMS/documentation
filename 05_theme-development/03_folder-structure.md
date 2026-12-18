---
layout: default
title: Folder structure
nav_order: 3
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/folder-structure/
redirect_from:
  - /front-end-layout-manager/add-a-theme/folder-structure/
---

# Folder structure

## Theme locations

A theme is a folder. The name of the folder is the name of the theme, and may contain only letters, numbers, hyphens and underscores. You can put themes in these locations:

| Location | Available to |
| --- | --- |
| `{masa-install}/themes/{theme}/` | Every site in the installation |
| `{masa-install}/sites/{siteid}/themes/{theme}/` | Only that site, and the sites that use it as their display object pool |

The **Theme** dropdown in the site settings lists the folders from all of these locations.

## Lookup order

When a site uses a theme, Masa CMS looks for the theme folder in this order and uses the first one it finds:

1. `sites/{displayPoolID}/themes/{theme}/`
2. `sites/{displayPoolID}/includes/themes/{theme}/`
3. `themes/{theme}/`

`{displayPoolID}` is the site set as **Display Object Pool** in the site settings (Shared Resources tab). By default this is the site itself. A site that uses another site as its display object pool uses that site's themes.

A site-specific theme takes precedence over a global theme with the same name. You can use this to override a global theme for one site.

{: .note }
`sites/{siteid}/includes/themes/` is the theme location of Mura CMS. Masa CMS still looks there, so themes from Mura CMS keep working, but new themes belong in one of the locations above.

A theme folder must contain a `templates/` directory. Without it, Masa CMS cannot render the theme, even though the folder appears in the **Theme** dropdown.

## Theme structure

Only `templates/default.cfm` is required. Everything else is optional.

| Directory or file | Description |
| --- | --- |
| `templates/` | The [layout templates](/theme-development/templates/). `default.cfm` is required. |
| `templates/components/` | Layout templates for components. See [Templates](/theme-development/templates/#component-templates). |
| `templates/emails/` | Layout templates for emails. |
| `templates/inc/` | A common place for parts that several layout templates include, such as the header and footer. This is a convention, not a requirement. |
| `assets/`, `css/`, `js/`, `images/` | CSS, JavaScript, fonts and images. Link them with `m.siteConfig('themeAssetPath')`. You're free to organize them however you like. |
| `css/editor/`, `js/editor/` | Styles and templates for the content editor. See [Editor styles](/theme-development/editor-styles/). |
| `modules/` | Theme modules, and overrides of core modules. See [Theme modules and content types](/theme-development/theme-modules-and-content-types/). |
| `content_types/` | Body output for specific content types. See [Theme modules and content types](/theme-development/theme-modules-and-content-types/#content-types). |
| `model/` | Beans and ORM entities that the theme needs. See [ORM and beans](/customizing-extending-masa/orm-and-beans/). |
| `resource_bundles/` | Translations of the text in the theme. See [Resource bundles](/theme-development/resource-bundles/). |
| `config.xml.cfm` | Image sizes and class extensions. See [Theme configuration](/theme-development/theme-configuration/). |
| `contentRenderer.cfc` | Settings for the generated markup, and your own helper methods. See [Styling module output](/theme-development/styling-module-output/) and [contentRenderer and eventHandler](/theme-development/contentrenderer-and-eventhandler/). |
| `eventHandler.cfc` | Methods that run on Masa CMS events. See [contentRenderer and eventHandler](/theme-development/contentrenderer-and-eventhandler/#eventhandlercfc). |

## Paths in templates

Use the Masa scope to build paths, so that your theme works in every location:

| Method | Returns | Use it for |
| --- | --- | --- |
| `m.siteConfig('themeAssetPath')` | The URL of the theme folder | Links to CSS, JavaScript and images |
| `m.siteConfig('themeIncludePath')` | The CFML include path of the theme folder | `<cfinclude>` of theme files from outside the `templates/` folder |
| `m.siteConfig('assetPath')` | The URL of the site folder | Files that belong to the site, not the theme |

**Example:** a layout template that links a stylesheet and an image from the theme folder. The file names are examples, use the names of your own files:

```cfm
<cfoutput>
<link rel="stylesheet" href="#m.siteConfig('themeAssetPath')#/assets/css/styles.css">
<img src="#m.siteConfig('themeAssetPath')#/images/logo.svg" alt="#esapiEncode('html_attr', m.siteConfig('site'))#">
</cfoutput>
```
