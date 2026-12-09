---
layout: default
title: Theme modules and content types
nav_order: 9
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/theme-modules-and-content-types/
redirect_from:
  - /front-end-layout-manager/add-a-theme/modules/
---

# Theme modules and content types

A theme can add modules that editors place in display regions, change the output of the modules that come with Masa CMS, and set the body output for specific content types. This page covers the theme side. For building modules in general, see [Modules](/customizing-extending-masa/modules/).

## Modules

Put theme modules in the `modules/` folder of the theme. Each module is a folder:

```
mytheme/
└── modules/
    └── teaser/
        ├── config.xml.cfm
        └── index.cfm
```

`index.cfm` renders the module, and `config.xml.cfm` registers it with a name, so that it appears in the module list in Inline Edit mode. See [Creating custom modules](/customizing-extending-masa/modules/creating-custom-modules/) for these files.

Modules in a theme are available to every site that uses the theme, and only to those sites. Add a module to the theme when it belongs to the design, such as a teaser block styled for this theme. Add it to the site (`sites/{siteid}/modules/`) or the installation (`modules/`) when it should keep working after a theme change.

{: .screenshot-title }
> Theme module in the module list
>
> **Show:** A page in Inline Edit mode with the module list open on the right. The list includes a module that comes from the theme's `modules/` folder. MasaBootstrap5 has no custom module of its own, so add a simple one (a folder with `config.xml.cfm` and `index.cfm`) for the screenshot.
>
> **Annotate:** Highlight the theme module in the list and label it "From `{theme}/modules/`".
>
> **Save as:** `/assets/05_theme-development/theme-modules-and-content-types/module-list.png`

### Overriding a module

A folder in the theme's `modules/` with the same name as a module of Masa CMS replaces it. You can also replace a single file of a module. Masa CMS looks for each module file in this order, and uses the first one it finds:

1. Plugins
2. The theme: `{theme}/modules/` (and the Mura CMS location `{theme}/display_objects/`)
3. The site: `sites/{siteid}/modules/` (and the Mura CMS locations `sites/{siteid}/display_objects/` and `sites/{siteid}/includes/`)
4. The installation: `modules/`
5. Masa CMS itself: `core/modules/v1/`

To change the output of a core module, copy the file you want to change from `core/modules/v1/{module}/` to `{theme}/modules/{module}/` and edit the copy. Keep the same file name and folder structure.

For example, MasaBootstrap5 adds two layouts to the Collection module in `modules/collection/layouts/`: `cards` and `custom`. Editors can then choose these layouts in the Collection module's configurator.

{: .note }
When you override a core module, compare your copy with the core file after upgrading Masa CMS. Your copy doesn't get the changes made in the new version.

## Content types

By default, `m.dspBody()` outputs the body of a page as it is. A theme can set a different output per content type and subtype in the `content_types/` folder:

```
mytheme/
└── content_types/
    ├── page/
    │   └── index.cfm
    └── page_product/
        └── index.cfm
```

For each page, `m.dspBody()` looks for these folders, in lowercase, and uses the first one it finds:

1. `{type}_{subtype}/index.cfm`, for example `page_product/` for pages of subtype Product
2. `{type}{subtype}/index.cfm`, the same without the underscore, for example `pageproduct/`
3. `{type}/index.cfm`, for example `page/` for all pages

In `index.cfm`, output what the page body should contain. You can output the editable body with `m.renderEditableAttribute()`:

```cfm
<cfoutput>
<article class="product">
  <h1>#m.renderEditableAttribute(attribute='title')#</h1>
  <p class="price">#esapiEncode('html', m.content('price'))#</p>
  <div class="product-body">
    #m.renderEditableAttribute(attribute='body', type='htmlEditor')#
  </div>
</article>
</cfoutput>
```

MasaBootstrap5's `content_types/page/index.cfm` outputs the title, release date, credits, tags, categories, associated image and body of every page. Because of that, its templates pass an empty `pageTitle` to `m.dspBody()` for pages, so the title isn't shown twice.

Content type folders in the theme take precedence over those in the site (`sites/{siteid}/content_types/`) and the installation (`content_types/`). Content type folders in plugins take precedence over the theme.

Combine content types with [class extensions](/theme-development/theme-configuration/#class-extensions) in `config.xml.cfm` to add fields to a subtype and output them in the subtype's template, like `price` in the example above.
