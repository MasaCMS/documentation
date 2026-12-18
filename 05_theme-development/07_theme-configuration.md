---
layout: default
title: Theme configuration
nav_order: 7
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/theme-configuration/
---

# Theme configuration

A theme can register the image sizes and class extensions it needs in a `config.xml.cfm` file in the root of the theme folder. Masa CMS reads the file when the application starts, and applies it to every site that uses the theme.

{: .important }
Reload the application after you add or change `config.xml.cfm`, and after you select a theme that has one. Masa CMS only reads the file at startup.

## The file

`config.xml.cfm` is an XML file with `<mura>` (or `<theme>`) as root element. Because it has the `.cfm` extension, you can use CFML in it. If the theme has no `config.xml.cfm`, Masa CMS reads `config.xml` instead.

```xml
<mura>
  <imagesizes>
    <imagesize name="carouselimage" width="1506" height="628" />
  </imagesizes>
  <extensions>
    ...
  </extensions>
</mura>
```

## Image sizes

Add an `<imagesize>` for every image size your templates use. Masa CMS creates the size for the site, or updates it if it already exists, so editors and templates can use it right away.

```xml
<imagesizes>
  <imagesize name="carouselimage" width="1506" height="628" />
  <imagesize name="teaser" width="600" height="AUTO" />
</imagesizes>
```

| Attribute | Description |
| --- | --- |
| `name` | The name of the size, used as `size` in `m.getURLForImage()` and in the image settings of modules |
| `width` | The width in pixels, or `AUTO` |
| `height` | The height in pixels, or `AUTO` to keep the aspect ratio |

Use the name in your templates:

```cfm
<img src="#m.getURLForImage(fileid=item.getValue('fileid'), size='teaser')#" alt="">
```

The names `small`, `medium` and `large` are the site's standard sizes. If your theme uses one of these names, Masa CMS overwrites the size in the site settings with the theme's values.

{: .screenshot-title }
> Theme image size in the site settings
>
> **Show:** Site Settings → Edit Settings → **Images** tab for a site that uses MasaBootstrap5, scrolled to the list of custom image sizes, with `carouselimage` (1506 × 628) in the list.
>
> **Annotate:** Highlight the `carouselimage` row and add the label "Created by the theme's `config.xml.cfm`".
>
> **Save as:** `/assets/05_theme-development/theme-configuration/image-sizes.png`

## Class extensions

With `<extensions>` a theme adds fields to content types, for example a subtitle on pages or extra fields for a product page. The fields appear in the content edit screen, and you output them in templates with `m.content('fieldname')`.

```xml
<extensions>
  <extension type="Page" subType="Default">
    <attributeset name="Page options" container="Basic">
      <attribute
        name="subtitle"
        label="Subtitle"
        hint="Shown below the page title."
        type="TextBox"
        defaultValue=""
        required="false" />
      <attribute
        name="showSidebar"
        label="Show sidebar?"
        type="RadioGroup"
        defaultValue="true"
        optionList="true^false"
        optionLabelList="Yes^No" />
    </attributeset>
  </extension>
</extensions>
```

| Element | Description |
| --- | --- |
| `<extension>` | The content type (`type`, such as `Page`, `Folder` or `Base` for all types) and subtype (`subType`, `Default` for the standard subtype) to extend. A new subtype name creates that subtype. |
| `<attributeset>` | A group of fields. `container` sets where the group appears in the edit screen, such as `Basic`. |
| `<attribute>` | One field. `type` is the kind of field, such as `TextBox`, `TextArea`, `HTMLEditor`, `SelectBox` or `RadioGroup`. For lists, `optionList` and `optionLabelList` hold the values and labels, separated by `^`. |

In the template:

```cfm
<cfif len(m.content('subtitle'))>
  <p class="subtitle">#esapiEncode('html', m.content('subtitle'))#</p>
</cfif>
```

The fields and their options are the same as in the Class Extension Manager in the administrator. `config.xml.cfm` lets you ship them with the theme, so every site that uses it gets the same fields. MasaBootstrap5's `config.xml.cfm` contains a commented-out example that adds mobile content fields.

{: .screenshot-title }
> Theme class extension in the content edit screen
>
> **Show:** The edit screen of a page, on the **Basic** tab, with the "Page options" attribute set from the example above: a **Subtitle** text field and a **Show sidebar?** Yes/No choice.
>
> **Annotate:** Draw a box around the attribute set and label it "`<attributeset name="Page options" container="Basic">`". Label the two fields with their `name` values, `subtitle` and `showSidebar`.
>
> **Save as:** `/assets/05_theme-development/theme-configuration/class-extension.png`

{: .note }
Removing an extension from `config.xml.cfm` doesn't remove it from the site. Remove it in the Class Extension Manager.

{: .important }
The extensions are only added when Masa CMS reloads. After you add or change an extension in `config.xml.cfm`, reload the application, or the new fields don't appear in the content edit screen.
