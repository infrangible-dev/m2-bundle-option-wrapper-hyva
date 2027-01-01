# Infrangible Bundle Option Wrapper Hyvä

Adapts the container that [Bundle Option Wrapper](https://www.infrangible.dev/modules/bundle-option-wrapper) adds
around each option of a bundle product to stores with a Hyvä theme.

## Features

- The container has the same ID and the same classes as in Luma, which other modules and themes can use.
- It does not have the attribute `data-option-id`: Hyvä finds the choices of the bundle with this attribute. Without this
  module, the selected products are missing in the price on the product page.

## How it works

The module replaces the template of the base module. It needs no JavaScript and works with the CSP version of the theme, too.

## Configuration

There are no settings.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-bundle-option-wrapper` 2.0

## Installation

```bash
composer require infrangible/m2-bundle-option-wrapper-hyva
bin/magento module:enable Infrangible_BundleOptionWrapperHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

## License

Infrangible Bundle Option Wrapper Hyvä is licensed under the MIT License - see the LICENSE file for details.
