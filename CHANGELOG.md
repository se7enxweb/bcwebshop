# Changelog

## 0.8.6 (2026-12-10)

Final release. Deprecated in Exponential 6.0.15.

- Updated: README states that the extension is deprecated in Exponential 6.0.15, whose kernel shop includes what it added (the basket view name `cart`, the `bcusauser` account handler, the address form and wish list fixes), with a table of what replaces each feature, links to the kernel documentation and the steps to move over
- Updated: composer.json marks the package abandoned in favor of se7enxweb/exponential, with a deprecation description
- Updated: Version 0.8.6 in ezinfo.php and extension.xml, with a deprecation description
- Added: CHANGELOG.md

The extension keeps working, unchanged, on Exponential 6.0.14 and earlier.

## 0.8.5 (2026-12-09)

- Removed: the old copy of the kernel's eZExecution class (kernel override)

## 0.8.4 (2026-12-03)

- Updated: official status Approved

## 0.8.3 (2026-12-01)

- Updated: Composer type exponential-extension
- Fixed: the shop module's wish list takes only positive whole-number ids and compares options without reading missing keys
- Added: CI through the shared extension workflow

## 0.8.2 (2026-10-29)

- Updated: Composer license, homepage and funding metadata
