---
layout: default
title: Template helper reference
nav_order: 5
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/template-helper-reference/
---

# Template helper reference

These methods render parts of a page in a layout template. They are methods of the content renderer, which you call through the Masa scope `m`. For general methods such as `m.content()`, `m.siteConfig()` and `m.getBean()`, see the [Masa scope](/customizing-extending-masa/m-tag/).

The arguments below are the ones most often used. The full list is in `core/mura/content/contentRenderer.cfc`.

## dspBody

Outputs the body of the current page.

```cfm
#m.dspBody(body=m.content('body'), pageTitle=m.content('title'), crumbList=false, showMetaImage=false)#
```

| Argument | Default | Description |
| --- | --- | --- |
| `body` | `m.content('body')` | The HTML to output as the body |
| `pageTitle` | empty | A title to output above the body. Leave empty if your template or content type outputs the title itself. |
| `crumbList` | `true` | Output the breadcrumb trail above the body |
| `crumbSeparator` | `&raquo;&nbsp;` | The separator between breadcrumb links |
| `showMetaImage` | `true` | Output the associated image of the page |
| `metaImageSizeArgs` | `{size="medium"}` | The size of the associated image |
| `metaImageClass` | `thumbnail` | The CSS class of the associated image |

If the theme, the site or a plugin has a [content type](/theme-development/theme-modules-and-content-types/#content-types) template for the type and subtype of the page, `dspBody()` outputs that template instead of the plain body.

## dspObjects

Outputs a display region: the modules that editors have placed in it, and in Inline Edit mode, the drop area for new modules.

```cfm
#m.dspObjects(2)#
#m.dspObjects('Main Content')#
```

| Argument | Default | Description |
| --- | --- | --- |
| `columnID` | `1` | The number of the display region, or its name as set in **Display Region Names** in the site settings |

See [Display regions](/theme-development/templates/#display-regions).

## dspObject

Outputs one module directly from the template, without an editor placing it.

{: .important }
> Using `m.dspObject()` directly in a template is possible and fine, but keep in mind that it creates a tight coupling between the template and the component, form or collection. The template only works if that content exists, and when you use an ID it is hard to see which content is meant.
>
> A more flexible approach is to add a display region with [`m.dspObjects()`](#dspobjects). Editors can then place and configure modules, such as components, in that region with Inline Edit in Masa CMS, without changing the template.
>
> **Example:** two modules that are placed directly in a template.
>
> ```cfm
> #m.dspObject(object='component', objectid='Footer address')#
> #m.dspObject(object='form', objectid='Contact')#
> ```

| Argument | Default | Description |
| --- | --- | --- |
| `object` | | The type of module, such as `component`, `form`, `feed` or the name of a custom module |
| `objectid` | empty | The content ID of the component, form or collection. For components and forms you can also use the title. |
| `params` | empty | The module's configuration, as a struct or JSON string |

For the most common cases there are shortcuts:

| Method | Same as |
| --- | --- |
| `m.dspComponent(componentid)` | `m.dspObject(object='component', objectid=componentid)` |
| `m.dspForm(formid)` | `m.dspObject(object='form', objectid=formid)` |
| `m.dspFeed(feedid, params)` | `m.dspObject(object='feed', objectid=feedid, params=params)` |

## dspPrimaryNav

Outputs the primary navigation as nested `<ul>` lists.

```cfm
#m.dspPrimaryNav(
    viewDepth=1
    , id='navPrimary'
    , class='navbar-nav'
    , displayHome='always'
    , closeFolders=true
    , liClass='nav-item'
    , liHasKidsClass='dropdown'
    , aHasKidsClass='dropdown-toggle'
    , aCurrentClass='nav-link active'
    , aNotCurrentClass='nav-link'
    , ulNestedClass='dropdown-menu'
)#
```

| Argument | Default | Description |
| --- | --- | --- |
| `viewDepth` | `1` | The number of levels below the top level to output |
| `id` | `navPrimary` | The `id` of the top-level `<ul>` |
| `class` | empty | The CSS class of the top-level `<ul>` |
| `displayHome` | `conditional` | `always` shows a link to the home page. `conditional` shows it on every page except the home page. |
| `closeFolders` | empty | `true` to leave out the children of folders, or a list of content IDs of folders to close |
| `openFolders` | empty | A list of content IDs of folders whose children are always shown |
| `liClass`, `liHasKidsClass`, `liCurrentClass` | from the contentRenderer | CSS classes of the `<li>` elements |
| `aCurrentClass`, `aNotCurrentClass`, `aHasKidsClass` | from the contentRenderer | CSS classes of the links |
| `ulNestedClass` | empty | The CSS class of nested `<ul>` elements |

The class arguments override the navigation settings of the [contentRenderer](/theme-development/styling-module-output/#navigation). MasaBootstrap5 uses `dspPrimaryNav()` in `templates/inc/navbar.cfm`.

## dspCrumbListLinks

Outputs the breadcrumb trail of the current page.

```cfm
<nav aria-label="breadcrumb">#m.dspCrumbListLinks(class='breadcrumb')#</nav>
```

| Argument | Default | Description |
| --- | --- | --- |
| `id` | `crumblist` | The `id` of the list |
| `separator` | empty | Text between the links |
| `class` | `this.navBreadcrumbULClass` from the contentRenderer | The CSS class of the list |

## outputMuraCSS

Outputs `<link>` tags for the base styles that Masa CMS modules need. Call it in the `<head>`.

```cfm
#m.outputMuraCSS(version='7.4', includeSkin=true)#
```

| Argument | Default | Description |
| --- | --- | --- |
| `version` | `7.3` | The version of the base styles. Use the version your theme was built for. |
| `includeSkin` | `true` | Also output the skin styles (colours, borders). Set to `false` if your theme styles the modules completely. |

## setDynamicContent

Renders the `[m]` tags in a string. Use it when you output content that editors may have added `[m]` tags to, outside `dspBody()`.

```cfm
#m.setDynamicContent(m.content('summary'))#
#m.setDynamicContent(m.component('body'))#
```

`[m]` tags are only rendered when they are enabled. See [M-tag](/content/m-tag/).

## renderEditableAttribute

Outputs a property of the current page that editors can edit directly on the page in Inline Edit mode.

```cfm
<h1>#m.renderEditableAttribute(attribute='title')#</h1>
#m.renderEditableAttribute(attribute='body', type='htmlEditor')#
```

| Argument | Default | Description |
| --- | --- | --- |
| `attribute` | | The name of the property |
| `type` | `text` | `text` for plain text, `htmlEditor` for rich text |
| `label` | | The label shown in Inline Edit mode |

## dspThemeInclude and dspInclude

Include a file from the theme folder or from the site folder. See [File includes](/theme-development/templates/#file-includes).

```cfm
#m.dspThemeInclude('inc/newsletter_form.cfm')#
#m.dspInclude('my_include.cfm')#
```

## createHREF

Returns the URL of a page.

```cfm
<a href="#m.createHREF(filename='')#">Home</a>
<a href="#m.createHREF(filename='about-us/contact')#">Contact</a>
```

| Argument | Default | Description |
| --- | --- | --- |
| `filename` | | The filename (path) of the page. An empty string is the home page. |
| `queryString` | empty | A query string to add to the URL |
| `complete` | `false` | Return a complete URL including the domain |

## getURLForImage

Returns the URL of an image in a specific size.

```cfm
<img src="#m.getURLForImage(fileid=m.content('fileid'), size='carouselimage')#" alt="">
```

| Argument | Default | Description |
| --- | --- | --- |
| `fileid` | empty | The file ID of the image |
| `size` | `large` | `small`, `medium`, `large`, `custom`, or the name of an image size defined for the site or the theme |
| `width`, `height` | `AUTO` | The width and height in pixels, when `size` is `custom` |
| `complete` | `false` | Return a complete URL including the domain |

See [Theme configuration](/theme-development/theme-configuration/#image-sizes) for adding image sizes.

## esapiEncode

Encodes a value for safe output. Use it for every value that editors or visitors can change.

```cfm
<title>#esapiEncode('html', m.content('HTMLTitle'))#</title>
<meta name="description" content="#esapiEncode('html_attr', m.content('metaDesc'))#">
<a href="search?q=#esapiEncode('url', m.event('keywords'))#">
```

The first argument is where the value is output: `html`, `html_attr`, `javascript`, `css`, `url`, `xml` or `xml_attr`.

## Other helpers

| Method | Returns |
| --- | --- |
| `m.hasFETools()` | `true` if the visitor sees the front-end toolbar. Use it to add classes or markup for edit mode only. |
| `m.getTopID()` | A camel-case name based on the top-level section the current page is in, or `homepage` on the home page. Useful as `id` of `<body>`, to style sections differently. |
| `m.createCSSHook(text)` | `text` converted to a string that can be used as CSS class, such as `m.createCSSHook(m.content('menuTitle'))` |
| `m.getHeaderTag('headline')` | The heading tag (`h1` to `h6`) set in the contentRenderer for `headline`, `subHead1` and so on. See [Styling module output](/theme-development/styling-module-output/#headings). |
