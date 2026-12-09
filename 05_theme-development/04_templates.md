---
layout: default
title: Templates
nav_order: 4
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/templates/
redirect_from:
  - /front-end-layout-manager/add-a-theme/templates/
  - /front-end-layout-manager/m-tag/file-includes/
---

# Templates

A layout template is the HTML of a page, with CFML for the dynamic parts. Each page in a site uses one layout template from the theme's `templates/` directory.

## Writing a layout template

A layout template is an HTML file saved with the `.cfm` extension. Wrap the output in `<cfoutput>` tags, so that CFML expressions between `#` signs are output. Write every `#` that should appear literally in the HTML as `##`.

```cfm
<cfoutput>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>#esapiEncode('html', m.content('HTMLTitle'))#</title>
  <link rel="stylesheet" href="#m.siteConfig('themeAssetPath')#/assets/css/styles.css">
</head>
<body>
  <main>
    #m.dspBody(body=m.content('body'), pageTitle=m.content('title'), crumbList=false, showMetaImage=false)#
    #m.dspObjects(2)#
  </main>
</body>
</html>
</cfoutput>
```

{: .important }
Keep the `</head>` and `</body>` tags in every full-page template. Masa CMS inserts its own CSS and JavaScript right before them, including what the front-end toolbar and Inline Edit need.

The most important methods in a layout template are:

| Method | Outputs |
| --- | --- |
| `m.content('title')` and other `m.content()` values | A property of the current page |
| `m.dspBody()` | The body of the current page |
| `m.dspObjects(n)` | Display region `n`, where editors place modules |
| `m.dspPrimaryNav()` | The primary navigation |
| `m.dspCrumbListLinks()` | The breadcrumb trail |
| `esapiEncode()` | A value encoded for safe output in HTML |

See the [Template helper reference](/theme-development/template-helper-reference/) for all methods and their arguments, and the [Masa scope](/customizing-extending-masa/m-tag/) for `m.content()`, `m.siteConfig()` and the other general methods.

## Display regions

A display region is a place in the template where editors can add modules in Inline Edit mode. You add one with `m.dspObjects()`:

```cfm
#m.dspObjects(1)#
#m.dspObjects('Main Content')#
```

You can pass the number of the region or its name. The regions are defined per site in **Site Settings → Edit Settings → Display Regions**. New sites have three: 1 "Left Column", 2 "Main Content" and 3 "Right Column". Region 2 is the primary region, where Masa CMS shows system output such as login forms and search results. Document which regions your theme uses, so that administrators can set them up. See [Site settings: Theme](/managing-masa/site-settings/theme/).

## Which template a page uses

Every `.cfm`, `.html`, `.htm` and `.hbs` file directly in `templates/` can be selected as a layout template. Editors select it in the content edit screen, under **Layout → Layout Template**.

{: .screenshot-title }
> Layout template selector in the content edit screen
>
> **Show:** The edit screen of a page in the Masa CMS administrator, with the **Layout** panel opened and the **Layout Template** dropdown expanded, listing the templates of MasaBootstrap5 (`blank.cfm`, `default.cfm`, `home.cfm`, `one_column.cfm`, `three_column.cfm`, `two_column_SL.cfm`, `two_column_SR.cfm`) and the option "Inherit From Parent". The **Alternate Child Layout Template** field below it should be visible.
>
> **Annotate:** Label the dropdown "Files in `templates/`" and the child field "Used by the pages below this one".
>
> **Save as:** `/assets/05_theme-development/templates/layout-template-selector.png`

Masa CMS chooses the layout template of a page in this order:

1. The **Layout Template** selected for the page itself.
2. Otherwise, the template of the nearest parent page that has one. If that parent has an **Alternate Child Layout Template**, the child template is used instead of the parent's own template.
3. Otherwise, `default.cfm`.

This is why `default.cfm` is required: it is used for every page that has no template set anywhere above it.

Name your templates after their layout, such as `home.cfm`, `one_column.cfm` or `two_column.cfm`. Editors see the file names, and sites that switch themes keep working when the new theme has templates with the same names.

## File includes

Parts that several templates share, such as the header, navigation and footer, belong in separate files. A common place for them is `templates/inc/`.

| How | Path is relative to | Use it for |
| --- | --- | --- |
| `<cfinclude template="inc/header.cfm">` | The current template | Parts of your theme, from a layout template |
| `#m.dspThemeInclude('inc/header.cfm')#` | The theme folder | Theme files from anywhere, for example from a module or an `[m]` tag |
| `#m.dspInclude('my_file.cfm')#` | The site's `includes/` folder, or the site folder if it has no `includes/` folder | Site files that don't belong to the theme |

`m.dspThemeInclude()` and `m.dspInclude()` accept files ending in `.cfm`, `.html`, `.htm` and `.txt`, and only paths inside the theme or site folder.

```cfm
<cfinclude template="inc/html_head.cfm">
<body>
  <cfinclude template="inc/navbar.cfm">
  ...
  <cfinclude template="inc/footer.cfm">
</body>
```

## Component templates

A component is a reusable block of content. Editors can wrap a component in a template, for example to add markup or CSS classes that they should not be able to remove in the editor.

Put component templates in `templates/components/`. They appear in the **Layout Template** field when an editor edits a component. In the template, output the component's body with `m.component('body')`:

```cfm
<cfoutput>
<div class="callout">
  #m.component('body')#
</div>
</cfoutput>
```

`m.component('body')` outputs the body as it is. To also render `[m]` tags in the body, use `m.setDynamicContent(m.component('body'))`.

## Email templates

Put templates for the email broadcaster in `templates/emails/`. Masa CMS offers them as templates when you create an email in the administrator.

## Mobile templates

{: .note }
Masa CMS still supports the mobile template of Mura CMS: when a visitor's browser identifies as mobile, or the URL contains `mobileFormat=true`, Masa CMS uses `templates/mobile.cfm` if the theme has one. This is kept for themes from Mura CMS. In new themes, use a responsive layout instead.
