# ruvelo.github.io

The Ruvelo homepage: https://ruvelo.github.io/

Two static pages with the brand assets in `assets/`, copied from [Ruvelo/.github](https://github.com/Ruvelo/.github/tree/main/brand), and one stylesheet, `assets/site.css`. No build step: open the files in a browser.

## The catalogue

**What Ruvelo is, then the work.** The homepage (`index.html`) doesn't sell a platform: it says the software is well made, lightweight and looked after (the hero). Under it the Laravel packages, in the order that serves us best, never labelled as such: the four flagships as large cards with their screenshots (Device, QR Code, Errors, Inbox; no install command, no badges), then three families: **Drop-in successors** (`#laravel-dev`: packages that replace an upstream that stopped before Laravel 13, same API and config), **Features for your app** (`#laravel`, with Security Alerts and Security Advisories, the PHP core under every alerts package) and **In Filament** (`#filament`). Within a family, cards go in order of Packagist downloads, without saying so. A quiet line under the catalogue, and the footer, lead to the other platforms.

**Other platforms** (`platforms/index.html`) holds the rest: **Security alerts** (`#security`, WordPress, Symfony, Magento, PrestaShop, Shopware, Craft CMS, Statamic) and **WordPress plugins** (`#wordpress`), with a by-platform row. Old homepage links (`#wordpress`, `#security`, `#magento`, `#pkg-wp-…`) are sent there by the homepage's script.

Re-order a family when downloads shift (`https://packagist.org/packages/ruvelo/<repo>.json`, `downloads.monthly`). Download counts are deliberately not shown. Keep the counts in the intros and the platform chips in step with the cards.

Each card links from `#pkg-<repo>` and holds:

- the name and version (`data-repo` fetches the latest release tag; the version in the HTML is the fallback),
- a one-line pitch, taken from the package README's opening line,
- the install command, exactly as the README gives it, with a copy button,
- "Works with" badges linking to the cards of the packages it integrates with (mark anything not released yet with `· next release`),
- "Also for" badges linking to the same package on another platform (Feedback, Inbox and Help Center exist for Laravel and WordPress),
- links: demo (or WordPress Playground), docs, GitHub, Packagist when the package is on Packagist, and the release zip for WordPress plugins.

A badge pointing at a card on the other page links there (`platforms/#pkg-…` from the homepage, `../#pkg-…` from the other page). `data-platform` (`laravel`, `php`, `wordpress`, `magento`, `prestashop`, `shopware`, `craft`, `statamic`, `symfony`) picks the logo badge on the thumbnail, from each page's inline sprite (Simple Icons, CC0). Thumbnails are 352×220 WebP files in `assets/thumbs/<repo>.webp`.

When a package ships, add its card to its page. The homepage ends with **The Ruvelo Five** (`#five`): Compact, Correct, Clear, Complete, Customisable, what every package is built to. The other platforms page keeps its **Better together** list (`#together`): add a line there when a package integrates with another.

## Checking it

Before pushing: the page must parse as valid HTML (the [Nu validator](https://validator.w3.org/nu/) reports no errors), every `#` link must point to an id on its page, every local file must exist, and every external link must answer 200.
