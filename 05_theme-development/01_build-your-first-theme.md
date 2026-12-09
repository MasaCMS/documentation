---
layout: default
title: Build your first theme
nav_order: 1
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/build-your-first-theme/
---

# Build your first theme

In this tutorial you turn a static HTML page into a Masa CMS theme. The theme has one layout template with a header and footer, shows the content of the current page, and has one display region where editors can drop modules.

You need:

* access to the files of your Masa CMS installation
* an administrator account that can edit the site settings
* a static HTML page, or the example below

## 1. Create the theme folder

Create a folder for your theme in the global `themes/` directory of your Masa CMS installation. The name of the folder is the name of the theme. Use only letters, numbers, hyphens and underscores.

```
themes/
└── mytheme/
    ├── assets/
    │   └── css/
    │       └── styles.css
    └── templates/
        ├── default.cfm
        └── inc/
            ├── header.cfm
            └── footer.cfm
```

Themes in `themes/` are available to every site. To make a theme available to one site only, put it in `sites/{siteid}/themes/` instead. See [Folder structure](/theme-development/folder-structure/) for how Masa CMS finds themes.

## 2. Start from your HTML

This is the static page used in this tutorial:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>My page - My site</title>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>
  <header><a href="/">My site</a></header>
  <main>
    <h1>My page</h1>
    <p>The content of the page.</p>
  </main>
  <footer>&copy; 2026 My site</footer>
</body>
</html>
```

## 3. Turn the page into a template

1. Save the page as `templates/default.cfm`. Masa CMS uses `default.cfm` for every page that has no other layout template selected.
2. Wrap the whole file in `<cfoutput>` tags, so that CFML expressions between `#` signs are output.
3. Replace every `#` that should appear literally in the HTML with `##`. This applies to colours in inline CSS (`##ff0000`) and to anchors in links (`href="##top"`).

## 4. Split off the header and footer

Move everything up to and including the `<header>` into `templates/inc/header.cfm`, and the `<footer>` and closing tags into `templates/inc/footer.cfm`. Then include both files in `default.cfm`. The paths are relative to the template.

```cfm
<cfinclude template="inc/header.cfm">
...
<cfinclude template="inc/footer.cfm">
```

Every layout template you add later can include the same header and footer.

## 5. Add the dynamic parts

Replace the static text with output from the Masa scope:

* `m.content('title')` outputs the title of the current page.
* `m.siteConfig('site')` outputs the name of the site.
* `m.dspBody()` outputs the body of the current page.
* `m.dspObjects(2)` outputs display region 2. Editors drop modules into this region in Inline Edit mode.
* `m.siteConfig('themeAssetPath')` outputs the URL of your theme folder. Use it to link your CSS, JavaScript and images.

New sites have three display regions: 1 "Left Column", 2 "Main Content" and 3 "Right Column". This tutorial uses region 2. The number you pass to `m.dspObjects()` must exist in the site's display regions. See [Site settings: Theme](/managing-masa/site-settings/theme/).

{: .important }
Keep the `</head>` and `</body>` tags in your templates. Masa CMS inserts its own CSS and JavaScript, including what the front-end toolbar and Inline Edit need, right before these tags.

## The finished files

`templates/inc/header.cfm`:

```cfm
<cfoutput>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>#esapiEncode('html', m.content('HTMLTitle'))# - #esapiEncode('html', m.siteConfig('site'))#</title>
  <link rel="stylesheet" href="#m.siteConfig('themeAssetPath')#/assets/css/styles.css">
</head>
<body>
  <header><a href="#m.createHREF(filename='')#">#esapiEncode('html', m.siteConfig('site'))#</a></header>
</cfoutput>
```

`templates/default.cfm`:

```cfm
<cfinclude template="inc/header.cfm">
<cfoutput>
  <main>
    #m.dspBody(body=m.content('body'), pageTitle=m.content('title'), crumbList=false, showMetaImage=false)#
    #m.dspObjects(2)#
  </main>
</cfoutput>
<cfinclude template="inc/footer.cfm">
```

`templates/inc/footer.cfm`:

```cfm
<cfoutput>
  <footer>&copy; #year(now())# #esapiEncode('html', m.siteConfig('site'))#</footer>
</body>
</html>
</cfoutput>
```

`esapiEncode()` encodes values for safe output in HTML. Use it for every value that an editor or visitor can change. See the [Template helper reference](/theme-development/template-helper-reference/#esapiencode).

## 6. Select the theme

1. In the Masa CMS administrator, open **Site Settings** and choose **Edit Settings**.
2. On the **Basic** tab, select **mytheme** under **Theme**.
3. Click **Save**.

{: .screenshot-title }
> Theme dropdown with the new theme
>
> **Show:** The Basic tab of Site Settings → Edit Settings, scrolled so that the **Theme** dropdown is visible and opened, with `mytheme` in the list next to `default`.
>
> **Annotate:** Highlight the **Theme** dropdown and the `mytheme` option. Add the label "The folder name of your theme".
>
> **Save as:** `/assets/05_theme-development/build-your-first-theme/select-theme.png`

This theme has no `eventHandler.cfc` or `config.xml.cfm`, so you don't need to reload the application. See [Site settings: Theme](/managing-masa/site-settings/theme/) for when you do.

## 7. Check the result

1. Open the site in your browser. The page shows your layout with the title and body of the home page.
2. Log in and choose **Inline Edit** (pencil icon) in the front-end toolbar.
3. Drag a **Text** module from the module list into the region below the page body.

{: .screenshot-title }
> The new theme in Inline Edit mode
>
> **Show:** The home page rendered with `mytheme`, in Inline Edit mode, with the module list open on the right and a Text module being dragged into the region below the body.
>
> **Annotate:** Mark the page body and label it "`m.dspBody()`". Mark the highlighted drop area with its region label "MAIN CONTENT" and label it "`m.dspObjects(2)`".
>
> **Save as:** `/assets/05_theme-development/build-your-first-theme/inline-edit.png`

If the page doesn't use your layout, check that the theme folder contains `templates/default.cfm`. The **Theme** dropdown lists every folder in the theme locations, but Masa CMS only renders a theme that has a `templates/` directory.

## Next steps

* Add more layout templates, such as a home page or a two-column page: [Templates](/theme-development/templates/)
* Change the markup Masa CMS generates for navigation, forms and other modules: [Styling module output](/theme-development/styling-module-output/)
* Learn how the default theme is built: [Customizing MasaBootstrap5](/theme-development/customizing-masabootstrap5/)
