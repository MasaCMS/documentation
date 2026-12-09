---
layout: default
title: Resource bundles
nav_order: 12
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/resource-bundles/
---

# Resource bundles

Resource bundles hold the text of the theme, such as button labels and placeholders, in one file per language. The site shows the text in the language of its locale, set in **Site Settings → Edit Settings → Basic → Locale**.

## Files

Put the files in the `resource_bundles/` folder of the theme. Each file is named after a language, or a language and country:

```
mytheme/
└── resource_bundles/
    ├── en.properties
    ├── nl.properties
    └── nl_BE.properties
```

For a site with locale `nl_BE`, Masa CMS first uses `nl_BE.properties`, and `nl.properties` if that doesn't exist.

Each line holds a key and its text:

```properties
theme.readmore=Read more
theme.newsletter.title=Subscribe to our newsletter
theme.newsletter.button=Subscribe
```

Start your keys with a prefix such as `theme.`, so they don't clash with the keys of Masa CMS.

## Using the text in templates

Output the text with `m.rbKey()`:

```cfm
<a href="#item.getURL()#">#m.rbKey('theme.readmore')#</a>
<button type="submit">#esapiEncode('html', m.rbKey('theme.newsletter.button'))#</button>
```

MasaBootstrap5 uses `m.rbKey('search.search')` for the placeholder of the search field in `templates/inc/navbar.cfm`.

## Lookup order

If a key isn't in the theme's file, Masa CMS looks further in this order:

1. The theme: `{theme}/resource_bundles/`
2. The site: `sites/{siteid}/resource_bundles/`
3. The installation: `resource_bundles/`
4. Masa CMS itself

If the key isn't found in the site's language at all, Masa CMS uses the English text.

You can also use this to change the text of Masa CMS modules for your theme: add a key from the core resource bundles to the theme's file with your own text. Masa CMS then uses the theme's text instead.

Modules can have their own `resource_bundles/` folder for their own text.
