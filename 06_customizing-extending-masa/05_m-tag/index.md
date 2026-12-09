---
layout: default
title: Masa scope
nav_order: 5
parent: Customizing/Extending Masa
has_children: true
last_modified_date: 29-11-2026 12:00
permalink: /customizing-extending-masa/m-tag/
redirect_from:
  - /front-end-layout-manager/m-tag/
  - /front-end-layout-manager/m-tag/masa-scope/
---

# Masa scope

The Masa scope, `m`, is the entry point to Masa CMS from your code. Through it you get the current page, the site settings, the logged-in user, beans, and the rendering methods of the content renderer.

```cfm
<h1>#esapiEncode('html', m.content('title'))#</h1>
<p>Welcome to #esapiEncode('html', m.siteConfig('site'))#</p>
```

See the [Masa scope reference](/customizing-extending-masa/m-tag/reference/) for its methods.

{: .warning }
The Masa scope is the successor of the Mura scope. `$` and `mura` still refer to the same object, but they are deprecated. Use `m` in new code.

## Where it is available

| Where | How to use it |
| --- | --- |
| Layout templates, content type templates and module templates | `m` |
| Methods in a theme's or site's `contentRenderer.cfc` | `variables.m` |
| Methods in an `eventHandler.cfc` | The argument `m`, such as `function onRenderStart(m)` |
| Plugins | The argument `m` in event handlers |
| `[m]` tags in content | `m`. See [Inline tag](/content/m-tag/inline-tag/). |

## Getting and setting values

Most methods of the Masa scope follow the same pattern:

```cfm
m.content()                       // returns the content bean of the current page
m.content('title')                // returns the value of 'title'
m.content('title', 'New title')   // sets 'title' and returns m, so calls can be chained
```

This works for `m.content()`, `m.component()`, `m.currentUser()`, `m.siteConfig()`, `m.globalConfig()` and `m.event()`.

## Methods from other objects

When you call a method that the Masa scope doesn't have itself, it looks for the method in this order:

1. The current request event, for example `m.getValue('keywords')`
2. The content renderer: the [template helpers](/theme-development/template-helper-reference/), such as `m.dspBody()`, and the methods of the theme's and site's [contentRenderer.cfc](/theme-development/contentrenderer-and-eventhandler/#helper-methods)
3. Custom keys added with `m.setCustomMasaScopeKey()`, for example by plugins
4. The content bean of the current page, for example `m.getTitle()`

That is why theme methods such as `m.dspCarouselByFeedName()` from MasaBootstrap5 work through `m`.

## Adding your own keys

A plugin or event handler can add a value or object to the Masa scope with `setCustomMasaScopeKey()`. Keys added this way exist for the current request only, so add them in an event that runs on every request, such as `onSiteRequestStart`:

```cfm
public void function onSiteRequestStart(m) {
  m.setCustomMasaScopeKey('locations', m.getBean('locationService'));
}
```

After that, `m.locations` is available in templates, modules and `[m]` tags for the rest of the request, for example `m.locations.dspFindLocationsForm()`.
