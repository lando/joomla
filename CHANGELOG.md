## {{ UNRELEASED_VERSION }} - [{{ UNRELEASED_DATE }}]({{ UNRELEASED_LINK }})

## v1.10.2 - [December 19, 2026](https://github.com/lando/joomla/releases/tag/v1.10.2)

* Updated to [@lando/php@1.13.1](https://github.com/lando/php/releases/tag/v1.13.1) to fix MariaDB 11 client `ERROR 2026` TLS errors when tools pass `--defaults-file`

## v1.10.1 - [December 12, 2026](https://github.com/lando/joomla/releases/tag/v1.10.1)

* Fixed MySQL 8.4 startup failure by removing hardcoded `mysql_native_password` authentication [lando/mysql#69](https://github.com/lando/mysql/issues/69)
* Removed `--ansi` flag from composer tooling command to prevent escape codes in redirected output
* Updated to [@lando/php@1.13.0](https://github.com/lando/php/releases/tag/v1.13.0) to fix Xdebug log permissions after root builds and enable `mod_headers` and `mod_expires` by default on Apache
* Fixed Composer installation failures during legacy `hirak/prestissimo` cleanup and fixed a `mysqldump` warning with MariaDB 11.4 and 11.8
* Updated to [@lando/nginx@1.6.0](https://github.com/lando/nginx/releases/tag/v1.6.0) via `@lando/php` so Nginx workers can read PHP-created files as `www-data`
* Fixed MySQL 8.2+ startup failure by replacing removed `expire_logs_days` with `binlog_expire_logs_seconds`
* Fixed `mysql:8` startup failure by using the MySQL 8 config instead of the 5.7 config
* Updated to [@lando/mysql@1.6.1](https://github.com/lando/mysql/releases/tag/v1.6.1)
* Updated to [@lando/postgres@1.6.1](https://github.com/lando/postgres/releases/tag/v1.6.1)

## v1.10.0 - [February 20, 2026](https://github.com/lando/joomla/releases/tag/v1.10.0)

* Updated `@lando/php` to `^1.11.1`
* Added automatic promotion of npm `edge` tag to `latest` on GitHub release publish
* Updated to [@lando/php@1.10.0](https://github.com/lando/php/releases/tag/v1.10.0)
* Updated to [@lando/mariadb@1.8.0](https://github.com/lando/mariadb/releases/tag/v1.8.0)
* Updated to [@lando/postgres@1.6.0](https://github.com/lando/postgres/releases/tag/v1.6.0)
* Updated to [@lando/argv@1.2.0](https://github.com/lando/argv/releases/tag/v1.2.0)

## v1.9.0 - [September 4, 2025](https://github.com/lando/joomla/releases/tag/v1.9.0)

* Switched images to [bitnamilegacy](https://github.com/bitnami/containers/issues/83267) namespace
* Updated to [@lando/mariadb@1.7.0](https://github.com/lando/mariadb/releases/tag/v1.7.0)
* Updated to [@lando/mysql@1.6.0](https://github.com/lando/mysql/releases/tag/v1.6.0)
* Updated to [@lando/php@1.8.0](https://github.com/lando/php/releases/tag/v1.8.0)
* Updated to [@lando/postgres@1.5.0](https://github.com/lando/postgres/releases/tag/v1.5.0)
* Updated default `nginx` version to `1.29`

## v1.8.0 - [December 9, 2024](https://github.com/lando/joomla/releases/tag/v1.8.0)

* Optimized for `midcore`
* Updated to [@lando/mariadb@1.6.3](https://github.com/lando/mariadb/releases/tag/v1.6.3).
* Updated to [@lando/mssql@1.4.3](https://github.com/lando/mssql/releases/tag/v1.4.3).
* Updated to [@lando/mysql@1.4.4](https://github.com/lando/mysql/releases/tag/v1.4.4).
* Updated to [@lando/php@1.6.3](https://github.com/lando/php/releases/tag/v1.6.3).
* Updated to [@lando/postgres@1.4.4](https://github.com/lando/postgres/releases/tag/v1.4.4).

## v1.7.3 - [December 6, 2024](https://github.com/lando/joomla/releases/tag/v1.7.3)

* Updated the version index.md to get Docuverse page to build correctly.

## v1.7.2 - [December 4, 2024](https://github.com/lando/joomla/releases/tag/v1.7.2)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.24](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.24).

## v1.7.1 - [November 4, 2024](https://github.com/lando/joomla/releases/tag/v1.7.1)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.18](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.18).

## v1.7.0 - [October 25, 2024](https://github.com/lando/joomla/releases/tag/v1.7.0)

* Updated release process to generate an edge release when stable releases are created.

  * Removed unnecessary dependency lando/nginx.

## v1.6.0 - [October 18, 2024](https://github.com/lando/joomla/releases/tag/v1.6.0)

* Updated lando/php to v1.5.0.

## v1.5.0 - [September 30, 2024](https://github.com/lando/joomla/releases/tag/v1.5.0)

* Updated lando/mariadb to v1.5.0.
* Updated lando/mysql to v1.3.0.

## v1.4.1 - [September 6, 2024](https://github.com/lando/joomla/releases/tag/v1.4.1)

## Bug Fixes

* Fixed bug causing default `proxy` settings to be clobbered by user specified ones
* Switched to `mysql` command for MariaDB 10.3.x and below [#39](https://github.com/lando/joomla/issues/39)

## Internal

* Updated DevOps to use new `lando exec`
* Updated `ubuntu` test runners to `24.04`

## v1.4.0 - [May 15, 2024](https://github.com/lando/joomla/releases/tag/v1.4.0)

* Updated mariadb plugin. [#51](https://github.com/lando/mariadb/issues/51)

## v1.3.0 - [March 8, 2024](https://github.com/lando/joomla/releases/tag/v1.3.0)

* Updated to latest database services.

## v1.2.1 - [March 4, 2024](https://github.com/lando/joomla/releases/tag/v1.2.1)

### Fixes

* Improved `database` selection for purposes of `config` loading, fixes some `database` bootup issues when the `database` type is overridden downstream

## v1.2.0 - [February 26, 2024](https://github.com/lando/joomla/releases/tag/v1.2.0)

### New Features

* Added support for `php:8.3`

### Internal

* Updated to `@lando/php@1.2.0`
* Added config testing.

## v1.1.0 - [February 20, 2024](https://github.com/lando/joomla/releases/tag/v1.1.0)

* Included ability to specify `database: mssql` in the `config` section to maintain backwards compatibility. [@lando/mssql#31](https://github.com/lando/mssql/issues/31)

## v1.0.1 - [January 4, 2024](https://github.com/lando/joomla/releases/tag/v1.0.1)

  * Fixed regression issue with proxy URLs.

## v1.0.0 - [December 7, 2023](https://github.com/lando/joomla/releases/tag/v1.0.0)

  * Dialed fully for `lando update`

## v0.9.0 - [July 3, 2023](https://github.com/lando/joomla/releases/tag/v0.9.0)

  * Removed bundle-dependencies and version-bump-prompt from plugin.
  * Updated package to use prepare-release-action.
  * Updated documentation to reflect new release process.

## v0.8.0 - [February 26, 2022](https://github.com/lando/joomla/releases/tag/v0.8.0)

* Add compatibility for MySQL 8.x [lando/lando#1426](https://github.com/lando/lando/issues/1462)

## v0.7.0 - [December 12, 2022](https://github.com/lando/joomla/releases/tag/v0.7.0)
  * Added bundle-dependencies to release process.
  * Fixed bug in plugin dogfooding test.

## IN DEVELOPMENT

## v0.6.0 - [September 8, 2022](https://github.com/lando/joomla/releases/tag/v0.6.0)

* HYPERDRIVED

## v0.5.0 - [January 10, 2022](https://github.com/lando/joomla/releases/tag/v0.5.0)

Lando is **free** and **open source** software that relies on contributions from developers like you! If you like Lando then help us spend more time making, updating and supporting it by [contributing](https://github.com/sponsors/lando).

* Initial Release
