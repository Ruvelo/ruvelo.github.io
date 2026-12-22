# ruvelo.github.io

The Ruvelo homepage: https://ruvelo.github.io/

A single static page (`index.html`) with the brand assets in `assets/`, copied from [Ruvelo/.github](https://github.com/Ruvelo/.github/tree/main/brand). No build step: open the file in a browser.

## The catalogue

The page opens with two rows of links: **by platform** (Laravel, WordPress, Symfony, Magento, PrestaShop, Shopware, Craft CMS, Statamic, each with its count, linking to its first card) and **by kind**. Every package has a card in one of five families, in this order: **Security alerts** (`#security`, one per platform), **WordPress plugins** (`#wordpress`), **Laravel features** (`#laravel`, features for an app), **Filament** (`#filament`) and **Laravel developer tools** (`#laravel-dev`, libraries that carry on a popular package). Keep the counts in both rows and in the intro in step with the cards. Each card links from `#pkg-<repo>` and holds:

- the name and version (`data-repo` fetches the latest release tag; the version in the HTML is the fallback),
- a one-line pitch, taken from the package README's opening line,
- the install command, exactly as the README gives it, with a copy button,
- "Works with" badges linking to the cards of the packages it integrates with (mark anything not released yet with `· next release`),
- "Also for" badges linking to the same package on another platform (Feedback, Inbox and Help Center exist for Laravel and WordPress),
- links: demo (or WordPress Playground), docs, GitHub, Packagist when the package is on Packagist, and the release zip for WordPress plugins.

`data-platform` (`laravel`, `wordpress`, `magento`, `prestashop`, `shopware`, `craft`, `statamic`, `symfony`) picks the logo badge on the thumbnail, from the page's inline sprite (Simple Icons, CC0). Thumbnails are 352×220 WebP files in `assets/thumbs/<repo>.webp`.

When a package ships, add its card to its family, and a line to **Better together** (`#together`) if it integrates with another package. Download counts are deliberately not shown.

## Checking it

Before pushing: the page must parse as valid HTML (the [Nu validator](https://validator.w3.org/nu/) reports no errors), every `#` link must point to an id on the page, every local file must exist, and every external link must answer 200.
