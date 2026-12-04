# Acquired.com for WooCommerce

Securely accept Cards, Apple Pay & Google Pay on your store using Acquired.com.

## Development

### Requirements

- PHP 8.2+ on the command line (the plugin itself runs on PHP 8.1+)
- Composer 2
- Git (used to apply a patch to Mozart during `composer install`)
- Node.js 18

### Setup

Install the dependencies and build the assets:

```
composer install
npm ci
npx mix
```

### Scoped dependencies

Guzzle and PHP-DI are scoped with [Mozart](https://github.com/coenjacobs/mozart) so they can't conflict with other plugins that bundle different versions. `composer install` and `composer update` install Mozart and run it. Mozart writes the scoped code to `src/Dependencies/` under the `AcquiredComForWooCommerce\Dependencies\` namespace. The folder is generated, so don't edit or commit it.

Mozart isn't installed globally or as a dev dependency. It has its own small Composer project in `tools/mozart/`, with its own lock file, so its dependencies can't clash with the plugin's or with your global Composer packages. `tools/` isn't part of the release.

On Windows, `composer install` prints two `Cannot create symbolic link` errors while it installs Mozart. They're harmless: Composer unpacks Mozart again another way and carries on.

#### The Mozart patch

Mozart 1.2.3 has a bug on Windows: it skips the function files of `symfony/deprecation-contracts` and `ralouphie/getallheaders`, but still deletes them from `vendor/`. `tools/mozart/patches/mozart-windows-files.patch` fixes it, and [composer-patches](https://github.com/cweagans/composer-patches) applies it every time Mozart is installed. The install output shows `Patching coenjacobs/mozart`.

When a Mozart release fixes the bug, remove the patch: delete its entry from `extra.patches` in `tools/mozart/composer.json` and the patch file, then run:

```
composer --working-dir=tools/mozart patches-relock
composer --working-dir=tools/mozart update coenjacobs/mozart
```

Commit `tools/mozart/composer.json`, `composer.lock` and `patches.lock.json`.

#### Updating Mozart

```
composer --working-dir=tools/mozart update
```

Commit `tools/mozart/composer.lock` afterwards. If the patch no longer applies to the new release, the update stops with `No available patcher was able to apply patch`. Check whether that release already fixes the bug, and if so, remove the patch as described above.

Import dependencies by their scoped namespace:

```php
use AcquiredComForWooCommerce\Dependencies\GuzzleHttp\Client;
```

To add a new library the plugin uses (not a dev tool like PHPUnit), add it to `require` **and** to `extra.mozart.packages` in `composer.json`, then run `composer update`. A library missing from `extra.mozart.packages` isn't scoped.

### Commands

| Task                    | Command                |
|-------------------------|------------------------|
| PHP lint                | `composer lint`        |
| PHP lint, auto-fix      | `composer fix`         |
| Static analysis         | `composer analyse`     |
| Unit tests              | `composer test`        |
| JS lint                 | `npm run lint:js`      |
| Build JS for production | `npx mix --production` |
