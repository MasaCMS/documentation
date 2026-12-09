---
layout: default
title: Inline tag
nav_order: 1
grand_parent: Content
parent: M-tag
last_modified_date: 29-11-2026 12:00
permalink: /content/m-tag/inline-tag/
---

# Inline tag

The `[m]` tag adds dynamic content to the text you write in the editor. Write an expression between `[m]` and `[/m]`, and Masa CMS replaces the tag with its result when the page is shown.

For example, this text in the editor:

```
© [m]year(now())[/m] [m]m.siteConfig('site')[/m]
```

shows on the site as:

```
© 2026 My Site
```

## Is the tag turned on?

The `[m]` tag only works when an administrator has turned it on. It is off in new installations of Masa CMS. If the tag appears on the page as you typed it, `[m]` and all, it is turned off. Ask your administrator; see [Site settings: Theme](/managing-masa/site-settings/theme/#the-m-tag).

## Examples

| You write | The site shows |
| --- | --- |
| `[m]year(now())[/m]` | The current year |
| `[m]dateFormat(now(), 'd mmmm yyyy')[/m]` | Today's date, such as 29 November 2026 |
| `[m]m.content('title')[/m]` | The title of the current page |
| `[m]m.siteConfig('site')[/m]` | The name of the site |
| `[m]m.dspComponent('Footer address')[/m]` | The component with the title "Footer address" |
| `[m]m.dspForm('Contact')[/m]` | The form with the title "Contact" |

### Methods from your theme or plugins

Your theme and plugins can offer their own methods for use in the `[m]` tag. For example, the default theme MasaBootstrap5 has a slideshow of the pages in a collection:

```
[m]m.dspCarouselByFeedName(feedName='Slideshow', size='carouselimage')[/m]
```

And a plugin can add methods under its own name, such as the MuraLocations plugin:

```
[m]m.muraLocations.dspFindLocationsForm()[/m]
```

Ask your developer which methods your theme and plugins offer.

## Where the tag works

The `[m]` tag works in:

* the body of pages
* components
* summaries and bodies shown in collections
* the response message and the default field values of forms

Other fields, such as the title, only show the result of an `[m]` tag if the theme supports it.

## Tips

* **Write the tag on one line**, and use single quotes (`'`) inside it.
* **One expression per tag.** The text between `[m]` and `[/m]` is one CFML expression whose result is text or a number. Statements such as `<cfset>` or `if` don't work.
* **Preview before you publish.** If the expression contains a mistake, the page shows an error message or doesn't load at all.
* **Use it sparingly.** Masa CMS doesn't cache pages that contain an `[m]` tag, so many of them on busy pages make the site slower.

{: .note }
Older content may use `[mura]...[/mura]` or `[sava]...[/sava]`, or `$.` and `mura.` instead of `m.` inside the tag. These still work, but they are deprecated and Masa CMS logs a warning each time they're used. Replace them with `[m]` and `m.`. See [Deprecations](/deprecations/).

## Who can use it

Every user who can edit content can use the `[m]` tag. The tag runs code on the server, so administrators should only turn it on if they trust all editors.

## For developers

The expression in an `[m]` tag has access to the Masa scope `m`. See the [Masa scope](/customizing-extending-masa/m-tag/) and the [Template helper reference](/theme-development/template-helper-reference/) for the available methods, and [contentRenderer and eventHandler](/theme-development/contentrenderer-and-eventhandler/#helper-methods) for adding your own.
