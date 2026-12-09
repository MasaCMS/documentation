---
layout: default
title: Masa scope reference
nav_order: 1
grand_parent: Customizing/Extending Masa
parent: Masa scope
last_modified_date: 29-11-2026 12:00
permalink: /customizing-extending-masa/m-tag/reference/
redirect_from:
  - /customizing-extending-masa/m-tag/masa-scope-in-dev/
  - /front-end-layout-manager/m-tag/convenience-functions/
---

# Masa scope reference

The methods of the Masa scope `m`, grouped by what they are for. They are defined in `core/mura/MasaScope.cfc`.

Rendering methods such as `m.dspBody()`, `m.dspObjects()` and `m.createHREF()` come from the content renderer. They are listed in the [Template helper reference](/theme-development/template-helper-reference/).

## The current page

| Method | Returns |
| --- | --- |
| `m.content()` | The content bean of the current page |
| `m.content(property)` | A property of the current page, such as `title`, `body`, `summary`, `filename`, `releaseDate` or a [class extension](/theme-development/theme-configuration/#class-extensions) field |
| `m.content(property, value)` | Sets a property for the current request, and returns `m` |
| `m.component(property)` | A property of the component being rendered, in a [component template](/theme-development/templates/#component-templates) |
| `m.currentURL()` | The URL of the current page |
| `m.hasParent()` | `true` if the current page has a parent page |
| `m.getParent()` | The parent page |
| `m.getCrumbPropertyArray(property, direction)` | An array with a property of the current page and all its parents. `direction` is `desc` (default, from the home page down) or `asc`. |

```cfm
<cfif m.hasParent()>
  <a href="#m.getParent().getURL()#">Back to #esapiEncode('html', m.getParent().getMenuTitle())#</a>
</cfif>
```

## The request

| Method | Returns |
| --- | --- |
| `m.event()` | The event object of the current request |
| `m.event(property)` | A value from the request, including URL and form variables, such as `m.event('keywords')` or `m.event('siteid')` |
| `m.event(property, value)` | Sets a value for the rest of the request, and returns `m` |

## The site and the installation

| Method | Returns |
| --- | --- |
| `m.siteConfig()` | The settings bean of the current site |
| `m.siteConfig(property)` | A site setting. If the site has no value, the global setting with the same name. |
| `m.globalConfig()` | The global configuration bean |
| `m.globalConfig(property)` | A global setting from `config/settings.ini.cfm`, such as `version` or `context` |

Site settings often used in themes:

| Property | Value |
| --- | --- |
| `site` | The name of the site |
| `siteid` | The ID of the site |
| `theme` | The name of the theme |
| `themeAssetPath` | The URL of the theme folder |
| `themeIncludePath` | The CFML include path of the theme folder |
| `assetPath` | The URL of the site folder |
| `domain` | The primary domain of the site |

## The current user

| Method | Returns |
| --- | --- |
| `m.currentUser()` | The current user. Works for visitors who are not logged in too. |
| `m.currentUser(property)` | A property of the user, such as `fname`, `lname`, `email` or `username` |

The user object also has these methods:

| Method | Returns |
| --- | --- |
| `m.currentUser().isLoggedIn()` | `true` if the visitor is logged in |
| `m.currentUser().isInGroup(group)` | `true` if the user is a member of the group with this name |
| `m.currentUser().getFullName()` | The first and last name |

```cfm
<cfif m.currentUser().isLoggedIn()>
  <p>Welcome, #esapiEncode('html', m.currentUser('fname'))#</p>
</cfif>
```

## Beans and data

| Method | Returns |
| --- | --- |
| `m.getBean(beanName, siteID)` | A new bean, such as `content`, `user` or `category`, or a service. `siteID` defaults to the current site. See [getBean()](/customizing-extending-masa/orm-and-beans/getbean/). |
| `m.getFeed(entityName)` | A feed for querying entities, such as `m.getFeed('content')` |
| `m.each(collection, action)` | Calls the function `action` for every item in an iterator or array. Return `false` from `action` to stop. |

```cfm
<cfset news = m.getFeed('content')
    .where().prop('subtype').isEQ('News')
    .sort('releaseDate', 'desc')
    .maxItems(5)
    .getIterator()>

<ul>
<cfloop condition="news.hasNext()">
  <cfset item = news.next()>
  <li><a href="#item.getURL()#">#esapiEncode('html', item.getTitle())#</a></li>
</cfloop>
</ul>
```

## Text and links

| Method | Returns |
| --- | --- |
| `m.rbKey(key, locale)` | A text from the [resource bundles](/theme-development/resource-bundles/), in the site's language or in `locale` |
| `m.createHREF(filename=...)` | The URL of a page. See [createHREF](/theme-development/template-helper-reference/#createhref). |

## Events

| Method | Description |
| --- | --- |
| `m.announceEvent(eventName)` | Runs all event handler methods for `eventName`, such as a custom event of your plugin |
| `m.renderEvent(eventName)` | Runs the first event handler method for `eventName` and returns its output |

See [Events](/customizing-extending-masa/events/).

## Security

| Method | Description |
| --- | --- |
| `m.renderCSRFTokens(context, format)` | Outputs hidden form fields with CSRF tokens. Use `context` to tie the tokens to one form. |
| `m.validateCSRFTokens(context)` | Returns `true` if the submitted CSRF tokens are valid for `context` |

```cfm
<form method="post">
  #m.renderCSRFTokens(context='newsletter', format='form')#
  ...
</form>

<cfif m.event('submitted') and not m.validateCSRFTokens(context='newsletter')>
  <!--- reject the submission --->
</cfif>
```

## Extending the scope

| Method | Description |
| --- | --- |
| `m.setCustomMasaScopeKey(name, value)` | Adds `value` to the Masa scope as `m.{name}` for the current request. See [Adding your own keys](/customizing-extending-masa/m-tag/#adding-your-own-keys). |
| `m.getContentRenderer()` | The content renderer of the current site, including the methods and settings of the theme's `contentRenderer.cfc` |

## Deprecated

| Deprecated | Use instead |
| --- | --- |
| `$` and `mura` | `m` |
| `m.getThemeRenderer()` | `m.getContentRenderer()`, or call the theme method through `m` |
| `m.getSiteRenderer()` | `m.getContentRenderer()` |
| `setCustomMuraScopeKey()` | `setCustomMasaScopeKey()` |

See [Mura deprecations](/deprecations/mura-deprecations/).
