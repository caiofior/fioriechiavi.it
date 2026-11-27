# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

florae.it / fioriechiavi.it: a web app for building and browsing dichotomous keys for plant identification (content largely from Pignatti's *Flora d'Italia*), plus user-submitted observations, a dictionary and a map. UI text and validation messages are in Italian.

Plain PHP (no framework routing, no Composer build) on MySQL/MariaDB, using Zend Framework 2 components (Db, Cache, Session, Authentication, Config). Frontend is jQuery / jQuery UI / DataTables / TinyMCE / Bootstrap, vendored as git submodules under `js/` and `style/`. Many PHP libs under `lib/` are also submodules (see `.gitmodules`); edits inside them (e.g. `lib/geoPHP`) are not tracked by this repo.

Runs locally under Apache userdir: `http://127.0.0.1/~caiofior/florae.it/` (currently PHP 8.5).

## Request flow

1. A top-level page script (`index.php`, `user.php`, `observation.php`, `xhr.php`, …) does `require include/pageboot.php`, then `$control->setPage(__FILE__); $template->render();`.
2. `include/pageboot.php` bootstraps everything: loads `config/config.php` (`$configArray`), loads Zend (see below), builds `$db` (a `Container` subclass of `Zend\Db\Adapter\Adapter` carrying `->config`, `->cache`, `->session`, `->baseDir`), writes a CSV access log to `log/YYYY-MM.csv`, registers module autoloaders, creates `$template`/`$control`, and requires `include/session.php` (session name `abbrevia`, login/register/logout handling, sets `$user`/`$profile`).
3. `Control::setPage()` requires the matching controller `control/<page>.php`. Controllers dispatch on `$_REQUEST['action']` / `$_REQUEST['task']` and set view blocks.
4. `Template::render()` renders `template/<theme>` (configured by `template` in config, e.g. `leaf/1col.phtml`), which pulls blocks from `view/<section>/*.phtml`. Special modes:
   - POST with `xhrValidate` → outputs JSON of `$control->getValidationMessages()` (used by AJAX form validation, e.g. login).
   - POST with `xhrUpdate`+`update`+`content` → renders only the named blocks.

Globals are used heavily: `$GLOBALS['db']`, `$GLOBALS['config']`, `$GLOBALS['user']`, `$GLOBALS['profile']`, `$GLOBALS['numberAsLetters']` (captcha on forms: `check` vs base64 `expected`).

## Model layer (`lib/`)

- `lib/core/Content.php` / `ContentColl.php`: base Active-Record-style entity and collection over a `TableGateway`. Table metadata (columns, types, primary key) is read via `SHOW COLUMNS` / `SHOW INDEX` and **cached** in the filesystem cache as `metadata_<table>`. Zend `ResultSet` rows are `ArrayObject`s, not arrays; don't use `is_array()` on them.
- Domain modules each have an `Autoload.php` singleton and namespaced classes as `lib/<module>/<sub>/<Class>.php` with a `<Class>Coll.php` collection: `flora` (taxa, dico, region, linkprovider), `floraobservation`, `login`, `content`, `dictionary`, `contact`, `florasearch`, `floraexport`.

## Zend Framework loading

Zend is not installed via Composer here. `include/zendRequire.php` requires individual files from `/usr/share/php/vendor/zendframework/...`. `include/zendRequireCompiled.php` is a single concatenated file built from it by `php shell/compileZend.php`, and pageboot prefers it when present. PHP-version compatibility fixes to Zend have been patched **directly into `zendRequireCompiled.php`** (it is tracked in git); regenerating it would lose them. The compiled bundle omits some classes (e.g. `Zend\Session\Exception\InvalidArgumentException`), so a Zend exception can surface as "Class not found".

## Configuration and runtime dirs

- `config/config.php` is git-ignored; template in `install/config.php.sample`. It sets `display_errors=1`.
- Runtime dirs (git-ignored, must be writable by the web server): `cache/` (Zend filesystem cache, namespace `fioriechiavi`), `tmp/` (PHP session files), `log/`. Apache's systemd unit uses `ProtectHome=read-only`, so these paths need `ReadWritePaths` in `/etc/systemd/system/apache2.service.d/override.conf`.
- Because errors are displayed, any PHP warning/deprecation emitted before `session.php` sends headers, which makes Zend's `SessionManager::sessionExists()` return true and `setName()` throw. Treat new deprecations as page-breaking.
- After changing table schema or the metadata code in `Content.php`, clear stale metadata: `find cache -name '*-metadata_*.dat' -delete`.

## Commands

- Lint a file: `php -l <file>`
- Smoke-test a page: `curl -s http://127.0.0.1/~caiofior/florae.it/<page>.php`, then check `/var/log/apache2/error.log` (xdebug also renders errors inline in the HTML).
- Rebuild the Zend bundle: `php shell/compileZend.php` (see caveat above).
- Tests: legacy PHPUnit (`PHPUnit_Framework_TestCase`) under `test/lib/`, bootstrapping from `config/config.php` against the real DB; run e.g. `phpunit test/lib/flora/dico/DicoItemTest.php`. PHPUnit is not installed in this environment and the tests use the pre-namespaced PHPUnit API.
- DB schema: `install/sql/`, `install/data/` (DBV migrations via the `install/dbv` submodule); `shell/sqldump.sh` dumps the schema.
- `shell/` holds CLI maintenance scripts (imports from external floras, exports, sitemap, search indexing, image optimization); they bootstrap through `include/pageboot.php` with `php_sapi_name() == 'cli'`.
