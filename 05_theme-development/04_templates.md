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

**Example:** a minimal layout template.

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
| `m.content('title')` and other `m.content()` values | A property of the current page, such as the **Title** that an editor enters in the content edit screen in the Masa CMS administrator |
| `m.dspBody()` | The body of the current page, which an editor manages in the **Content** field of the content edit screen |
| `m.dspObjects(n)` | Display region `n`, where editors place modules |
| `m.dspPrimaryNav()` | The primary navigation |
| `m.dspCrumbListLinks()` | The breadcrumb trail |
| `esapiEncode()` | A value encoded for safe output in HTML |

This is the link between the content in the Masa CMS Administrator and what the website shows: the template decides where a value is placed in the HTML, and editors manage the value itself in the administrator. A page whose editor changes the title or body shows the new text without any change to the template.

See the [Template helper reference](/theme-development/template-helper-reference/) for all methods and their arguments, and the [Masa scope](/customizing-extending-masa/m-tag/) for `m.content()`, `m.siteConfig()` and the other general methods.

## Display regions

A display region is a place in the template where editors can add modules in Inline Edit mode. You add one with `m.dspObjects()`.

**Example:** a display region by number and by name.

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

**Example:** a layout template that is built from shared parts.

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

Put component templates in `templates/components/`. They appear in the **Layout Template** field when an editor edits a component. In the template, output the component's body with `m.component('body')`.

**Example:** a component template that wraps the body in a `div` with a CSS class.

```cfm
<cfoutput>
<div class="callout">
  #m.component('body')#
</div>
</cfoutput>
```

`m.component('body')` outputs the body as it is. To also render `[m]` tags in the body, use `m.setDynamicContent(m.component('body'))`.

## Email templates

An email template is the HTML wrapper around the message that an editor writes in the Email Broadcaster. The editor writes the message, and the template adds the design around it, such as a logo, colors and a footer. Masa CMS includes the template once for every recipient.

{: .note }
The Email Broadcaster must be enabled for the site, in **Site Settings → Edit Settings → Modules**, and in the [configuration file](/getting-started/configuration/configuration-file/) with the `emailbroadcaster` setting.

### Where the templates are shown

Put the templates in `templates/emails/` of your theme. Only files that end in `.cfm` are offered. When an editor creates or edits an email in the Email Broadcaster, and the format is **HTML** or **HTML & Text**, the **Layout Template** dropdown lists:

| Option | Template |
| --- | --- |
| **Default** | The default template of the site, `includes/email/inc_email.cfm`. It outputs the message, an unsubscribe link and the open tracking image. |
| `newsletter.cfm` (for example) | `templates/emails/newsletter.cfm` in the theme of the site. Every `.cfm` file in the folder gets its own option, named after the file. |

The dropdown is shown in the Email Broadcaster of the administrator: open **Email Broadcaster**, click **Add Email** (or open an existing email), and look for **Layout Template** above the **HTML Message** field. It only appears if the **Format** is **HTML** or **HTML & Text**, and if the theme has at least one email template. The **Text** format does not use a template. Masa CMS sends the text message as it is.

{: .screenshot-title }
> Layout template dropdown of an email in the Email Broadcaster
>
> **Show:** The edit screen of an email in the Email Broadcaster, with **Format** set to **HTML** and the **Layout Template** dropdown expanded, listing **Default** and the templates from the theme's `templates/emails/` folder.
>
> **Annotate:** Label the dropdown "Files in `templates/emails/`" and the **HTML Message** field below it "Becomes `bodyHTML` in the template".
>
> **Save as:** `/assets/05_theme-development/templates/email-layout-template.png`

### Writing an email template

The template has to output the full HTML of the email. Masa CMS makes these variables available:

| Variable | Contains |
| --- | --- |
| `bodyHTML` | The HTML message that the editor wrote, with the `[m]` tags already rendered and the merge fields of the recipient filled in |
| `unsubscribe` | The URL of the page where the recipient can unsubscribe |
| `forward` | The URL of the page where the recipient can forward the email to someone else |
| `trackOpen` | An invisible image that counts how often the email is opened |
| `rsEmail` | The email itself, for example `rsEmail.subject`, `rsEmail.site` and `rsEmail.domain` |

**Example:** `templates/emails/newsletter.cfm`, a template with a header and a footer around the message.

```cfm
<cfoutput>
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">
  <title>#esapiEncode('html', rsEmail.subject)#</title>
</head>
<body style="margin:0; font-family:Arial, sans-serif;">
  <table width="100%" cellpadding="0" cellspacing="0">
    <tr>
      <td style="background:##0d6efd; color:##ffffff; padding:20px;">
        #esapiEncode('html', rsEmail.site)#
      </td>
    </tr>
    <tr>
      <td style="padding:20px;">
        #bodyHTML#
      </td>
    </tr>
    <tr>
      <td style="padding:20px; font-size:12px; color:##666666;">
        <a href="#unsubscribe#">Unsubscribe</a> | <a href="#forward#">Forward to a friend</a>
      </td>
    </tr>
  </table>
  #trackOpen#
</body>
</html>
</cfoutput>
```

Keep these points in mind:

- Output `#bodyHTML#`, or the message is not in the email.
- Output `#unsubscribe#` as a link and `#trackOpen#`, as the default template does. Without the unsubscribe link, recipients cannot unsubscribe.
- Email programs don't load your theme's CSS files. Use inline styles, and full URLs, including the domain, for images and links.
- Write every `#` that should appear literally as `##`, as in the colors above.

### Tags and merge fields in the message

The editor can use these in the message of the email:

| Tag | Replaced with |
| --- | --- |
| `#fname#` | The first name of the recipient, from the mailing list |
| `#lname#` | The last name of the recipient, from the mailing list |
| `#company#` | The company of the recipient, from the mailing list |
| `[m]` tags | The output of the tag, such as a component or a collection. See [m tag](/content/m-tag/). |

The merge fields are filled in for each recipient. There are no other merge fields. To show something else for every recipient, put it in the template.

## Mobile templates

{: .note }
Masa CMS still supports the mobile template of Mura CMS: when a visitor's browser identifies as mobile, or the URL contains `mobileFormat=true`, Masa CMS uses `templates/mobile.cfm` if the theme has one. This is kept for themes from Mura CMS. In new themes, use a responsive layout instead.
