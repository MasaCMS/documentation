---
layout: default
title: contentRenderer and eventHandler
nav_order: 8
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/contentrenderer-and-eventhandler/
---

# contentRenderer and eventHandler

A theme can contain two CFML components in the root of its folder:

* `contentRenderer.cfc` holds settings for the generated markup, and your own helper methods for templates.
* `eventHandler.cfc` holds code that runs on Masa CMS events, such as the start of a page request.

## contentRenderer.cfc

```cfm
<cfcomponent extends="mura.cfobject">
  <cfscript>
    // Settings
    this.headline = "h1";

    // Helper methods
    public string function dspSocialLinks() {
      var links = '<a href="https://example.com/masacms">Follow us</a>';
      return '<div class="social-links">' & links & '</div>';
    }
  </cfscript>
</cfcomponent>
```

### Settings

The `this.` variables set the classes and heading levels of the markup Masa CMS generates. See [Styling module output](/theme-development/styling-module-output/) for the settings.

### Helper methods

Every method in the theme's `contentRenderer.cfc` can be called through the Masa scope:

* in layout templates: `#m.dspSocialLinks()#`
* in modules and content type templates
* in `[m]` tags in content: `[m]m.dspSocialLinks()[/m]`

Use helper methods for markup that you need in more than one place, or that editors should be able to add with an `[m]` tag. MasaBootstrap5's `dspCarouselByFeedName()` is an example.

Inside a method, `variables.m` is the Masa scope, so you can use `variables.m.content()`, `variables.m.getBean()` and the other methods. You can also call the other renderer methods, such as `dspObject()`, directly.

{: .note }
Masa CMS adds the methods and settings of the theme's `contentRenderer.cfc` to the site's renderer. A method with the same name as a core renderer method replaces the core method for that site. Use this with care: the core method may change in a later version of Masa CMS.

`m.getThemeRenderer()`, which returned the theme's renderer as a separate object in Mura CMS, is deprecated. Call the methods through `m` instead. See [Mura deprecations](/deprecations/mura-deprecations/).

## eventHandler.cfc

Methods in `eventHandler.cfc` run when the event with the same name happens. Each method receives the Masa scope as `m`.

```cfm
<cfcomponent extends="mura.cfobject" output="false">
  <cfscript>
    // Runs once when the application starts
    public void function onApplicationLoad(m) {
    }

    // Runs before a page is rendered
    public void function onRenderStart(m) {
      // Use h1 for the page title on the home page only
      if (m.content().getIsHome()) {
        m.getContentRenderer().headline = "h1";
      }
    }
  </cfscript>
</cfcomponent>
```

Events that themes often use:

| Event | When it runs |
| --- | --- |
| `onApplicationLoad` | Once, when the application starts |
| `onSiteRequestStart` | At the start of every front-end request to the site |
| `onRenderStart` | Before the page is rendered |
| `onRenderEnd` | After the page is rendered |
| `onSite404` | When a page is not found, before Masa CMS shows the 404 page |
| `onSiteError` | When an error occurs on the site |

See [Event hooks](/customizing-extending-masa/events/event-hooks/) for all events, and [Lifecycles](/customizing-extending-masa/events/lifecycles/) for the order they run in.

{: .important }
Masa CMS registers the theme's `eventHandler.cfc` when the application starts. Reload the application after you add or change the file, and after you select a theme that has one.

The theme's event handler runs for every site that uses the theme. Code that belongs to one site, not to the theme, goes in the site's own `sites/{siteid}/eventHandler.cfc`. See [Event handlers](/customizing-extending-masa/events/event-handlers/).
