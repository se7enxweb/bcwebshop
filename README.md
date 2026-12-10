# bcwebshop

> **Final release: deprecated in Exponential 6.0.15. Version 0.8.6 is the last release of this extension.**
>
> Exponential 6.0.15 includes what this extension added to the shop in the kernel: the basket under a name you choose
> (`/shop/cart/`), the US customer account handler `bcusauser` (city and phone in the customer's address), the
> corrected customer address form and the hardened wish list. On top of that the kernel shop now has a store dashboard,
> permanent order receipts and a "My orders" page. Use the kernel's shop on Exponential 6.0.15 and later. This
> extension stays available, unchanged, for Exponential 6.0.14 and earlier.

**Official status:** Officially Approved for Exponential 6 (6.0.14 and earlier).

## What replaces what

| bcwebshop | Exponential 6.0.15 kernel |
|---|---|
| Its own copy of the `shop` module (`modules/shop/`, `ExtensionRepositories[]=bcwebshop` in `module.ini`) | The kernel's `shop` module (`kernel/shop/`), which now contains the fixes this copy carried. Remove the extension and the kernel's module is used. |
| The `shop/cart` view (`modules/shop/cart.php`) | `shop.ini [BasketSettings] BasketViewName=cart`: `/shop/cart/` shows the basket, and every redirect, form action and breadcrumb of the checkout follows it. `/shop/basket/` keeps working for old links. The kernel ships `design/standard/templates/shop/cart.tpl`. |
| US customer account handler `bcusauser` (`shopaccounthandlers/bcusausershopaccounthandler.php`, `shopaccount.ini [AccountSettings] Handler=bcusauser`) | The same handler name in the kernel: `kernel/classes/shopaccounthandlers/bcusausershopaccounthandler.php`, class `bcusauserShopAccountHandler`. It stores the address line as city and keeps the phone number; orders written with the older place field still display. Select it with `shopaccount.ini [AccountSettings] Handler=bcusauser` in your own settings override. |
| Customer address form with state, ZIP code, city and phone (`shop/userregister`) | The kernel's `shop/userregister` collects `State`, `Zip`, `City` (with a fallback to `Place`) and an optional `Phone`, and requires address line 1 (not line 2). |
| Its copies of the `ezuser` account handler and the `ezdefault` confirm order handler | The kernel's own `ezuser` and `ezdefault` handlers. |
| Wish list fix: only positive whole-number ids, and only the wish list's own items are removed (0.8.3) | In the kernel: `shop/wishlist` takes only positive whole-number ids, and `eZWishList::removeItem()` removes only items of that wish list. |
| Its copy of the kernel's `eZExecution` class (kernel override, up to 0.8.4) | Already removed in 0.8.5; the kernel's own class is used. |
| Site settings in `settings/` (`content.ini` preview design, `site.ini` regional and mail settings, three `image.ini` aliases) and the admin2 favicon set | No kernel replacement: these belonged to one site. If a site relies on any of them, copy those values into its own `settings/override/` or siteaccess settings. |

Also in the kernel shop since 6.0.15: the store dashboard (`shop/dashboard`) with fourteen order statuses, permanent
order receipts (`shop/orderreceipt/<token>`), "My orders" for signed-in customers (`shop/myorders`), sorting on every
column of the order list, and a cart page for sites that use Exponential's React front end.

## Documentation

- Upgrading to 6.0.15, the shop basket view name and the shop fixes:
  [English](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/bc/6.0/shop-basket-view-name.md),
  [Deutsch](https://github.com/se7enxweb/exponential/blob/main/doc/ger-de/bc/6.0/view-name-des-shop-warenkorbs.md)
- Upgrading to 6.0.15, the wish list:
  [Wish list `removeItem()` only removes its own items](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/bc/6.0/wish-list-remove-item.md)
- Shop account handlers, including `bcusauser`:
  [Shop account handlers](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/help/e-commerce/extending/shop-account-handlers.md)
- Features: [Store dashboard](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/features/6.0/store-dashboard.md),
  [Order receipts](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/features/6.0/order-receipts.md),
  [My orders](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/features/6.0/my-orders.md),
  [Order list sorting](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/features/6.0/order-list-sorting.md)
- Help: [E-commerce, start here](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/help/e-commerce/e-commerce-start-here.md),
  [The shop and the cart on a React site](https://github.com/se7enxweb/exponential/blob/main/doc/eng-us/help/react/shop-and-cart.md)
- [Changelog 6.0.15](https://github.com/se7enxweb/exponential/blob/main/doc/changelogs/6.0/6.0.15.md) (upgrade step 23)

## Moving to the kernel's shop

1. Upgrade to Exponential 6.0.15.
2. Remove `bcwebshop` from `[ExtensionSettings] ActiveExtensions[]` in `settings/override/site.ini.append.php` (and
   any siteaccess `ActiveAccessExtensions[]=bcwebshop`), and from your project: `composer remove se7enxweb/bcwebshop`.
   The extension ships its own copy of the `shop` module; removing it makes sure the 6.0.15 kernel module is the one in
   use.
3. If you used the US account handler, select it in your own settings, for example
   `settings/override/shopaccount.ini.append.php`:

   ```ini
   [AccountSettings]
   Handler=bcusauser
   ```

4. If your basket lived at `/shop/cart/`, set the view name, for example in
   `settings/override/shop.ini.append.php`:

   ```ini
   [BasketSettings]
   BasketViewName=cart
   ```

5. If a custom `shop/userregister.tpl` marks address line 2 as required, move the mark to line 1.
6. Regenerate the autoloads and clear the caches: `php bin/php/ezpgenerateautoloads.php -e` and
   `php bin/php/ezcache.php --clear-all` (or `./console exp:velocity deploy --kernel` under Velocity).
7. Check the basket, the checkout and the order list (Webshop tab).

Orders, VAT rules, currencies and discount rules are kernel tables; they stay as they are.

## Exponential 6.0.14 and earlier

The extension keeps working there as before. It provides a simple way to extend the default Exponential web shop
within an extension, customized for customers in the USA:

- its own copy of the `shop` module, with a `shop/cart` view;
- the `bcusauser` shop account handler, which keeps city, state, ZIP code and phone in the customer's address and is
  selected in `settings/shopaccount.ini`;
- its own copies of the `ezuser` account handler and the `ezdefault` confirm order handler.

Activate it with `ActiveExtensions[]=bcwebshop` in `settings/override/site.ini.append.php`, then regenerate the
autoloads and clear the caches. Changes per release are in [CHANGELOG.md](CHANGELOG.md).
