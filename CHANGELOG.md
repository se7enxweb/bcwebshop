# Changelog

## 0.8.7 (2026-12-13)

For Exponential 6.0.15 and later. Sites on 6.0.14 and earlier keep 0.8.6 (composer.json now conflicts with
se7enxweb/exponential below 6.0.15).

- Removed: the extension's copies of 16 kernel classes: the shop's eZShopFunctions, eZShopFunctionCollection,
  eZShopOperationCollection, eZMultiPriceData, eZCurrencyData, eZCurrencyConverter, eZSimplePrice, eZPaymentObject,
  eZPaymentGateway, eZRedirectGateway, eZPaymentCallbackChecker, eZExchangeRatesUpdateHandler, eZECBHandler, the
  confirm order handler eZDefaultConfirmOrderHandler and the account handlers eZUserShopAccountHandler and
  bcusauserShopAccountHandler. None defined a method of its own; the 6.0.15 kernel carries every one, with what this
  extension added (basket view name, the bcusauser handler, the address form and wish list fixes). The autoload
  generator mapped the copies as kernel class overrides, and on 6.0.15 they lacked methods the kernel calls
  (eZShopFunctions::isSameOptionSelection(), the shop fetch basket_view_name), so a site that allows kernel
  overrides failed after the upgrade. The module's operation and function definitions use the kernel's classes.
- Updated: Version 0.8.7 in ezinfo.php and extension.xml.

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
