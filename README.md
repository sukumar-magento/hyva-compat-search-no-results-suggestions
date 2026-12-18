# Mage2Expert No Results Suggestions – Hyvä Compatibility

Makes [Mage2Expert No Results Suggestions](https://magentoexpert.co.in/extensions/search-no-results-suggestions.html) work on stores that use the
[Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, suggestion and fallback strategies, the search
report and admin settings. This module only replaces its Luma storefront templates with Hyvä versions.

Without it, the "You might be interested in..." products on Hyvä are shown one per row with unstyled
Luma markup and RequireJS add-to-cart widgets that do not run, and the "Did you mean" line is drawn as a
second notice box inside the "no results" notice.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert No Results Suggestions](https://magentoexpert.co.in/extensions/search-no-results-suggestions.html) (`mage2expert/module-search-no-results-suggestions`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-search-no-results-suggestions
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → No Results Suggestions**:

- "Did you mean" links (catalog or category fuzzy match, or the misspelling map) inside the
  "Your search returned no results" notice
- "You might be interested in..." products (best sellers, most viewed, new products or a curated category)
  as a Hyvä product grid with add to cart, wishlist and compare
- The Luma stylesheet is not loaded on Hyvä pages; no RequireJS
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the base module's two search templates are replaced by Tailwind versions that use the base
module's blocks and Hyvä's own product card renderer. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
