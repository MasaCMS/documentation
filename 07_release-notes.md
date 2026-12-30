---
layout: default
title: Release notes
nav_order: 7
last_modified_date: 16-12-2026 16:00
permalink: /release-notes/
---

# Release notes
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

- TOC
{:toc}

## 8.0.0-beta.1

{: .warning }
This is the first beta of Masa CMS 8. It is meant for testing and is not intended for production use.

These notes describe all changes compared to Masa CMS 7.6. If you tested an alpha, go to [Changes since alpha.7](#changes-since-alpha7).

### Highlights
{: .no_toc }

- **New engines:** support for BoxLang, Lucee 7.1, Lucee 8.0 and Adobe ColdFusion 2025.
- **Stronger password storage:** all passwords are stored with BCrypt, with a higher work factor.
- **New "remember me" login:** the old cookie is replaced by tokens that expire and are stored hashed.
- **File storage service:** file handling now goes through one service, which can be replaced by a custom storage backend.
- **Removal of deprecated features:** Razuna, legacy sessions and the built-in S3 storage are gone.

### Requirements
{: .no_toc }

| | Supported versions |
| --- | --- |
| Adobe ColdFusion | 2023, 2025 |
| Lucee | 6.2, 7.1, 8.0 |
| BoxLang | 1.20 |

Adobe ColdFusion 2021 and earlier, and Lucee 5.4 and earlier, are no longer supported. Upgrade your engine before you upgrade Masa CMS.

### Breaking changes
{: .no_toc }

#### For site owners
{: .no_toc }

**Users with a non-BCrypt password can no longer log in.** Masa CMS 7.6 still accepted older password hashes, and converted them at login unless BCrypt was disabled. Version 8 only accepts BCrypt. This query lists the affected users:

```sql
SELECT username, siteid
FROM tusers
WHERE type = 2
  AND inactive = 0
  AND password NOT LIKE '$2%'
```

These users can log in once on 7.6 before the upgrade, provided BCrypt is enabled there, or reset their password afterwards. Make sure at least one administrator has a BCrypt password before you upgrade.

**S3 storage is no longer part of the core.** With `fileStore=s3`, Masa CMS 8 logs a warning and uses the local file system. It does not move or read your existing files on S3. Do not upgrade a site that uses S3 until you have moved the files to local storage or have a custom storage backend. The `s3Acl` setting is also removed.

**The Razuna integration is removed.** The upgrade also drops the `trazunasettings` table.

**Users with a "remember me" cookie have to log in again.** New tokens are valid for 30 days, and changing a password invalidates all of a user's tokens.

**The default hash algorithm is now SHA-256.** This affects sites that do not set `defaulthashalgorithm` in `settings.ini.cfm`. Imported RSS items are recognised by such a hash, so items imported earlier can be imported again. To avoid this, set `defaulthashalgorithm=CFMX_COMPAT` before the upgrade.

**These settings no longer have any effect** and can be removed from `settings.ini.cfm`:

- `encryptPasswords`
- `bCryptPasswords`
- `javaEnabled`
- `useLegacySessions`
- `s3Acl`

**Unsupported locales can no longer be selected** in the site settings. A site that already uses one keeps it, marked as not supported.

**The Docker setup files in `core/docker` are removed.**

#### For developers
{: .no_toc }

Check your themes, modules and plugins for the following:

| Change | What to do |
| --- | --- |
| `getQueryService()` is removed | Use `queryExecute()` with `getQueryAttrs()` |
| `getHTTPService()` now takes `url`, `method`, `charset` and `binary`, runs the request and returns the `cfhttp` result | Replace calls to `setURL()`, `send()` and `getPrefix()` |
| `getS3()` and `renderS3()` are removed | Use the `fileStorageService` bean |
| `getRazunaSettings()` and the `razunaSettings` bean are removed | Remove the calls |
| `getEncryptPasswords()`, `setEncryptPasswords()` and `setCompiler()` are removed from `configBean` | Remove the calls. `getCompiler()` still works and can now return `BoxLang` |
| `$.static()` is removed | Load your CSS and JavaScript directly |

### Other changes
{: .no_toc }

#### Security
{: .no_toc }

- Includes all security fixes up to and including 7.6.5.
- The BCrypt work factor (`BCryptLogRounds`) goes from 10 to 12.
- The generation of CSRF tokens is hardened.

#### File storage
{: .no_toc }

- The new `fileStorageService` bean handles user files and uses local storage by default. Developers can implement `IUserAssetStorageService` to add their own backend. See [Writing a storage service](/customizing-extending-masa/file-storage/writing-a-storage-service/).
- Sites that share a file pool now serve their assets and cached images correctly.
- Image size names are handled in lowercase everywhere, which fixes missing images on case-sensitive file systems.

#### Fixes
{: .no_toc }

- The file browser and CKEditor uploads work on Adobe ColdFusion.
- Bundles can be restored on Adobe ColdFusion, and include plugin files and nested themes again.
- Multi-page forms show an error message when the API returns an error.
- reCAPTCHA and the login providers for Azure AD, Facebook, GitHub and Google work on Adobe ColdFusion.
- Plugin mappings are refreshed on Lucee.

#### Development
{: .no_toc }

- An example nginx configuration is included (`nginx.conf.txt`).
- TestBox is upgraded to 7.2.2, and there are many new tests.

### Changes since alpha.7
{: .no_toc }

- OAuth tokens for the REST API work on Adobe ColdFusion 2023 and 2025. They are now hashed with the default hash algorithm, and the token column in the database is wider.
- A race condition while loading beans is fixed. It could cause the error `Element PERSISTENT is undefined in PROP`.
- The table `tcontentpublicsubmissionapprovals` gets its missing primary key on SQL Server and PostgreSQL. Duplicate rows and rows without a site are cleaned up first.
- An unused archive, `vue-easycm-master.zip`, is removed from the file browser module.

### Upgrading
{: .no_toc }

Test the upgrade on a copy of your site and database. The upgrade changes the database, so going back to 7.6 means restoring a backup.

1. Upgrade to 7.6.5 first.
2. Check the breaking changes above, and the passwords in particular.
3. Make a backup of the files and the database.
4. Upgrade your CFML engine if needed.
5. Replace the `admin` and `core` folders, `Application.cfc` and `index.cfm` with the versions from this release. Remove the old folders first, so that no deleted files stay behind. Keep your own `config`, `modules`, `plugins`, `sites` and `themes` folders.
6. Restart the CFML engine and open `/?appreload&applydbupdates` on your site. The database is only updated when you add `applydbupdates`. If you changed `appreloadkey` in your settings, use that value instead of `appreload`.

Alpha installations can be upgraded in the same way.

### Known issues
{: .no_toc }

- **Do not use "Update Core Files" in the admin.** If this button is enabled on your site, it downloads the `main` branch by default, which would replace the beta with 7.6.
- **BoxLang:** the setup cannot create the database. Create an empty database and the datasource before you start the setup.

### Feedback
{: .no_toc }

We would especially like to hear from you if you:

- upgrade a copy of an existing 7.6 site
- run Masa CMS on BoxLang, Lucee 7.1, Lucee 8.0 or Adobe ColdFusion 2025
- use your own plugins, modules or themes

Please report problems on [GitHub](https://github.com/MasaCMS/MasaCMS/issues), and mention your CFML engine and database with their versions. Do not report security issues there. Follow the [security policy](https://github.com/MasaCMS/MasaCMS/security/policy) instead.

### Contributors
{: .no_toc }

Thank you to [@guustnieuwenhuis](https://github.com/guustnieuwenhuis), [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu), [@mattlevine](https://github.com/mattlevine), [@plimpens](https://github.com/plimpens) and [@jindalvinay](https://github.com/jindalvinay).

* [@jindalvinay](https://github.com/jindalvinay) made their first contribution in [#536](https://github.com/MasaCMS/MasaCMS/pull/536)

### Full changelog
{: .no_toc }

- [All changes since 7.6.5](https://github.com/MasaCMS/MasaCMS/compare/7.6.5...8.0.0-beta.1)
- [Changes since 8.0.0-alpha.7](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.7...8.0.0-beta.1)


## 8.0.0-alpha.7

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

This release brings the 8.0 alpha line up to date with the security fixes shipped in Masa CMS 7.6.5. It contains some additional features on top of 8.0.0-alpha.6.

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

The multiple critical vulnerabilities fixed in Masa CMS 7.6.5 also affected the 8.0.0-alpha.6 codebase.

#### What is fixed ?
{: .no_toc }

* The vulnerabilities fixed in 7.6.5 have been merged into the 8.0 alpha line.

#### What versions are affected?
{: .no_toc }

Masa CMS 8.0.0-alpha.6 is affected.

#### What should you upgrade ?
{: .no_toc }

* If you're evaluating Masa CMS 8.0.0-alpha.6, you should upgrade to 8.0.0-alpha.7.

## What's Changed
{: .no_toc }

* Unauthenticated Reflected Cross-Site Scripting

**Full Changelog**: [8.0.0-alpha.6...8.0.0-alpha.7](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.6...8.0.0-alpha.7)


## 7.6.5

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed about a moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerability have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.10 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.22 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.17 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Reflected Cross-Site Scripting

**Full Changelog**: [7.6.4...7.6.5](https://github.com/MasaCMS/MasaCMS/compare/7.6.4...7.6.5)


## 7.5.10

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed about a moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerability have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.10 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.22 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.17 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Reflected Cross-Site Scripting

**Full Changelog**: [7.5.9...7.5.10](https://github.com/MasaCMS/MasaCMS/compare/7.5.9...7.5.10)


## 7.4.17

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed about a moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerability have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.10 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.22 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.17 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Reflected Cross-Site Scripting

**Full Changelog**: [7.4.16...7.4.17](https://github.com/MasaCMS/MasaCMS/compare/7.4.16...7.4.17)


## 7.3.22

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed about a moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerability have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.10 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.22 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.17 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Reflected Cross-Site Scripting

**Full Changelog**: [7.3.21...7.3.22](https://github.com/MasaCMS/MasaCMS/compare/7.3.21...7.3.22)


## 7.2.17

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed about a moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerability have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.10 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.22 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.17 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Reflected Cross-Site Scripting

**Full Changelog**: [7.2.16...7.2.17](https://github.com/MasaCMS/MasaCMS/compare/7.2.16...7.2.17)


## 8.0.0-alpha.6

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

This release brings the 8.0 alpha line up to date with the security fixes shipped in Masa CMS 7.6.4. It contains some additional features on top of 8.0.0-alpha.5.

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

The multiple critical vulnerabilities fixed in Masa CMS 7.6.4 also affected the 8.0.0-alpha.5 codebase.

#### What is fixed ?
{: .no_toc }

* The vulnerabilities fixed in 7.6.4 have been merged into the 8.0 alpha line.
* Fixed issue in MSSQL and PostgreSQL install scripts

#### What versions are affected?
{: .no_toc }

Masa CMS 8.0.0-alpha.5 is affected.

#### What should you upgrade ?
{: .no_toc }

* If you're evaluating Masa CMS 8.0.0-alpha.5, you should upgrade to 8.0.0-alpha.6.

## What's Changed
{: .no_toc }

* Unauthenticated Authentication Bypass
* Unauthenticated External Control of Configuration
* Unauthenticated Mass Assignment

**Full Changelog**: [8.0.0-alpha.5...8.0.0-alpha.6](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.5...8.0.0-alpha.6)


## 7.6.4

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.
* Fixed issue in MSSQL and PostgreSQL install scripts

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.9 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.16 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.21 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.16 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Authentication Bypass
* Unauthenticated External Control of Configuration
* Unauthenticated Mass Assignment

**Full Changelog**: [7.6.3...7.6.4](https://github.com/MasaCMS/MasaCMS/compare/7.6.3...7.6.4)


## 7.5.9

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.9 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.16 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.21 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.16 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Authentication Bypass
* Unauthenticated External Control of Configuration
* Unauthenticated Mass Assignment

**Full Changelog**: [7.5.8...7.5.9](https://github.com/MasaCMS/MasaCMS/compare/7.5.8...7.5.9)


## 7.4.16

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.9 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.16 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.21 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.16 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Authentication Bypass
* Unauthenticated External Control of Configuration
* Unauthenticated Mass Assignment

**Full Changelog**: [7.4.15...7.4.16](https://github.com/MasaCMS/MasaCMS/compare/7.4.15...7.4.16)


## 7.3.21

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.9 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.16 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.21 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.16 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Authentication Bypass
* Unauthenticated External Control of Configuration
* Unauthenticated Mass Assignment

**Full Changelog**: [7.3.20...7.3.21](https://github.com/MasaCMS/MasaCMS/compare/7.3.20...7.3.21)


## 7.2.16

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.9 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.16 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.21 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.16 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Authentication Bypass
* Unauthenticated External Control of Configuration
* Unauthenticated Mass Assignment

**Full Changelog**: [7.2.15...7.2.16](https://github.com/MasaCMS/MasaCMS/compare/7.2.15...7.2.16)


## 8.0.0-alpha.5

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

This release brings the 8.0 alpha line up to date with the security fixes shipped in Masa CMS 7.6.3. It contains some additional features on top of 8.0.0-alpha.4.

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

The multiple critical and high vulnerabilities fixed in Masa CMS 7.6.3 also affected the 8.0.0-alpha.4 codebase.

#### What is fixed ?
{: .no_toc }

* The vulnerabilities fixed in 7.6.3 have been merged into the 8.0 alpha line.

#### What versions are affected?
{: .no_toc }

Masa CMS 8.0.0-alpha.4 is affected.

#### What should you upgrade ?
{: .no_toc }

* If you're evaluating Masa CMS 8.0.0-alpha.4, you should upgrade to 8.0.0-alpha.5.

## What's Changed
{: .no_toc }

* Server-Side Request Forgery
* Unauthenticated Remote Code Execution
* Unauthenticated SSRF
* Fix file browser list view actions menu position by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#488](https://github.com/MasaCMS/MasaCMS/pull/488)
* Refresh plugin mappings on Lucee after rebuilding them by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#486](https://github.com/MasaCMS/MasaCMS/pull/486)
* Bind primarykey param in beanORM.save() update by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#485](https://github.com/MasaCMS/MasaCMS/pull/485)
* Pass remoteip to reCAPTCHA verifyResponse by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#484](https://github.com/MasaCMS/MasaCMS/pull/484)
* Fix bundle restore NUL stripping on Adobe ColdFusion by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#490](https://github.com/MasaCMS/MasaCMS/pull/490)
* Report missing server bundle path on site deploy by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#492](https://github.com/MasaCMS/MasaCMS/pull/492)
* Fix CSRF check for site bundles with plugins selected by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#493](https://github.com/MasaCMS/MasaCMS/pull/493)
* Feature/remember me selector validator tokens by [@plimpens](https://github.com/plimpens) in [#470](https://github.com/MasaCMS/MasaCMS/pull/470)
* Fix cfhttp result handling on ACF (#464) by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#495](https://github.com/MasaCMS/MasaCMS/pull/495)
* Include plugin files in bundles again by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#494](https://github.com/MasaCMS/MasaCMS/pull/494)
* Feature/file storage service by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#496](https://github.com/MasaCMS/MasaCMS/pull/496)
* Fix first-run failure of ckeditorQuickUpload spec (cfhttp bot user agent) by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#497](https://github.com/MasaCMS/MasaCMS/pull/497)
* Generate secure tokens without SecureRandom.generateSeed() by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#498](https://github.com/MasaCMS/MasaCMS/pull/498)
* Guard against ACF's newline in string fileWrite() calls by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#499](https://github.com/MasaCMS/MasaCMS/pull/499)
* Enable the filebrowser path-traversal spec for all image methods by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#500](https://github.com/MasaCMS/MasaCMS/pull/500)
* Open the temp file with the charset in fileWriter.writeFile() by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#501](https://github.com/MasaCMS/MasaCMS/pull/501)
* Make the HTTP self-call specs work on BoxLang by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#502](https://github.com/MasaCMS/MasaCMS/pull/502)
* Make image resizing and cropping work on BoxLang by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#503](https://github.com/MasaCMS/MasaCMS/pull/503)
* Find an open file's path on BoxLang in fileWriter.writeFile() by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#504](https://github.com/MasaCMS/MasaCMS/pull/504)
* Backdate the cache file in deleteCustomImageCache specs by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#505](https://github.com/MasaCMS/MasaCMS/pull/505)
* Check addFolder()'s collision result without notToBe(true) by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#506](https://github.com/MasaCMS/MasaCMS/pull/506)
* Upgrade TestBox to 7.2.2 and tidy the test runner by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#507](https://github.com/MasaCMS/MasaCMS/pull/507)
* Fix query error in settingsBean by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#509](https://github.com/MasaCMS/MasaCMS/pull/509)
* Remove unused static() function from MasaScope.cfc by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#508](https://github.com/MasaCMS/MasaCMS/pull/508)
* Remove unused addToGroup function from cUsers by [@plimpens](https://github.com/plimpens) in [#510](https://github.com/MasaCMS/MasaCMS/pull/510)
* Recognise BoxLang upload temp files in fileManager by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#511](https://github.com/MasaCMS/MasaCMS/pull/511)
* Feature/masa 468 boxlang forms by [@plimpens](https://github.com/plimpens) in [#513](https://github.com/MasaCMS/MasaCMS/pull/513)
* Call inspectTemplates() only on Lucee by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#512](https://github.com/MasaCMS/MasaCMS/pull/512)
* Pass the full plugin path when renaming a plugin folder by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#514](https://github.com/MasaCMS/MasaCMS/pull/514)
* MASA-472: Save content permissions on BoxLang by [@plimpens](https://github.com/plimpens) in [#515](https://github.com/MasaCMS/MasaCMS/pull/515)
* Feature/bundle nested theme copy by [@plimpens](https://github.com/plimpens) in [#517](https://github.com/MasaCMS/MasaCMS/pull/517)
* Remove the unused cflogin loginStorage setting by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#518](https://github.com/MasaCMS/MasaCMS/pull/518)
* Return 404 for a missing template with only slashes as path_info by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#516](https://github.com/MasaCMS/MasaCMS/pull/516)
* Compare calendar dates without Fix() on BoxLang by [@plimpens](https://github.com/plimpens) in [#519](https://github.com/MasaCMS/MasaCMS/pull/519)
* Rebuild sitefiles.zip to add the global theme by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#520](https://github.com/MasaCMS/MasaCMS/pull/520)
* Check that site bundles leave assets and cache out by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#521](https://github.com/MasaCMS/MasaCMS/pull/521)
* MASA-474: Test the email settings with Jakarta Mail on BoxLang by [@plimpens](https://github.com/plimpens) in [#522](https://github.com/MasaCMS/MasaCMS/pull/522)
* Store form attachments on BoxLang by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#523](https://github.com/MasaCMS/MasaCMS/pull/523)
* MASA-481: Keep the redirect status for a missing template on Lucee by [@plimpens](https://github.com/plimpens) in [#524](https://github.com/MasaCMS/MasaCMS/pull/524)
* Serve text files from streamFile() on BoxLang by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#525](https://github.com/MasaCMS/MasaCMS/pull/525)
* MASA-459: Keep bracket keys literal on Lucee 8 by [@plimpens](https://github.com/plimpens) in [#526](https://github.com/MasaCMS/MasaCMS/pull/526)
* Give contentNavBean specs a siteID so ACF doesn't overflow the stack by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#527](https://github.com/MasaCMS/MasaCMS/pull/527)

**Full Changelog**: [8.0.0-alpha.4...8.0.0-alpha.5](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.4...8.0.0-alpha.5)


## 7.6.3

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.
* Pass remoteip to reCAPTCHA verifyResponse by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#484](https://github.com/MasaCMS/MasaCMS/pull/484)
* Fix CSRF check for site bundles with plugins selected by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#493](https://github.com/MasaCMS/MasaCMS/pull/493)
* Include plugin files in bundles again by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#494](https://github.com/MasaCMS/MasaCMS/pull/494)
* Give contentNavBean specs a siteID so ACF doesn't overflow the stack by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#527](https://github.com/MasaCMS/MasaCMS/pull/527)

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.8 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.15 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.20 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.15 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Server-Side Request Forgery
* Unauthenticated Remote Code Execution
* Unauthenticated SSRF

**Full Changelog**: [7.6.2...7.6.3](https://github.com/MasaCMS/MasaCMS/compare/7.6.2...7.6.3)


## 7.5.8

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.8 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.15 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.20 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.15 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Server-Side Request Forgery
* Unauthenticated Remote Code Execution
* Unauthenticated SSRF

**Full Changelog**: [7.5.7...7.5.8](https://github.com/MasaCMS/MasaCMS/compare/7.5.7...7.5.8)


## 7.4.15

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.8 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.15 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.20 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.15 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Server-Side Request Forgery
* Unauthenticated Remote Code Execution
* Unauthenticated SSRF

**Full Changelog**: [7.4.14...7.4.15](https://github.com/MasaCMS/MasaCMS/compare/7.4.14...7.4.15)


## 7.3.20

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.8 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.15 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.20 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.15 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Server-Side Request Forgery
* Unauthenticated Remote Code Execution
* Unauthenticated SSRF

**Full Changelog**: [7.3.19...7.3.20](https://github.com/MasaCMS/MasaCMS/compare/7.3.19...7.3.20)


## 7.2.15

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.8 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.15 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.20 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.15 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Server-Side Request Forgery
* Unauthenticated Remote Code Execution
* Unauthenticated SSRF

**Full Changelog**: [7.2.14...7.2.15](https://github.com/MasaCMS/MasaCMS/compare/7.2.14...7.2.15)


## 8.0.0-alpha.4

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

This release brings the 8.0 alpha line up to date with the security fixes shipped in Masa CMS 7.6.2. It contains some additional features on top of 8.0.0-alpha.3.

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

The multiple critical and high vulnerabilities fixed in Masa CMS 7.6.2 also affected the 8.0.0-alpha.3 codebase.

#### What is fixed ?
{: .no_toc }

* The vulnerabilities fixed in 7.6.2 have been merged into the 8.0 alpha line.

#### What versions are affected?
{: .no_toc }

Masa CMS 8.0.0-alpha.3 is affected.

#### What should you upgrade ?
{: .no_toc }

* If you're evaluating Masa CMS 8.0.0-alpha.3, you should upgrade to 8.0.0-alpha.4.

### What's Changed
{: .no_toc }

* Unauthenticated Cross-Site Request Forgery improvements
* Remove dead settingsBundle component by [@plimpens](https://github.com/plimpens) in [#469](https://github.com/MasaCMS/MasaCMS/pull/469)
* Document nginx webroot and CF handoff requirements by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#477](https://github.com/MasaCMS/MasaCMS/pull/477)
* Fix filebrowser edit, update, rename and CKEditor upload on Adobe ColdFusion by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#471](https://github.com/MasaCMS/MasaCMS/pull/471)
* Make category spec isolate itself across runs by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#474](https://github.com/MasaCMS/MasaCMS/pull/474)
* Make content interval specs isolate themselves across runs by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#476](https://github.com/MasaCMS/MasaCMS/pull/476)
* Fix/ckeditor quick upload response by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#479](https://github.com/MasaCMS/MasaCMS/pull/479)

**Full Changelog**: [8.0.0-alpha.3...8.0.0-alpha.4](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.3...8.0.0-alpha.4)


## 7.6.2

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.
* Fix/ckeditor quick upload response by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#479](https://github.com/MasaCMS/MasaCMS/pull/479)

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.7 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.14 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.19 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.14 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Cross-Site Request Forgery improvements

**Full Changelog**: [7.6.1...7.6.2](https://github.com/MasaCMS/MasaCMS/compare/7.6.1...7.6.2)


## 7.5.7

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.7 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.14 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.19 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.14 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Cross-Site Request Forgery improvements

**Full Changelog**: [7.5.6...7.5.7](https://github.com/MasaCMS/MasaCMS/compare/7.5.6...7.5.7)


## 7.4.14

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.7 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.14 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.19 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.14 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Cross-Site Request Forgery improvements

**Full Changelog**: [7.4.13...7.4.14](https://github.com/MasaCMS/MasaCMS/compare/7.4.13...7.4.14)


## 7.3.19

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.7 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.14 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.19 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.14 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Cross-Site Request Forgery improvements

**Full Changelog**: [7.3.18...7.3.19](https://github.com/MasaCMS/MasaCMS/compare/7.3.18...7.3.19)


## 7.2.14

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.7 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.14 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.19 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.14 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Cross-Site Request Forgery improvements

**Full Changelog**: [7.2.13...7.2.14](https://github.com/MasaCMS/MasaCMS/compare/7.2.13...7.2.14)


## 8.0.0-alpha.3

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

This release brings the 8.0 alpha line up to date with the security fixes shipped in Masa CMS 7.6.1. It contains some additional features on top of 8.0.0-alpha.2.

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

The multiple critical and high vulnerabilities fixed in Masa CMS 7.6.1 also affected the 8.0.0-alpha.2 codebase.

#### What is fixed ?
{: .no_toc }

* The vulnerabilities fixed in 7.6.1 have been merged into the 8.0 alpha line.

#### What versions are affected?
{: .no_toc }

Masa CMS 8.0.0-alpha.2 is affected.

#### What should you upgrade ?
{: .no_toc }

* If you're evaluating Masa CMS 8.0.0-alpha.2, you should upgrade to 8.0.0-alpha.3.

### What's Changed
{: .no_toc }

* Unauthenticated Path Traversal improvements
* Unauthenticated Remote Code Execution improvements
* Add tests for local file storage and asset browser functionality by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#458](https://github.com/MasaCMS/MasaCMS/pull/458)
* Add nginx configuration file for URL rewriting rules by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#460](https://github.com/MasaCMS/MasaCMS/pull/460)

**Full Changelog**: [8.0.0-alpha.2...8.0.0-alpha.3](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.2...8.0.0-alpha.3)


## 7.6.1

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.1 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.6 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.18 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.13 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Path Traversal improvements
* Unauthenticated Remote Code Execution improvements

**Full Changelog**: [7.6.0...7.6.1](https://github.com/MasaCMS/MasaCMS/compare/7.6.0...7.6.1)


## 7.5.6

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.1 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.6 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.18 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.13 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Path Traversal improvements
* Unauthenticated Remote Code Execution improvements

**Full Changelog**: [7.5.5...7.5.6](https://github.com/MasaCMS/MasaCMS/compare/7.5.5...7.5.6)


## 7.4.13

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.1 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.6 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.18 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.13 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Path Traversal improvements
* Unauthenticated Remote Code Execution improvements

**Full Changelog**: [7.4.12...7.4.13](https://github.com/MasaCMS/MasaCMS/compare/7.4.12...7.4.13)


## 7.3.18

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.1 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.6 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.18 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.13 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Path Traversal improvements
* Unauthenticated Remote Code Execution improvements

**Full Changelog**: [7.3.17...7.3.18](https://github.com/MasaCMS/MasaCMS/compare/7.3.17...7.3.18)


## 7.2.13

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical and high vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4, 7.5 and 7.6 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.6, you should update to version 7.6.1 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.5, you should update to version 7.5.6 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.18 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.13 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Unauthenticated Path Traversal improvements
* Unauthenticated Remote Code Execution improvements

**Full Changelog**: [7.2.12...7.2.13](https://github.com/MasaCMS/MasaCMS/compare/7.2.12...7.2.13)


## 8.0.0-alpha.2

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

This release brings the 8.0 alpha line up to date with the security fixes shipped in Masa CMS 7.5.5. It contains no additional features on top of 8.0.0-alpha.1.

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

The multiple critical, high and moderate vulnerabilities fixed in Masa CMS 7.5.5 also affected the 8.0.0-alpha.1 codebase.

#### What is fixed ?
{: .no_toc }

* The vulnerabilities fixed in 7.5.5 have been merged into the 8.0 alpha line.

#### What versions are affected?
{: .no_toc }

Masa CMS 8.0.0-alpha.1 is affected.

#### What should you upgrade ?
{: .no_toc }

* If you're evaluating Masa CMS 8.0.0-alpha.1, you should upgrade to 8.0.0-alpha.2.

### What's Changed
{: .no_toc }

* Expression Evaluation improvements
* Privilege escalation improvements
* SSRF improvements
* SQL injection protection improvements
* Redirect improvements

Full Changelog: [8.0.0-alpha.1...8.0.0-alpha.2](https://github.com/MasaCMS/MasaCMS/compare/8.0.0-alpha.1...8.0.0-alpha.2)


## 7.6

### What's Changed
{: .no_toc }

#### New features
{: .no_toc }

* Allow for setting 'admindomain' to be a list

#### Bug fixes
{: .no_toc }

* Set correct oderNo when inserting content with topOrBottom set to "bottom" by @boris-schwarz in [#415](https://github.com/MasaCMS/MasaCMS/pull/415)
* 449 content type templates from global modules are never found settingsbeancfc property typo by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#450](https://github.com/MasaCMS/MasaCMS/pull/450)
* Shared file pool urls generate incorrect paths causing 404 errors by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#452](https://github.com/MasaCMS/MasaCMS/pull/452)
* Enhance sanitizeHref function to improve security and handle edge cases for URL sanitization
* Additional tests for sanitizehref by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#453](https://github.com/MasaCMS/MasaCMS/pull/453)

Thank you [@jindalvinay](https://github.com/jindalvinay) and [@lbojko81](https://github.com/lbojko81) for your help with the bug fixes.

**Full Changelog**: https://github.com/MasaCMS/MasaCMS/compare/7.5.5...7.6.0


## 7.5.5

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.5, you should update to version 7.5.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.12 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Expression Evaluation improvements
* Privilege escalation improvements
* SSRF improvements
* SQL injection protection improvements
* Redirect improvements

Full Changelog: [7.5.4...7.5.5](https://github.com/MasaCMS/MasaCMS/compare/7.5.4...7.5.5)


## 7.4.12

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.5, you should update to version 7.5.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.12 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Expression Evaluation improvements
* Privilege escalation improvements
* SSRF improvements
* SQL injection protection improvements
* Redirect improvements

Full Changelog: [7.4.11...7.4.12](https://github.com/MasaCMS/MasaCMS/compare/7.4.11...7.4.12)


## 7.3.17

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.5, you should update to version 7.5.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.12 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Expression Evaluation improvements
* Privilege escalation improvements
* SSRF improvements
* SQL injection protection improvements
* Redirect improvements

Full Changelog: [7.3.16...7.3.17](https://github.com/MasaCMS/MasaCMS/compare/7.3.16...7.3.17)


## 7.2.12

## Security Vulnerability Fix
{: .no_toc }

### What was the issue ?
{: .no_toc }

We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.

### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.5, you should update to version 7.5.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.4, you should update to version 7.4.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.17 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.12 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

## What's Changed
{: .no_toc }

* Expression Evaluation improvements
* Privilege escalation improvements
* SSRF improvements
* SQL injection protection improvements
* Redirect improvements

Full Changelog: [7.2.11...7.2.12](https://github.com/MasaCMS/MasaCMS/compare/7.2.11...7.2.12)


## 8.0.0-alpha.1

{: .warning }
This is an alpha release. It is not intended for production use. Breaking changes are expected.

### Overview
{: .no_toc }

Masa CMS 8.0 is a major release focused on **expanded engine support**, **security hardening**, and **removal of deprecated features**. This alpha release marks the first milestone of the 8.0 series and adds support for Adobe ColdFusion 2025, Lucee 7, and BoxLang, alongside significant clean-up of legacy code.

### New: Supported CFML Engines
{: .no_toc }

Masa CMS 8.0 expands the list of supported CFML engines:

- **Adobe ColdFusion 2025** — now officially supported
- **Lucee 7** — now officially supported
- **BoxLang** — now officially supported

### BoxLang Compatibility
{: .no_toc }

Masa CMS 8.0 introduces broad compatibility with BoxLang. Extensive changes have been made across the codebase to ensure Masa CMS runs correctly on the BoxLang engine.

{: .important }
**Database creation is not supported in the BoxLang installation wizard.** When installing Masa CMS on BoxLang, the database must be created manually before running the setup.

### Security Improvements
{: .no_toc }

- BCrypt log rounds increased from 10 to 12 for stronger password hashing
- **Encryption default changed to SHA-256** — the default hash algorithm is now SHA-256 (previously MD5)
- **All passwords are now hashed with BCrypt** — the `encryptPasswords` Java-enabled setting has been removed; BCrypt is always used
- CSRF token generation hardened

### Dropped Engine Support
{: .no_toc }

{: .important }
Masa CMS 8.0 drops support for older CFML engines. Please upgrade your engine before migrating to 8.0.

The following CFML engines are **no longer supported** as of 8.0:

- **Adobe ColdFusion 2021 and earlier** — Adobe ColdFusion 2023 or 2025 is required
- **Lucee 5.4 and earlier** — Lucee 6 or 7 is required

### Breaking Changes & Removals
{: .no_toc }

The following features and settings have been **removed** in 8.0:

- **Legacy Sessions removed** — the `UseLegacySessions` setting has been removed. This was deprecated in 7.5. Only modern session management is supported going forward.
- **AWS S3 ACL support removed** — the `storeSetACL` setting and S3 ACL handling have been removed from application settings.
- **Razuna integration removed** — the Razuna file manager integration and its CKEditor plugin have been fully removed.
- **Non-BCrypt password functionality removed** — the `bCryptPassword` setting and the Java-enabled `encryptPasswords` option have been removed. BCrypt is now the only supported password hashing method.
- **Unsupported locales** removed
- Outdated Docker setup files removed

### Testing
{: .no_toc }

- TestBox dependency updated to version 6.5.0
- Test runner (`runner.cfm`) enhanced with detailed coverage options
- New unit tests added for `utility.cfc` date helper functions
- `contentIntervals.cfc` test coverage significantly expanded (including `alignToWeekday` and `GetNthDayOfMonth`)
- Unit tests added for blockfactor validation

Full Changelog: [7.5.4...8.0.0-alpha.1](https://github.com/MasaCMS/MasaCMS/compare/7.5.4...8.0.0-alpha.1)


## 7.5.4

### What's Changed
{: .no_toc }

- Allow dots in field names for sorting validation by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#424](https://github.com/MasaCMS/MasaCMS/pull/424)

Full Changelog: [7.5.3...7.5.4](https://github.com/MasaCMS/MasaCMS/compare/7.5.3...7.5.4)


## 7.4.11

### What's Changed
{: .no_toc }

- Allow dots in field names for sorting validation by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#424](https://github.com/MasaCMS/MasaCMS/pull/424)

Full Changelog: [7.4.11...7.4.10](https://github.com/MasaCMS/MasaCMS/compare/7.4.11...7.4.10)


## 7.3.16

### What's Changed
{: .no_toc }

- Allow dots in field names for sorting validation by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#424](https://github.com/MasaCMS/MasaCMS/pull/424)

Full Changelog: [7.3.16...7.3.15](https://github.com/MasaCMS/MasaCMS/compare/7.3.16...7.3.15)


## 7.2.11

### What's Changed
{: .no_toc }

- Allow dots in field names for sorting validation by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#424](https://github.com/MasaCMS/MasaCMS/pull/424)

Full Changelog: [7.2.11...7.2.10](https://github.com/MasaCMS/MasaCMS/compare/7.2.11...7.2.10)


## 7.5.3

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerabilities have been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.10 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.15 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.10 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

### What's Changed
{: .no_toc }
- Npm audit fixes
- CSRF improvements
- SQL injection protection improvements
- Redirect improvements

Full Changelog: [7.5.2...7.5.3](https://github.com/MasaCMS/MasaCMS/compare/7.5.2...7.5.3)


## 7.4.10

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerabilities have been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.10 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.15 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.10 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

### What's Changed
{: .no_toc }
- CSRF improvements
- SQL injection protection improvements
- Redirect improvements

Full Changelog: [7.4.9...7.4.10](https://github.com/MasaCMS/MasaCMS/compare/7.4.9...7.4.10)


## 7.3.15

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerabilities have been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.10 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.15 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.10 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

### What's Changed
{: .no_toc }
- CSRF improvements
- SQL injection protection improvements
- Redirect improvements

Full Changelog: [7.3.14...7.3.15](https://github.com/MasaCMS/MasaCMS/compare/7.3.14...7.3.15)


## 7.2.10

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed multiple critical, high and moderate vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerabilities have been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.3 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.10 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.15 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.10 immediately. This can be done by applying a manual update.

If an immediate upgrade is not possible, review the workarounds in the security advisories.

### What's Changed
{: .no_toc }
- CSRF improvements
- SQL injection protection improvements
- Redirect improvements

Full Changelog: [7.2.9...7.2.10](https://github.com/MasaCMS/MasaCMS/compare/7.2.9...7.2.10)


## 7.5.2

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a high vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerability has been fixed. A few bugs are fixed as well

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.9 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.14 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.9 immediately. This can be done by applying a manual update.

### What's Changed
{: .no_toc }
- Fixes Bug [#395](https://github.com/MasaCMS/MasaCMS/issues/395) key [columns] doesn't exist (beanFeed) by [@kb3hcg](https://github.com/kb3hcg) in [#396](https://github.com/MasaCMS/MasaCMS/pull/396)
- Add default parameters for objectParams by [@titiscan](https://github.com/titiscan) in [#400](https://github.com/MasaCMS/MasaCMS/pull/400)
- Skip empty styles in content rendering by [@titiscan](https://github.com/titiscan) in [#399](https://github.com/MasaCMS/MasaCMS/pull/399)
- Fix Shadowbox styling and functionality issues by [@titiscan](https://github.com/titiscan) in [#402](https://github.com/MasaCMS/MasaCMS/pull/402)


### New Contributors
{: .no_toc }
- [@kb3hcg](https://github.com/kb3hcg) made their first contribution in [#396](https://github.com/MasaCMS/MasaCMS/pull/396)

Full Changelog: [7.5.1...7.5.2](https://github.com/MasaCMS/MasaCMS/compare/7.5.1...7.5.2)

## 7.4.9

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a high vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.9 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.14 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.9 immediately. This can be done by applying a manual update.

Full Changelog: [7.4.8...7.4.9](https://github.com/MasaCMS/MasaCMS/compare/7.4.8...7.4.9)

## 7.3.14

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a high vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.9 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.14 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.9 immediately. This can be done by applying a manual update.

Full Changelog: [7.3.13..7.3.14](https://github.com/MasaCMS/MasaCMS/compare/7.3.13...7.3.14)

## 7.2.9

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a high vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3, 7.4 and 7.5 are affected.

#### What should you upgrade ?
{: .no_toc }
- If you’re on Masa CMS 7.5, you should update to version 7.5.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
- If you’re on Masa CMS 7.4, you should update to version 7.4.9 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.3, you should update to version 7.3.14 immediately. This can be done by applying a manual update.
- If you’re on Masa CMS 7.2, you should update to version 7.2.9 immediately. This can be done by applying a manual update.

Full Changelog: [7.2.8...7.2.9](https://github.com/MasaCMS/MasaCMS/compare/7.2.8...7.2.9)


## 7.5.1

### What's Changed
{: .no_toc }

- Fixed ACF Remote Functions for userBean.cfc by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu)
- Fixed ACF Remote Functions for filebrowser.cfc by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu)
- Fixed a very smal JS bug on an emai by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#364](https://github.com/MasaCMS/MasaCMS/pull/364)
- Use correct variable for deferred module by [@boris-schwarz](https://github.com/boris-schwarz) in [#382](https://github.com/MasaCMS/MasaCMS/pull/382)
- replace configbean usage in setup process by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#386](https://github.com/MasaCMS/MasaCMS/pull/386)

### New Contributors
{: .no_toc }

* [@boris-schwarz](https://github.com/boris-schwarz) made their first contribution in [#382](https://github.com/MasaCMS/MasaCMS/pull/382)

Full Changelog: [7.5.0...7.5.1](https://github.com/MasaCMS/MasaCMS/compare/7.5.0...7.5.1)

## 7.5.0

### What's Changed
{: .no_toc }

- Azure multitenant ad by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#351](https://github.com/MasaCMS/MasaCMS/pull/351)
- Defer module.js to avoid blocking page rendering by [@nolanerck](https://github.com/nolanerck) in [#352](https://github.com/MasaCMS/MasaCMS/pull/352)
- Fix incorrect syntax by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#355](https://github.com/MasaCMS/MasaCMS/pull/355)
- Fix filebrowser path for browsing files with CKEditor by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#356](https://github.com/MasaCMS/MasaCMS/pull/356)
- Add context to jquery.min.js path by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#362](https://github.com/MasaCMS/MasaCMS/pull/362)
- Upgrade 7.4.8 error by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#359](https://github.com/MasaCMS/MasaCMS/pull/359)
- Implement indexfileinapi setting correctly by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#363](https://github.com/MasaCMS/MasaCMS/pull/363)
- Update dependancies by [@plimpens](https://github.com/plimpens) in [#360](https://github.com/MasaCMS/MasaCMS/pull/360)
- Add 'UseLegacySessions' setting to deprecation warnings by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#368](https://github.com/MasaCMS/MasaCMS/pull/368)
- Set size of the password field in tusers table to 100 instead of 50. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#371](https://github.com/MasaCMS/MasaCMS/pull/371)
- Add 'NonBCryptPasswords' setting to deprecation warnings by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#369](https://github.com/MasaCMS/MasaCMS/pull/369)
- Deprecate setstoreacl by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#370](https://github.com/MasaCMS/MasaCMS/pull/370)
- Update hash encrypt encode v2 by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#364](https://github.com/MasaCMS/MasaCMS/pull/364)
- Fix saving the canonical url by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#373](https://github.com/MasaCMS/MasaCMS/pull/373)


### New Contributors
{: .no_toc }

* [@plimpens](https://github.com/plimpens) made their first contribution in [#360](https://github.com/MasaCMS/MasaCMS/pull/360)

Full Changelog: [7.4.8...7.5.0](https://github.com/MasaCMS/MasaCMS/compare/7.4.8...7.5.0)


## 7.4.8

### What's Changed
{: .no_toc }

- Unsupported deprecated locales by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#332](https://github.com/MasaCMS/MasaCMS/pull/332)
- Bugfix filebrowser by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#336](https://github.com/MasaCMS/MasaCMS/pull/336)
- Upgrade fw1 update servicelist by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#331](https://github.com/MasaCMS/MasaCMS/pull/331)
- Add deprecation warning for 'UnSupportedLocale' by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#334](https://github.com/MasaCMS/MasaCMS/pull/334)
- Try / Catch reading the fileinfo for an alleged image. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#337](https://github.com/MasaCMS/MasaCMS/pull/337)
- Add support for "open in new window" option within folder grid layout by [@titiscan](https://github.com/titiscan) in [#338](https://github.com/MasaCMS/MasaCMS/pull/338)
- Update ConfigBean to set a default on mfadayslinkvalid by [@wtconsulting](https://github.com/wtconsulting) in [#329](https://github.com/MasaCMS/MasaCMS/pull/329)
- Update filebrowser.js by [@wtconsulting](https://github.com/wtconsulting) in [#328](https://github.com/MasaCMS/MasaCMS/pull/328)

### New Contributors
{: .no_toc }

* [@titiscan](https://github.com/titiscan) made their first contribution in [#310](https://github.com/MasaCMS/MasaCMS/pull/338)

Full Changelog: [7.4.7...7.4.8](https://github.com/MasaCMS/MasaCMS/compare/7.4.7...7.4.8)

## 7.4.7

### What's Changed
{: .no_toc }

- Fix: site bundle files query invalid syntax by [@ryan-carmody](https://github.com/ryan-carmody) in [#310](https://github.com/MasaCMS/MasaCMS/pull/310)
- Fix the enableDynamicContent setting by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#303](https://github.com/MasaCMS/MasaCMS/pull/303)
- Typo fix in filemanager by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#309](https://github.com/MasaCMS/MasaCMS/pull/309)
- Create a complete admin path returnURL to redirect too. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#318](https://github.com/MasaCMS/MasaCMS/pull/318)
- ApiUtility - component not found on upgrade. Needs to be uppercase A by [@ptutty](https://github.com/ptutty) in [#281](https://github.com/MasaCMS/MasaCMS/pull/281)
- Add '"swiss german (switzerland)"' to resourceBundleFactory by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#312](https://github.com/MasaCMS/MasaCMS/pull/312)
- Remove unneeded 'Browse Assets' button. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#300](https://github.com/MasaCMS/MasaCMS/pull/300)
- Fix issue in imagedetails.cfm by [@bdavieswbs](https://github.com/bdavieswbs) in [#295](https://github.com/MasaCMS/MasaCMS/pull/295)
- File Browser Update by [@wtconsulting](https://github.com/wtconsulting) in [#311](https://github.com/MasaCMS/MasaCMS/pull/311)


### New Contributors
{: .no_toc }

* [@ryan-carmody](https://github.com/ryan-carmody) made their first contribution in [#310](https://github.com/MasaCMS/MasaCMS/pull/310)
* [@ptutty](https://github.com/ptutty) made their first contribution in [#281](<(https://github.com/MasaCMS/MasaCMS/pull/281)>)
* [@bdavieswbs](https://github.com/bdavieswbs) made their first contribution in [#295](https://github.com/MasaCMS/MasaCMS/pull/295)
* [@wtconsulting](https://github.com/wtconsulting) made their first contribution in [#311](https://github.com/MasaCMS/MasaCMS/pull/311)

Full Changelog: [7.4.6...7.4.7](https://github.com/MasaCMS/MasaCMS/compare/7.4.6...7.4.7)


## 7.4.6

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about multiple high and critical vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
* The mentioned vulnerabilities have been fixed.
* Additional security improvements have been made.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.6 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.8 immediately. This can be done by applying a manual update.

### What's Changed
{: .no_toc }

* Sections can act as fieldsets by [@grantshepert](https://github.com/grantshepert)
* Disable enableMuraTag, enableDynamicContent and sharableRemoteSessions by default
* Additional security improvements have been made

Full Changelog: [7.4.5...7.4.6](https://github.com/MasaCMS/MasaCMS/compare/7.4.5...7.4.6)

## 7.3.13

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about multiple high and critical vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
* The mentioned vulnerabilities have been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.6 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.8 immediately. This can be done by applying a manual update.

### What's Changed
{: .no_toc }

* Disable enableMuraTag, enableDynamicContent and sharableRemoteSessions by default
* Additional security improvements have been made

Full Changelog: [7.3.12...7.3.13](https://github.com/MasaCMS/MasaCMS/compare/7.3.12...7.3.13)

## 7.2.8

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about multiple high and critical vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }
* The mentioned vulnerabilities have been fixed.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.6 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.13 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.8 immediately. This can be done by applying a manual update.

### What's Changed
{: .no_toc }

* Disable enableMuraTag, enableDynamicContent and sharableRemoteSessions by default
* Additional security improvements have been made

Full Changelog: [7.2.7...7.2.8](https://github.com/MasaCMS/MasaCMS/compare/7.2.7...7.2.8)

## 7.4.5

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a critical vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
* The mentioned vulnerability has been fixed.
* Additional security improvements have been made.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.7 immediately. This can be done by applying a manual update.

### What's Changed
{: .no_toc }

* Also include content that is excluded from site search in the related… by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#241](https://github.com/MasaCMS/MasaCMS/pull/241)
* Add jQuery for a11y checker plugin in CKEditor. We cannot alway rely … by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#243](https://github.com/MasaCMS/MasaCMS/pull/243)
* Destroy CKEditor instances when closeing the modal. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#250](https://github.com/MasaCMS/MasaCMS/pull/250)
* Bugfix/code improvements by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in  [#267](https://github.com/MasaCMS/MasaCMS/pull/267)
* Added an extra check if the javaLoader is actually available to load … by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#266](https://github.com/MasaCMS/MasaCMS/pull/266)
* Update all jQuery v3.7.0 files to jQuery v3.7.1 files. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#265](https://github.com/MasaCMS/MasaCMS/pull/265)
*  Issue 235: object become unclickable by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#257](https://github.com/MasaCMS/MasaCMS/pull/257)
* Put a maxlength on 'displayIntervalEvery'. by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#253](https://github.com/MasaCMS/MasaCMS/pull/253)
* Added general improvments by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#264](https://github.com/MasaCMS/MasaCMS/pull/264)
* Issue 261: lucee6 fixes by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#262](https://github.com/MasaCMS/MasaCMS/pull/262)
* replaced sanitizeValue() call and updated sanitizedValue() by [@OriCat101](https://github.com/OriCat101) in [#259](https://github.com/MasaCMS/MasaCMS/pull/259)
* Bugfix/rendering assets by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#268](https://github.com/MasaCMS/MasaCMS/pull/268)

### New Contributors
{: .no_toc }
*   [@OriCat101](https://github.com/OriCat101) made their first contribution in [#259](https://github.com/MasaCMS/MasaCMS/pull/259)

Full Changelog: [7.4.4...7.4.5](https://github.com/MasaCMS/MasaCMS/compare/7.4.4...7.4.5)

## 7.3.12
### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a critical vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
* The mentioned vulnerability has been fixed.
* Additional security improvements have been made.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.7 immediately. This can be done by applying a manual update.

Full Changelog: [7.3.11...7.3.12](https://github.com/MasaCMS/MasaCMS/compare/7.3.11...7.3.12)

## 7.2.7
### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }
We've been informed about a critical vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }
* The mentioned vulnerability has been fixed.
* Additional security improvements have been made.

#### What versions are affected?
{: .no_toc }
Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.5 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.12 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.7 immediately. This can be done by applying a manual update.

Full Changelog: [7.2.6...7.2.7](https://github.com/MasaCMS/MasaCMS/compare/7.2.6...7.2.7)

## 7.4.4
### What's Changed
{: .no_toc }

* fix issue with validation of properties in inline edit by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#204](https://github.com/MasaCMS/MasaCMS/pull/204)
* Add a PGP key for confidential vulnerability reprts. by [@jochemd](https://github.com/jochemd) in [#228](https://github.com/MasaCMS/MasaCMS/pull/228)
* #161 wordfilter setting portcullis by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#227](https://github.com/MasaCMS/MasaCMS/pull/227)
* Security improvements by [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) in [#235](https://github.com/MasaCMS/MasaCMS/pull/235)
* Update filebrowser.cfc by [@jimblesphere](https://github.com/jimblesphere) in [#226](https://github.com/MasaCMS/MasaCMS/pull/226)
* Fixed #230 Related Content Advanced Search by [@no3rdw](https://github.com/no3rdw) in [#231](https://github.com/MasaCMS/MasaCMS/pull/231)
* Allow for custom objectconfigurator position options by [@no3rdw](https://github.com/no3rdw) in [#233](https://github.com/MasaCMS/MasaCMS/pull/233)

### New Contributors
{: .no_toc }
* [@jeroenweareorangeeu](https://github.com/jeroenweareorangeeu) made their first contribution in [#227](https://github.com/MasaCMS/MasaCMS/pull/227)

Full Changelog: [7.4.3...7.4.4](https://github.com/MasaCMS/MasaCMS/compare/7.4.3...7.4.4)

## 7.4.3
### What's Changed
{: .no_toc }

* fix issue with validation of properties in inline edit by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#204](https://github.com/MasaCMS/MasaCMS/pull/204)
* Update catnav.cfc to fix null pointer exception by [@no3rdw](https://github.com/no3rdw) in [#201](https://github.com/MasaCMS/MasaCMS/pull/201)
* fixed keepMetaKeywords conditional by [@no3rdw](https://github.com/no3rdw) in [#199](https://github.com/MasaCMS/MasaCMS/pull/199)
* #212 fix layout issue with managing categories when editing content node by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#213](https://github.com/MasaCMS/MasaCMS/pull/213)
* #209 include inherited class extensions in condition to show or hide … by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#211](https://github.com/MasaCMS/MasaCMS/pull/211)
* #208 fixing styling on notifyEditor by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#210](https://github.com/MasaCMS/MasaCMS/pull/210)
* Added Category Name to Local Index Advanced Filter Field List by [@no3rdw](https://github.com/no3rdw) in [#215](https://github.com/MasaCMS/MasaCMS/pull/215)
* improve condition to check if razuna is enabled before throwing a dep… by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#221](https://github.com/MasaCMS/MasaCMS/pull/221)
* improve entityname sanitization by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#219](https://github.com/MasaCMS/MasaCMS/pull/219)
* Feature/216 azure ad support for sso by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#217](https://github.com/MasaCMS/MasaCMS/pull/217)

### New Contributors
{: .no_toc }
* [@no3rdw](https://github.com/no3rdw) made their first contribution in [#201](https://github.com/MasaCMS/MasaCMS/pull/201)

Full Changelog: [7.4.2...7.4.3](https://github.com/MasaCMS/MasaCMS/compare/7.4.2...7.4.3)

## 7.4.2
### Security Vulnerability Fix
{: .no_toc }
#### What was the issue ?
{: .no_toc }

We've been informed of multiple vulnerabilities in Masa CMS.
#### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.
* Security fixes from the MuraLabs repository have been copied over to Masa CMS.
* Multiple dependancies have been updated to their latest releases.
* Unused dependancies have been removed.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.11 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.6 immediately. This can be done by applying a manual update.

Full Changelog: [7.4.1...7.4.2](https://github.com/MasaCMS/MasaCMS/compare/7.4.1...7.4.2)

## 7.3.11
### Security Vulnerability Fix
{: .no_toc }
#### What was the issue ?
{: .no_toc }

We've been informed of multiple vulnerabilities in Masa CMS.
#### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.
* Security fixes from the MuraLabs repository have been copied over to Masa CMS.
* Multiple dependancies have been updated to their latest releases.
* Unused dependancies have been removed.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.11 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.6 immediately. This can be done by applying a manual update.

Full Changelog: [7.3.10...7.3.11](https://github.com/MasaCMS/MasaCMS/compare/7.3.10...7.3.11)

## 7.2.6

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of multiple vulnerabilities in Masa CMS.

#### What is fixed ?
{: .no_toc }

* The mentioned vulnerabilities have been fixed.
* Security fixes from the MuraLabs repository have been copied over to Masa CMS.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3 and 7.4 are affected.

#### What should you upgrade ?
{: .no_toc }

* If you’re on Masa CMS 7.4, you should update to version 7.4.2 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.
* If you’re on Masa CMS 7.3, you should update to version 7.3.11 immediately. This can be done by applying a manual update.
* If you’re on Masa CMS 7.2, you should update to version 7.2.6 immediately. This can be done by applying a manual update.

Full Changelog: [7.2.5...7.2.6](https://github.com/MasaCMS/MasaCMS/compare/7.2.5...7.2.6)

## 7.4.1
### What's Changed
{: .no_toc }

* fix issue with ids in db update script by [@guustnieuwenhuis](https://github.com/guustnieuwenhuis) in [#157](https://github.com/MasaCMS/MasaCMS/issues/157)
* Replace hard-coded references to /admin directory by [@jimblesphere](https://github.com/jimblesphere) in [#177](https://github.com/MasaCMS/MasaCMS/issues/177)
* Update filebrowser.cfc by [@chexy](https://github.com/chexy) in [#175](https://github.com/MasaCMS/MasaCMS/issues/175)
* error when related content is scheduled, missing column parentType by [@sejourla](https://github.com/sejourla) in [#174](https://github.com/MasaCMS/MasaCMS/issues/174)
* Update database driver created by setup for MySQL/Lucee by [@quetwo](https://github.com/quetwo) in [#141](https://github.com/MasaCMS/MasaCMS/issues/141)
* fixed broken styling on categories tab
* fixed broken styling on component editing (front-end)
* fixed StructKeyDelete function by [@ejespersen-AMS](https://github.com/ejespersen-AMS)
* fixed class extensions in components

Full Changelog: [7.4.0...7.4.1](https://github.com/MasaCMS/MasaCMS/compare/7.4.0...7.4.1)

## 7.4.0
### What's Changed
{: .no_toc }
* updated default theme to the latest version
* updated mura.js to the latest version
* new setting showextensionsindefault to show the basic tab extended attributes below the editor
* new search module
* new primarynav module
* new gotofirstchild module
* new nextprevnav module
* new gattedasset module
* new button module
* new info module
* new media module
* reviewed navigation module
* reviewed form module
* reviewed image module
* reviewed CTA module

## 7.4.0-beta.3

## 7.3.10

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of an authentication bypass vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }

The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3 and 7.4-beta are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.3, you should update to version 7.3.10 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.

## 7.2.5

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of an authentication bypass vulnerability in Masa CMS.

#### What is fixed ?
{: .no_toc }

The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2, 7.3 and 7.4-beta are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.2, you should update to version 7.2.5 immediately. This can be done by applying a manual update.

## 7.3.9

### What's Changed
{: .no_toc }

* Update filebrowser.cfc by @jimblesphere in #128
* fix empty admin minified JS files
* replace We Are Orange with We Are North (https://www.wearenorth.eu/updates/we-are-north-now-not-orange-heres-why/)

Full Changelog: [7.3.8...7.3.9](https://github.com/MasaCMS/MasaCMS/compare/7.3.8...7.3.9)


## 7.4.0-beta.2

fixed an issue with empty generated javascript files


## 7.4.0-beta.1

This is a pre-release version of 7.4 including the follow updates:

* update for the default theme
* new setting showextensionsindefault to show the basic tab extended attributes below the editor
* new search module
* new primarynav module
* new gotofirstchild module
* new nextprevnav module


## 7.3.8

Bug fixes for:

* [#99](https://github.com/MasaCMS/MasaCMS/issues/99)
* [#116](https://github.com/MasaCMS/MasaCMS/issues/116)
* [#117](https://github.com/MasaCMS/MasaCMS/issues/117)

and CKEditor update to version 4.19.1


## 7.4.0-alpha.2

This is a pre-release version of 7.4 including the follow updates:

* new Gatted Asset module
* reviewed Navigation module


## 7.3.7

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of a path traversal vulnerability in Masa CMS [CVE-2021-42183](https://nvd.nist.gov/vuln/detail/CVE-2021-42183).

#### What is fixed ?
{: .no_toc }

The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2 and 7.3 are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.2, you should update to version 7.2.4 immediately. This can be done by applying a manual update.


## 7.2.4

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of a path traversal vulnerability in Masa CMS [CVE-2021-42183](https://nvd.nist.gov/vuln/detail/CVE-2021-42183).

#### What is fixed ?
{: .no_toc }

The mentioned vulnerability has been fixed.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2 and 7.3 are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.2, you should update to version 7.2.4 immediately. This can be done by applying a manual update.


## 7.3.6

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of a XSS security vulnerability in the Masa CMS administrator.

#### What is fixed ?
{: .no_toc }

Additional protection against XSS attacks is implemented to further secure the Masa CMS administrator.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2 and 7.3 are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.2, you should update to version 7.2.3 immediately. This can be done by applying a manual update.


## 7.2.3

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of a XSS security vulnerability in the Masa CMS administrator.

#### What is fixed ?
{: .no_toc }

Additional protection against XSS attacks is implemented to further secure the Masa CMS administrator.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2 and 7.3 are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.2, you should update to version 7.2.3 immediately. This can be done by applying a manual update.


## 7.4.0-alpha.1

This is a pre-release version of 7.4 including the follow updates:

* updated mura.js to the latest version
* new Button module
* new Info module
* new Media module
* reviewed Form module
* reviewed Image module
* reviewed CTA module


## 7.3.5

### Bug fixes
{: .no_toc }

* bug fixes for
  * [issue 74](https://github.com/MasaCMS/MasaCMS/issues/74)
  * fixes for integration with s3 in File Browser


## 7.3.4

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of a XSS security vulnerability in the Masa CMS administrator.

#### What is fixed ?
{: .no_toc }

Additional protection against XSS attacks is implemented to further secure the Masa CMS administrator.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2 and 7.3 are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.3, you should update to version 7.3.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.


## 7.3.3

### Bug fixes
{: .no_toc }

* bug fixes for
  * [issue 75](https://github.com/MasaCMS/MasaCMS/issues/75)
  * JS error when publishing a page with an undefined canonicalurl
  * JS error when starting inline editing

## 7.3.2

### Bug fixes
{: .no_toc }

* bug fixes for
  * [issue 65](https://github.com/MasaCMS/MasaCMS/issues/65)
  * [issue 66](https://github.com/MasaCMS/MasaCMS/issues/66)
  * [issue 70](https://github.com/MasaCMS/MasaCMS/issues/70)

## 7.3.1

### Bug fixes
{: .no_toc }

* Improved extended attributes UI in the content manager
* Adobe ColdFusion compatibility fixes
* Improve customUI tab labels [issue 56](https://github.com/MasaCMS/MasaCMS/issues/56)
* bug fixes for
  * [issue 41](https://github.com/MasaCMS/MasaCMS/issues/41)
  * [issue 43](https://github.com/MasaCMS/MasaCMS/issues/43)
  * [issue 44](https://github.com/MasaCMS/MasaCMS/issues/44)
  * [issue 45](https://github.com/MasaCMS/MasaCMS/issues/45)
  * [issue 51](https://github.com/MasaCMS/MasaCMS/issues/51)


## 7.3

### New features
{: .no_toc }

* New interface for editing content and components in the [Masa CMS Administrator](/content/adding-content/via-administrator/)
* New [File Browser](/content/managing-content/filebrowser/)
* File Browser enabled by default
* Introducing a [deprecation warnings module](/deprecations/deprecation_warnings/)
* Introducing the [Masa Scope](/front-end-layout-manager/m-tag/masa-scope/)
* ORM Assembler is now in BETA
* Changed the default theme to [MasaBootstrap5](https://github.com/MasaCMS/MasaBootstrap5)

### Bug fixes
{: .no_toc }

* Old, unused code from Advertisement Manager removed from codebase
* Fixed a tenacious JavaScript console error
* ORM Scaffolder option list and option values list were incorrectly displayed

### Deprecations
{: .no_toc }

* Deprecated Mura Scope and tag
* Deprecated Razuna integration
* Deprecated Simple Forms
* [Documented deprecations](/deprecations/list-of_deprecations/)
* [Documented deprecations inherited from Mura 7.1](/deprecations/mura-deprecations/)

## 7.2.2

### Security Vulnerability Fix
{: .no_toc }

#### What was the issue ?
{: .no_toc }

We've been informed of a XSS security vulnerability in the Masa CMS administrator.

#### What is fixed ?
{: .no_toc }

Additional protection against XSS attacks is implemented to further secure the Masa CMS administrator.

#### What versions are affected?
{: .no_toc }

Masa CMS versions 7.2 and 7.3 are affected.

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.3, you should update to version 7.3.4 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.


## 7.2.1

### Security Vulnerability Fix
{: .no_toc }


#### What was the issue ?
{: .no_toc }

We’ve been informed of a security vulnerability that allows any user to request files outside the asset folder from the server.

#### What is fixed ?
{: .no_toc }

We’ve improved the security around the assets API endpoint that is affected, to validate that the user can only request assets from the assets folder. In the process we’ve also applied restrictions to the asset upload endpoint, so that only logged in editors can upload assets.

#### What versions are affected?
{: .no_toc }

Only Masa CMS version 7.2 is affected

#### What should you upgrade ?
{: .no_toc }

If you’re on Masa CMS 7.2, you should update to version 7.2.1 immediately. This can be done by using the “Update Masa CMS Core” option in the menu of the Masa CMS Administrator or by applying a manual update.


## 7.2

### Mura CMS becomes Masa CMS
{: .no_toc }

* Renamed Mura CMS to Masa CMS
* Replaced Mura CMS logo's with Masa CMS logo's
* Removed Mura CMS contributor agreement
* Removed obsolete Docker config
* Removed CKFinder license
* Bugfixes

### New features
{: .no_toc }

* Setting for enabling/disabling File Manager, disabled by default
* New image upload in CKEditor, without using CKFinder
