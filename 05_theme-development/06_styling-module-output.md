---
layout: default
title: Styling module output
nav_order: 6
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/styling-module-output/
redirect_from:
  - /front-end-layout-manager/masa-base-theming/
  - /front-end-layout-manager/masa-base-theming/module-style-tags/
---

# Styling module output

Masa CMS generates the HTML of navigation, forms, collections, pagination and other modules itself. You change that HTML in two ways:

* **Settings in `contentRenderer.cfc`** set the CSS classes and heading levels Masa CMS uses, so the output matches your CSS framework.
* **CSS** targets the classes Masa CMS puts on display regions and modules.

To change the markup of a module completely, override the module in your theme. See [Theme modules and content types](/theme-development/theme-modules-and-content-types/).

## contentRenderer settings

Put a `contentRenderer.cfc` in the root of your theme, and set the settings as `this.` variables:

```cfm
<cfcomponent extends="mura.cfobject">
  <cfscript>
    // Headings
    this.headline = "h1";
    this.subHead1 = "h2";

    // Navigation
    this.navWrapperClass = "mura-nav bg-light p-3 mb-5 border rounded";
    this.ulTopClass = "nav flex-column";
    this.aNotCurrentClass = "nav-link";
    this.aCurrentClass = "nav-link active";

    // Forms
    this.formFieldWrapperClass = "form-group";
    this.formButtonClass = "btn btn-secondary";
  </cfscript>
</cfcomponent>
```

Masa CMS applies the settings in this order, where later ones win:

1. The defaults in `core/mura/content/contentRenderer.cfc`
2. The site's `sites/{siteid}/contentRenderer.cfc`
3. The theme's `contentRenderer.cfc`

You only need to set what differs from the defaults. The [MasaBootstrap5](/theme-development/customizing-masabootstrap5/) `contentRenderer.cfc` sets all the classes for Bootstrap 5 and is a good starting point.

The tables below list the most used settings with their core defaults. The full list, including settings for calendars, comments, the edit profile form and other modules, is at the top of `core/mura/content/contentRenderer.cfc`.

### General

| Setting | Default | Description |
| --- | --- | --- |
| `layoutmanager` | `false` | Enables the Layout Manager (Inline Edit with drag and drop). New sites set it to `true` in their own `contentRenderer.cfc`, and so does MasaBootstrap5. |
| `jsLib` | `jquery` | The JavaScript library the modules use |
| `jsLibLoaded` | `false` | Set to `true` if your theme loads the library itself, so Masa CMS does not load it again |
| `deferMuraJS` | `false` | Load Masa CMS's JavaScript deferred |
| `generalWrapperClass` | `well` | The class of the wrapper around forms and other boxed modules |
| `imageClass` | `img-thumbnail` | The class of images in content lists |
| `preloaderMarkup` | empty | The HTML shown while a module loads |

### Headings

| Setting | Default | Used for |
| --- | --- | --- |
| `headline` | `h2` | Main titles: the page title output by `dspBody()`, and the titles of the search results, login and edit profile screens |
| `subHead1` | `h3` | Headings inside modules, such as comments, ratings and related content |
| `subHead2` to `subHead4` | `h4` to `h6` | Lower-level headings in modules |

Use `m.getHeaderTag('headline')` in your own templates to output the same heading levels.

### Navigation

| Setting | Default | Applies to |
| --- | --- | --- |
| `navWrapperClass` | `sidebar-nav well` | The wrapper of navigation modules |
| `ulTopClass` | `navSecondary` | The top-level `<ul>` |
| `ulNestedClass` | empty | Nested `<ul>` elements |
| `navLIClass` | empty | Every `<li>` |
| `liCurrentClass` | `current` | The `<li>` of the current page |
| `liHasKidsClass` | empty | `<li>` elements with child pages |
| `aCurrentClass` | `current` | The link to the current page |
| `aNotCurrentClass` | empty | All other links |
| `navBreadcrumbULClass` | `breadcrumb` | The breadcrumb list |

There are wrapper settings per navigation type, such as `navSubWrapperClass`, `navPeerWrapperClass` and `navCategoryWrapperClass`. By default they use the value of `navWrapperClass`.

### Pagination

| Setting | Default |
| --- | --- |
| `ulPaginationWrapperClass` | `pagination` |
| `ulPaginationClass` | `navSequential` |
| `liPaginationCurrentClass` | value of `liCurrentClass` |
| `liPaginationNotCurrentClass` | empty |
| `aPaginationCurrentClass` | value of `aCurrentClass` |
| `aPaginationNotCurrentClass` | empty |

### Forms

| Setting | Default |
| --- | --- |
| `formWrapperClass` | value of `generalWrapperClass` |
| `formFieldWrapperClass` | `control-group` |
| `formFieldLabelClass` | `control-label` |
| `formGeneralControlClass` | `form-control` (used for inputs, selects, text areas and file fields) |
| `formCheckboxLabelClass` | `checkbox` |
| `formRadioLabelClass` | `radio` |
| `formButtonWrapperClass` | `btn-group` |
| `formButtonClass` | `btn btn-default` |
| `formButtonSubmitClass` | `form-submit btn-primary` |
| `formButtonSubmitLabel` | `Submit` |

### Tables and alerts

| Setting | Default |
| --- | --- |
| `tableClass` | `table table-bordered table-striped` |
| `alertSuccessClass` | `alert alert-success` |
| `alertInfoClass` | `alert alert-info` |
| `alertWarningClass` | `alert` |
| `alertDangerClass` | `alert alert-error` |

## CSS classes on regions and modules

Masa CMS wraps display regions and modules in elements with fixed classes. Use them in your CSS:

| Class | Element |
| --- | --- |
| `mura-region` | A display region output by `m.dspObjects()` |
| `mura-region-local` | The modules placed on the current page |
| `mura-region-inherited` | The modules inherited from a parent page |
| `mura-object` | Every module. It also has a `data-object` attribute with the module type, such as `data-object="collection"`. |
| `mura-object-meta` | The title area of a module |
| `mura-object-content` | The content of a module |

Modules also add their own classes, such as `mura-nav`, `mura-index` (collections), `mura-form` and `mura-search-results`. The MasaBootstrap5 partials in `scss/site/partials/theme/` show how to style them.

{: .screenshot-title }
> Module markup in the browser's developer tools
>
> **Show:** A MasaBootstrap5 page with a Collection module placed in a display region, with the browser's developer tools open on the Elements panel. Expand the tree so that the `div.mura-region`, `div.mura-region-local`, `div.mura-object` (with its `data-object="collection"` attribute), `div.mura-object-meta` and `div.mura-object-content` elements are visible.
>
> **Annotate:** Label each of these elements with its row from the table above: "display region", "modules on this page", "the module", "module title", "module content".
>
> **Save as:** `/assets/05_theme-development/styling-module-output/module-markup.png`

Editors can add their own classes and styles to a module in the **Style** panel of its configurator. See [Styling](/front-end-layout-manager/module-use/styling/). Your theme CSS should leave room for that, for example by not setting backgrounds on `mura-object` with high specificity.

## Base styles

`m.outputMuraCSS()` in the `<head>` outputs the base styles that Masa CMS modules need, such as module layout and alignment. With `includeSkin=true` it also outputs the skin: colours, borders and spacing for the modules. Leave the skin out if your theme styles the modules completely. See [outputMuraCSS](/theme-development/template-helper-reference/#outputmuracss).
