---
layout: default
title: Theme
nav_order: 1
parent: Site settings
grand_parent: Managing Masa CMS
last_modified_date: 29-11-2026 12:00
permalink: /managing-masa/site-settings/theme/
---

# Theme

The theme determines how a site looks: the layout of its pages, its styles and the markup of its modules. This page explains how to install a theme, select it for a site, and set up the site settings the theme depends on.

To build or change a theme yourself, see [Theme development](/theme-development/).

## Checklist

When you install or switch a theme, go through these steps:

1. [Install the theme](#install-a-theme) on the server.
2. [Select the theme](#select-the-theme) in the site settings.
3. [Reload the application](#reload-the-application) if the theme needs it.
4. [Set up the display regions](#set-up-the-display-regions) the theme uses.
5. Check the [image sizes](#image-sizes) the theme uses.
6. Check that the [layout templates](#check-the-layout-templates) your pages use exist in the theme.

Ask the developer of the theme which display regions, image sizes and layout templates it uses. A theme often lists them in its README file.

## Install a theme

A theme is a folder. To install it, copy the folder to one of these locations on the server:

| Location | The theme is available to |
| --- | --- |
| `{masa-install}/themes/{theme}/` | Every site in the installation |
| `{masa-install}/sites/{siteid}/themes/{theme}/` | Only that site, and the sites that use it as their [display object pool](#share-themes-between-sites) |

If a site-specific theme and a global theme have the same name, the site uses the site-specific one.

### The default theme

When Masa CMS starts and finds no theme at all, it downloads [MasaBootstrap5](https://github.com/MasaCMS/MasaBootstrap5) into `themes/default`. The download address is set with [defaultthemeurl](/getting-started/configuration/configuration-file/#defaultthemeurl) in `config/settings.ini.cfm`, or with the environment variable `MURA_DEFAULTTHEMEURL`. If the download fails, Masa CMS installs the copy of the theme that comes with Masa CMS.

Masa CMS does this only when there is no theme at all. It doesn't replace or update an existing theme.

### Moving a theme with a site bundle

A site bundle contains the site's files, including its theme. If the site uses a global theme, Masa CMS adds that theme to the bundle as well. When you deploy the bundle on another server, the theme is placed in that site's own `sites/{siteid}/themes/` folder.

Create and deploy bundles with **Site Settings → Create Site Bundle** and **Site Settings → Deploy Site Bundle**.

## Select the theme

1. Open **Site Settings → Edit Settings**.
2. On the **Basic** tab, select the theme in the **Theme** dropdown.
3. Click **Save**.

![The Theme dropdown on the Basic tab of the site settings](/assets/03_managing-masa/02_site-settings/theme_site_setting.png)

The dropdown lists the folders in all theme locations. A folder is only a working theme if it contains a `templates/` folder with a `default.cfm` file.

{: .note }
The option **None** only appears for sites that still have layout templates in `sites/{siteid}/includes/templates/`, the way Mura CMS sites used to work before themes. Don't select it for a site that has no such templates.

## Reload the application

Masa CMS reads some theme files only when the application starts. Reload the application when:

* you select a theme that has an `eventHandler.cfc` or a `config.xml.cfm` file in its folder, such as MasaBootstrap5;
* a developer has changed one of these files.

To reload, choose **Global Settings → Reload Application** in the administrator. Reloading takes a moment, and the site may respond slowly during and right after it.

{: .screenshot-title }
> Reload Application in the administrator menu
>
> **Show:** The left-hand menu of the Masa CMS administrator with **Global Settings** expanded, showing the **Reload Application** item.
>
> **Annotate:** Highlight **Reload Application**.
>
> **Save as:** `/assets/03_managing-masa/02_site-settings/theme/reload-application.png`

## Set up the display regions

Display regions are the places in a layout where editors add modules in Inline Edit mode. Each layout template of the theme uses one or more regions by number. The site settings define which regions exist. Set them on the **Display Regions** tab of **Site Settings → Edit Settings**:

| Setting | Description |
| --- | --- |
| **Number of Display Regions** | How many regions the site has. Set this to at least the highest region number the theme uses. |
| **Primary Display Region** | The region where Masa CMS shows system output, such as login forms and search results. Choose the main content region of the theme. |
| **Display Region Names** | The names editors see in Inline Edit mode, separated by `^`, in the order of the region numbers. For example `Left Column^Main Content^Right Column`. |

New sites have three regions: `Left Column^Main Content^Right Column`, with region 2 as the primary region. MasaBootstrap5 uses these three regions, so you don't need to change anything for it.

{: .screenshot-title }
> The Display Regions tab
>
> **Show:** Site Settings → Edit Settings → **Display Regions** tab of a site using MasaBootstrap5, with Number of Display Regions = 3, Primary Display Region = 2 and Display Region Names = `Left Column^Main Content^Right Column`.
>
> **Annotate:** Label the names field "Names in the order of the region numbers: 1^2^3", and the primary region "Login forms and search results appear here".
>
> **Save as:** `/assets/03_managing-masa/02_site-settings/theme/display-regions.png`

If you change the names or the order of the regions on a site that already has content, the modules editors placed stay in their region number. Check a few pages after the change.

## Share themes between sites

On the **Shared Resources** tab, **Display Object Pool** sets which site's themes and modules this site uses. By default, a site uses its own (**This site**). If you select another site, this site uses the themes in that site's `sites/{siteid}/themes/` folder, together with the global themes.

Use this when several sites share one design, so the theme only needs to be installed and updated in one place.

{: .screenshot-title }
> Display Object Pool on the Shared Resources tab
>
> **Show:** Site Settings → Edit Settings → **Shared Resources** tab, with the **Display Object Pool** dropdown opened, showing **This site** and the other sites of the installation.
>
> **Annotate:** Highlight the **Display Object Pool** dropdown and label it "Use the themes and modules of another site".
>
> **Save as:** `/assets/03_managing-masa/02_site-settings/theme/display-object-pool.png`

## Image sizes

On the **Images** tab you set the sizes of the site's images: **Small (Thumbnail) Image**, **Medium Image** and **Large Image**, and any **Custom Images**.

A theme can register image sizes it needs in its `config.xml.cfm` file. Masa CMS adds them to **Custom Images** when the application reloads. MasaBootstrap5, for example, adds `carouselimage` for the slideshow on the home page. If a theme sets new values for the small, medium or large size, Masa CMS overwrites the values on this tab.

{: .screenshot-title }
> Custom image sizes on the Images tab
>
> **Show:** Site Settings → Edit Settings → **Images** tab, scrolled so that the Small, Medium and Large sizes and the **Custom Images** list are visible, with `carouselimage` in the list.
>
> **Annotate:** Label the Small, Medium and Large fields "Standard sizes", and the `carouselimage` row "Added by the theme".
>
> **Save as:** `/assets/03_managing-masa/02_site-settings/theme/image-sizes.png`

## Check the layout templates

Each page can have a layout template selected, such as `two_column.cfm`. The page keeps that file name when you switch to another theme. If the new theme has no template with that name, the page won't show as intended.

Before you switch the theme of a site with content, compare the templates of both themes. Update the layout template of pages that use a template the new theme doesn't have. Pages without a template of their own use the template of their parent page, or `default.cfm`.

## The [m] tag

With the `[m]` tag, editors can add dynamic content such as the output of a theme method to their content. See [M-tag](/content/m-tag/). The setting [enablemuratag](/getting-started/configuration/configuration-file/#enablemuratag) in `config/settings.ini.cfm` turns the tag on or off for the whole installation. It is off in new installations. A theme can turn it on or off for the sites that use it.

{: .warning }
Anything in an `[m]` tag runs as CFML code on the server. Every user who can edit content can use the tag. Only turn it on if you trust all of your editors.
