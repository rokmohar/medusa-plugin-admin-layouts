# Changelog

All notable changes to this project are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-21

### Changed

- Requires Medusa 2.25: peer dependencies `@medusajs/admin-sdk`, `@medusajs/framework`, `@medusajs/js-sdk` and
  `@medusajs/medusa` move to `~2.25.0`.
- Section catalog regenerated from Medusa 2.25.1. Its pages and section ids are the same as in 2.23.0.
- Development dependencies updated to their latest versions compatible with Medusa 2.25, including awilix 14.

## [0.2.0] - 2026-11-24

### Added

- Section catalog of Medusa 2.23.0 admin pages: the audit log pages (`audit_log.list`, `audit_log.details`),
  `core:UserRoleSection` on `user.details`, `core:permissions` on `role.details`, and `core:RequiredPermissionsSection`
  on more detail pages.

### Changed

- Requires Medusa 2.23 with React 19, `@medusajs/ui` 4.3, `@tanstack/react-query` 5.107 and zod 4.6.
- Built with Medusa 2.23's plugin build (Vite 8), so the admin bundle works in the Medusa 2.23 admin.

## [0.1.1] - 2026-10-29

### Added

- TypeScript types for page names and section ids: `defineAdminLayouts` suggests the zones and `core:` ids of the
  supported Medusa version, and an id that doesn't exist on a page is a type error. The types `CatalogZone`,
  `CoreEntryId`, `SectionName`, `WidgetId` and `ZoneLayoutInput` are exported.
- **Settings → Admin layouts** lists each page's sections with their ids in their current order, each with a copy
  button.
- **Settings → Admin layouts** has a search, and shows only customized pages unless **Show pages with Medusa's default
  layout** is on.

### Changed

- **Copy as code** output is formatted like Prettier formats `medusa-config.ts` with single quotes, so it pastes
  without reformatting.
- The settings page has an "Admin layouts" breadcrumb.

## [0.1.0] - 2026-10-29

### Added

- `defineAdminLayouts` to hide, move, reorder and replace core sections of admin pages from `medusa-config.ts`,
  validated at boot.
- `lock` option that keeps hidden and replaced sections hidden in users' personal layouts.
- **Settings → Admin layouts** page that lists every page's layout source and copies layouts saved in the admin as code.
- Section catalog of Medusa 2.22.1 admin pages, generated with `yarn catalog`.

[0.2.0]: https://github.com/rokmohar/medusa-plugin-admin-layouts/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/rokmohar/medusa-plugin-admin-layouts/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/rokmohar/medusa-plugin-admin-layouts/releases/tag/v0.1.0
