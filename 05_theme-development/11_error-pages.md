---
layout: default
title: Error pages
nav_order: 11
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/error-pages/
---

# Error pages

## Page not found (404)

When a visitor requests a page that doesn't exist, Masa CMS:

1. announces the `onSite404` event, so an [event handler](/theme-development/contentrenderer-and-eventhandler/#eventhandlercfc) can handle the request first, for example to redirect it;
2. redirects to the new address if the page was moved and its old address is known;
3. otherwise shows the page whose filename is `404`, with HTTP status 404.

The 404 page is a normal page in the site, so editors can change its content. It is rendered with the theme's layout template like any other page. To give it its own layout, add a template such as `templates/404.cfm` to the theme and select it as the page's layout template.

If your site has no 404 page, create one: add a page at the top level of the site, set its URL title to `404`, and exclude it from the navigation and the search.

{: .screenshot-title }
> The 404 page in the site tree
>
> **Show:** The site tree in the Masa CMS administrator (Site Manager), with the page whose URL title is `404` visible at the top level, and its edit screen opened next to it or in a second image, showing the **URL title** field with the value `404`.
>
> **Annotate:** Highlight the 404 page in the tree and the URL title field, with the label "Filename must be `404`".
>
> **Save as:** `/assets/05_theme-development/error-pages/404-page.png`

In the template, `m.getTopID()` returns `fourzerofour` when the requested page wasn't found, so you can style the 404 page differently:

```cfm
<body id="#m.getTopID()#">
```

## Server errors

When an error occurs while a page is rendered, what the visitor sees depends on `debuggingenabled` in `config/settings.ini.cfm`:

| Setting | What the visitor sees |
| --- | --- |
| `debuggingenabled=true` | The error details from the CFML engine. Use this only on development servers. |
| `debuggingenabled=false` | The page set in `errortemplate`, with HTTP status 500 |

`errortemplate` is the path to an HTML or CFML file. The default is `/muraWRM/core/templates/error.html`. Point it to a file of your own to show an error page in the style of your site:

```ini
debuggingenabled=false
errortemplate=/muraWRM/themes/mytheme/error.html
```

Keep the error template simple: plain HTML with inline styles, without the Masa scope or includes. It is shown when something went wrong, so it shouldn't depend on anything that might be broken.

These settings apply to the whole installation, not to one theme. See [debuggingenabled](/getting-started/configuration/configuration-file/#debuggingenabled) and [errortemplate](/getting-started/configuration/configuration-file/#errortemplate) in the configuration file reference. A theme or site [event handler](/theme-development/contentrenderer-and-eventhandler/#eventhandlercfc) can also respond to errors with the `onSiteError` event, for example to log them.
