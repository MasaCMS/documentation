---
layout: default
title: Editor styles
nav_order: 10
parent: Theme development
last_modified_date: 29-11-2026 12:00
permalink: /theme-development/editor-styles/
---

# Editor styles

Masa CMS uses [CKEditor 4](https://ckeditor.com/ckeditor-4/) as its rich text editor. A theme can make the editor match the site: show content with the theme's styles, offer the theme's CSS classes in the **Styles** dropdown, and add ready-made content blocks.

The editor picks these files up from the theme when it opens. You don't need to reload the application, but you may need to clear the browser cache to see changes.

## Editor CSS

The CSS in these files is applied to the content inside the editor, so editors see their text as it will look on the site. Masa CMS loads every one of them that exists in the theme:

1. `css/editor/editor.css.cfm`
2. `css/editor/editor.css`
3. `css/editor.css.cfm`
4. `css/editor.css`

Use the `.cfm` version if the CSS needs CFML, for example to add a path from `m.siteConfig()`.

Keep the editor CSS limited to the styles of content: typography, lists, tables, images and the classes you offer in the Styles dropdown. Leave out the layout of the page, such as the header and columns.

{: .screenshot-title }
> Editor with the theme's editor CSS
>
> **Show:** The edit screen of a page with the body editor open, containing a heading, a paragraph, a list and a paragraph with one of the theme's styles applied, so that the theme's fonts and colours are visible in the editor.
>
> **Annotate:** Label the editor area "Styled by `css/editor/editor.css`".
>
> **Save as:** `/assets/05_theme-development/editor-styles/editor-css.png`

## Styles dropdown

The **Styles** dropdown of the editor lists styles from `js/editor/styles.js.cfm` or, if that doesn't exist, `js/editor/styles.js`:

```js
if ( 'CKEDITOR' in window ) {
  CKEDITOR.stylesSet.add( 'default', [
    /* Block styles */
    { name: 'Lead', element: 'p', attributes: { 'class': 'lead' } },
    { name: 'Notice', element: 'p', attributes: { 'class': 'alert alert-info' } },

    /* Inline styles */
    { name: 'Highlight', element: 'mark' },
    { name: 'Small', element: 'small' }
  ]);
}
```

Each style has a `name` shown in the dropdown, the `element` it applies to, and the `attributes` or `styles` it sets. Block styles apply to whole paragraphs or headings; inline styles to selected text. See the [CKEditor documentation on styles](https://ckeditor.com/docs/ckeditor4/latest/features/styles.html) for all options. MasaBootstrap5's `styles.js` is a working example.

Add the same classes to the editor CSS, so editors see the effect of a style in the editor.

{: .screenshot-title }
> The Styles dropdown
>
> **Show:** The body editor of a page with the **Styles** dropdown opened, listing the block styles (such as Notice, Success, Error, Info) and inline styles from MasaBootstrap5's `js/editor/styles.js`.
>
> **Annotate:** Label the block styles "Block styles" and the inline styles "Inline styles". Add the label "From `js/editor/styles.js`".
>
> **Save as:** `/assets/05_theme-development/editor-styles/styles-dropdown.png`

## Content templates

The **Templates** button of the editor inserts ready-made blocks of HTML, such as a two-column layout. Masa CMS loads them from `js/editor/templates/default.js.cfm` or `js/editor/templates/default.js`:

```js
if ( 'CKEDITOR' in window ) {
  CKEDITOR.addTemplates( 'default', {
    imagesPath: mura.themepath + '/js/editor/templates/images/',
    templates: [
      {
        title: '2 Columns',
        image: 'template-cols2.gif',
        description: 'An area with 2 equally wide columns',
        html: '<div class="row"><div class="col-md-6"><p>Column 1</p></div><div class="col-md-6"><p>Column 2</p></div></div>'
      }
    ]
  });
}
```

Put the preview images in `js/editor/templates/images/`.

## Editor configuration

To change the editor itself, such as the toolbar buttons or allowed content, add `js/editor/config.js.cfm` or `js/editor/config.js`. Masa CMS passes it to CKEditor as its custom configuration. See the [CKEditor configuration documentation](https://ckeditor.com/docs/ckeditor4/latest/guide/dev_configuration.html).

MasaBootstrap5 includes an example as `js/editor/config.js.cfm.txt`. Remove `.txt` from the file name to use it.

{: .warning }
Settings in a custom configuration override the configuration Masa CMS gives the editor, such as the toolbars. Start from the example and change only what you need.
