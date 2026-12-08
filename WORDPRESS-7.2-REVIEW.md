# WordPress 7.2 — Code Review & Vulnerability Report

**Reviewed artifact:** this repo @ `arena/dbdb190c-wordpress`
**Upstream identity:** `WordPress/WordPress` tag `7.2`, commit `911ec97ba04253128a0d7c90a0dad65341a33ca4`, 2026‑12‑08
**Baseline for regressions:** `7.1.5` (plus `7.1`–`7.1.4`, `7.0.9`, `6.9.12` for specific historical claims)
**Tooling actually available:** `bash`, `git`, `curl`, `gh`, `node`, `python3`. **No PHP binary, no MySQL, no browser.**
**Date:** 2026‑12‑08

---

## 0) Executive summary

1. **No exploitable security vulnerability found.** I probed the classes that matter and the 7.2-new surface (Abilities API `core/content-query` / `core/users-query` / `core/settings-get`, AI Client, client-side media pipeline). Details of what came back clean are in §3.
2. **Two defensible defects, both in the new client-side media pipeline.** §1.1 is a new-in-7.2 dead code path on the front end. §1.2 is an invariant mismatch in `wp_get_media_library_mode()`.
3. **Six things I initially flagged were wrong**, because I trusted a plausible-sounding premise instead of the primary source. They are retracted with evidence in §7. Two of them (`strtok` deprecation, `sync.js` manifest) were the most "reportable-looking" items and both are false. This is exactly why the WordPress program closes unverified reports.
4. **Do not file anything on HackerOne from this document.** None of it has a working PoC, and the program's stated policy is that *"Submitting an unverified report from an automated scan or AI agent is not acceptable… will be closed as spam."*

---

## 1) Defects

### 1.1 `wp_enqueue_media()` enqueues `media-frame-upload` on the front end, where the handle is never registered — dead code, guaranteed by the function's own docblock

**Severity:** Low–Normal (dead code / broken promise in 7.2-new code; no security impact)
**Introduced:** 7.2 (the call did not exist in 7.1.5)
**Files:** `wp-includes/media.php:5306`, `wp-includes/script-loader.php:1502` vs `:1404–1525`

`wp_enqueue_media()` is public API and is called on the front end in core itself (`wp-includes/widgets/class-wp-widget-media.php:407`, `wp-includes/customize/class-wp-customize-media-control.php:69`, `wp-includes/customize/class-wp-customize-header-image-control.php:73`). In 7.2 it gained:

```php
// wp-includes/media.php:5306, inside wp_enqueue_media()
wp_enqueue_media_frame_upload();
```

with this documented intent (`wp-includes/media.php:4916`):

```php
 * @since 7.2.0 Also enqueues the client-side upload integration for the media frame on cross-origin isolated screens.
```

and this contract in the same function's own helper (`wp-includes/media.php:6927`):

```php
// wp_enqueue_media() can run on the front end, where there is no screen.
$screen = function_exists( 'get_current_screen' ) ? get_current_screen() : null;
```

But the handle it ultimately enqueues is registered **only inside `if ( is_admin() ) {`**, which spans `wp-includes/script-loader.php:1404`–`1525`:

```php
if ( is_admin() ) {
    …
    $scripts->add( 'media-upload-pipeline', "/wp-admin/js/media-upload-pipeline$suffix.js", array( … ), false, 1 );   // :1499
    …
    $scripts->add( 'media-frame-upload', "/wp-admin/js/media-frame-upload$suffix.js", array( 'media-views', 'media-upload-pipeline' ), false, 1 ); // :1502
    …
}   // closes at :1525
```

Those three handles appear **nowhere else in the codebase** (`grep -rn "'media-frame-upload'" --include='*.php' .` returns exactly two hits: the `wp_admin`-only registration above, and the call site in `media.php`).

**Consequences, precisely:**

1. `WP_Dependencies::enqueue()` stores the unknown handle in `queued_before_register`:

   ```php
   } elseif ( ! isset( $this->registered[ $handle[0] ] ) ) {
       $this->queued_before_register[ $handle[0] ] = null; // $args
   ```
   Nothing ever registers it on a front-end request, so no `<script>` is printed and the pipeline silently does not load. This is harmless-looking but it means the documented 7.2 behaviour cannot occur.

2. **Unexpected side effect:** `_wp_enqueue_media_upload_pipeline_script()` sets the `settings_added` marker *after* calling `wp_enqueue_script( $handle )` (`media.php:6919–6925`), and then calls `wp_add_inline_script( 'media-upload-pipeline', … )` with `settings['isBlockEditor']` and the full `wp_get_media_library_upload_settings()` payload. `wp_add_inline_script()` does not check registration either. The result is an orphan inline script attached to a handle that will never print — but it *does* get stored in `wp_scripts()->registered['media-upload-pipeline']->extra['before']` if anything later registers that handle.

**Fix:** either register the three handles unconditionally (they are tiny; `media-frame-upload.js` is 3 lines of glue and `media-upload-pipeline.js` is 5.4 KB), or make `wp_enqueue_media()` only call `wp_enqueue_media_frame_upload()` when `is_admin()`, which is what the registration already assumes. The second is a one-line change and matches the existing code layout:

```php
if ( is_admin() ) {
    wp_enqueue_media_frame_upload();
}
```

**Repro (static, verified):**

```bash
# 1. the call exists in wp_enqueue_media(), which runs on the front end
grep -n "wp_enqueue_media_frame_upload()" wp-includes/media.php

# 2. the registration is inside is_admin()
sed -n '1404p;1499,1505p;1525p' wp-includes/script-loader.php

# 3. and nowhere else
grep -rn "'media-frame-upload'" --include='*.php' .

# 4. and the function itself anticipates the front end
sed -n '6925,6932p' wp-includes/media.php
```

**Where to file:** Trac, component `Media`, milestone `7.2.x`, keywords `has-patch, needs-testing`.

---

### 1.2 `wp_get_media_library_mode()` disagrees with `wp-admin/upload.php` for a saved value of `"0"`, contrary to its docblock

**Severity:** Low (correctness; changes whether `Document-Isolation-Policy` is sent to a page that renders in the other mode)
**File:** `wp-includes/media.php:6757–6774` (fallback at `:6773`)
**Counterpart it claims to mirror:** `wp-admin/upload.php:133–138`
**Introduced:** 7.2 (function is new)

`upload.php`:

```php
$modes = array( 'grid', 'list' );
if ( isset( $_GET['mode'] ) && in_array( $_GET['mode'], $modes, true ) ) {
    $mode = $_GET['mode'];
    update_user_option( get_current_user_id(), 'media_library_mode', $mode );
} else {
    $mode = get_user_option( 'media_library_mode', get_current_user_id() ) ? get_user_option( 'media_library_mode', get_current_user_id() ) : 'grid';
}
if ( 'grid' === $mode ) { /* grid */ } else { /* list */ }
```

`get_user_option()` returns `'0'` as the **string** `'0'`, which is **falsy** in PHP, so the ternary falls through to `'grid'`; then `'grid' === '0'` is false → the screen renders **list**.

`wp_get_media_library_mode()`:

```php
$mode = get_user_option( 'media_library_mode', get_current_user_id() );
if ( in_array( $mode, $valid_modes, true ) ) {
    return $mode;
}
// As in upload.php: nothing saved renders the grid, any other value the list.
return $mode ? 'list' : 'grid';
```

`'0'` is falsy → returns **`'grid'`**. Its own docblock promises the opposite:

> "A truthy saved value outside the two known modes — one a plugin stored, say — therefore renders list mode there and resolves to `'list'` here, so callers do not isolate a page that the Media Library renders in list mode."

`'0'` is the one out-of-enum value that flips the outcome, and the docblock does not cover it.

**Impact:** `wp_set_up_cross_origin_isolation()` (`media.php:6696`) then sends `Document-Isolation-Policy: isolate-and-credentialless` to a Media Library screen that `upload.php` renders in **list** mode. Nothing in core writes `'0'`, so this needs a plugin to set the option. **Not a vulnerability — a latent bug in a documented invariant.**

**Fix** (mirror the expression literally):

```php
return 'grid' === $mode ? 'grid' : 'list';
```

**Repro table** (pure PHP semantics, no WP install needed — attach to the ticket):

| saved `media_library_mode` | `upload.php` renders | `wp_get_media_library_mode()` | |
|---|---|---|---|
| `'grid'` | grid | grid | agree |
| `'list'` | list | list | agree |
| `'foo'` | list | list | agree |
| `''`/`false` | grid | grid | agree |
| **`'0'`** | **list** | **grid** | **DISAGREE** |

```php
var_dump( (bool) '0' );                                                    // bool(false)
var_dump( '0' ? 'list' : 'grid' );                                         // "grid"
var_dump( ( '0' ? '0' : 'grid' ) === 'grid' ? 'grid' : 'list' );           // "list"
```

**Where to file:** Trac, component `Media`, milestone `7.2.x`, keywords `has-patch`.

---

## 2) Hardening notes — do **not** file these

### 2.1 `wp_is_client_side_media_processing_enabled()` trusts `is_ssl()` for "secure context"

`wp-includes/media.php:6593–6606`, **identical in 7.1.5** (line 6580), so not a 7.2 regression:

```php
$host    = strtolower( (string) strtok( $_SERVER['HTTP_HOST'] ?? '', ':' ) );
$enabled = ( is_ssl() || 'localhost' === $host || str_ends_with( $host, '.localhost' ) );
```

`is_ssl()` derives from `$_SERVER['HTTPS']`, `$_SERVER['SERVER_PORT']` and `HTTP_X_FORWARDED_PROTO`, all proxy- and request-influenced. The docblock's requirement ("SharedArrayBuffer requires a secure context") would be enforced more faithfully with `wp_is_https_supported()` (`wp-includes/https-detection.php:75`). Worst case is a silently non-functional upload pipeline — no data exposure, because the pipeline only touches files the user is already uploading.

### 2.2 `strtok()` is fragile, *not* deprecated

See §7.1. The PHP 8.4 RFC to deprecate `strtok()` **failed** (6 Yes / 27 No) and `PHP_FUNCTION(strtok)` in `php-src` (`PHP-8.4`, `PHP-8.5`, `master`) contains no `E_DEPRECATED`. `explode( ':', $host, 2 )[0]` would be clearer. Style nit, present since 7.1. **Do not file.**

### 2.3 `WP_AI_Client_HTTP_Client::prepare_wp_args()` omits `timeout` when `$options` has none

`wp-includes/ai-client/adapters/class-wp-ai-client-http-client.php:132–160` writes `$args['timeout']` only when `$options->getTimeout()` is non-null. If a caller builds its own `RequestOptions` without a timeout, `WP_Http` falls back to its default **5 s** (`wp-includes/class-wp-http.php:182`), not the intended 30 s. Hard to reach, low impact.

---

## 3) Clean results (do not report)

| Check | Result |
|---|---|
| Tree identity vs upstream `7.2` | 5 357 files, **0 differing blobs** (git blob-hash join) |
| PHP syntax, 2 072 `.php` files | 1 "error", a **false positive**: `wp-includes/php-compat/readonly.php` declares a function named `readonly`, legal only on PHP < 8.1 — which is exactly when the file is loaded |
| JSON validity, 207 `.json` files | 0 invalid |
| Literal `require`/`include` targets | 149/149 exist |
| `script-modules/registry.php` | 42/42 entries resolve |
| `script-loader-packages.php` | 65/65 entries resolve |
| `.js` syntax | 283 classic + 39 ES modules via `node --check`, 0 failures |
| `$_old_files` direction | 1 016 entries, **0** still present in 7.2 |
| BOM PHP / world-writable / executables / symlinks | 0 each |
| `eval` / `base64_decode` / `gzinflate` on request data | 0 in first-party code |
| `unserialize()` on unfiltered request input | 0 in first-party code |
| `call_user_func*` on `$_GET`/`$_POST` | 0 |
| File writes driven by `$_GET`/`$_POST` | 0 |
| SSRF in AI Client | 2/2 remote calls use **`wp_safe_remote_request()`** |
| Anonymous `wp-abilities/v1/*/run` | `rest_authorization_required_code()` → 401 |
| `core/content-query` row filter | `check_read_permission()` per row; public → `is_post_publicly_viewable()`, public-not-viewable → `edit_post`, non-public → `read_post`, `inherit` → parent with cycle guard |
| `core/content-query` input | `rest_sanitize_object()`, `parse_filter_int()` clamped at `2 ** 53`, `author => 0` explicitly rejected |
| `core/users-query` PII | `email`, `username`, `first_name`, `last_name`, `nickname`, `locale`, `registered`, `roles` all behind `get_current_user_id() === $user->ID \|\| current_user_can( 'edit_user', $user->ID )` |
| `core/users-query` enumeration | callers without `list_users` forced onto `has_published_posts` + public post types |
| `core/settings-get` | `required_capabilities => array( 'manage_options' )` |
| `core/get-environment-info` | `required_capabilities => array( 'view_site_health_checks' )` |
| `core/get-user-info` | `is_user_logged_in()`, current user only |
| WRITE abilities in 7.2 core | **none** — every core ability is `readonly => true` |

---

## 4) Bug-report template (Trac)

Use this for **§1.1 and §1.2**, one ticket each, with the repro block attached.

```
Component:      Media
Severity:       normal
Milestone:      7.2.x
Version:        7.2
Keywords:       has-patch, needs-testing

Summary
-------
<One sentence naming the function and the wrong behaviour.>

Steps to reproduce
------------------
1. <Exact command / admin path / code snippet.>
2. <Expected vs actual.>
3. <Attach the grep/sed output or screenshot.>

Expected result
---------------
<What the docblock or upload.php says should happen.>

Actual result
-------------
<What happens, with the file:line that causes it.>

Environment
-----------
- WordPress 7.2 (commit 911ec97, tag 7.2)
- PHP <version>, MySQL <version>, browser <version> (if JS)
- Relevant plugins / theme

Root cause
----------
<File:line + quoted code + one sentence on why it diverges.>

Proposed fix
------------
<Diff or single-line replacement.>

Unit test
----------
<File under tests/phpunit/tests/… and the assertion.>

Attachments
-----------
<patch.diff> <debug.log> <screenshot.png>
```

---

## 5) Where to file what

| Item | Channel |
|---|---|
| §1.1 | <https://core.trac.wordpress.org/newticket> → `Media`, attach static repro |
| §1.2 | <https://core.trac.wordpress.org/newticket> → `Media`, attach the repro table |
| §2.1–2.3 | nowhere (or `Media` / `AI` enhancement if you care) |
| §7.1–7.6 | nowhere — these are my errors |
| A *real* security bug | <https://hackerone.com/wordpress> — **PoC required**, no automated dumps |

---

## 6) If you want a genuine security finding

Only a running stack produces reportable evidence. The sanctioned environment:

```bash
git clone https://github.com/WordPress/wordpress-develop
cd wordpress-develop && docker-compose up -d      # http://localhost:8889, admin/password
```

### 6.1 Matrix for the 7.2-new Abilities surface

| # | Actor | Request | Pass condition |
|---|---|---|---|
| 1 | Subscriber | `GET wp-abilities/v1/abilities/core/content-query/run` | 401 |
| 2 | Subscriber | `…?input={"where":{"type":"post","status":["draft"]}}` | no rows |
| 3 | Author A | `…?input={"where":{"type":"post","ids":[<Author B draft>]}}` | row skipped, no `content.raw` |
| 4 | Author A | `…?input={"where":{"type":"post","ids":[<Author B private>]}}` | row skipped |
| 5 | anyone | password-protected post, `fields:["content.rendered"]` | `""` + `protected: true` |
| 6 | Subscriber | `core/users-query`, `fields:["email","roles"]` on the admin | `email: null`, no `roles` |
| 7 | Subscriber | `core/users-query`, no filter | only published authors |
| 8 | Editor | `core/settings-get` | 403 |
| 9 | Subscriber | `core/get-environment-info` | 403 |
| 10 | Editor | `core/content-query` with `where.parent` on a non-hierarchical type | 400 `content_invalid_filter` |
| 11 | any logged-in | `wp-abilities/v1/abilities/core/content-query/run` via **GET** while the ability is documented `readonly: true` | 200 (GET is the declared method) |
| 12 | any logged-in | same route with **POST** | 405 `rest_ability_invalid_method` |

---

## 7) Retractions — six claims I made and then disproved

Recording these because each one *looked* like a good bug and each one is false. Every retraction was verified against a primary source, not a secondary summary.

### 7.1 ~~`strtok()` is deprecated in PHP 8.4~~ — **false**
The PHP RFC "Deprecations for PHP 8.4" does contain a section *"Deprecate strtok() function"*. **The vote failed: 6 Yes, 27 No.** `ext/standard/string.c` on `PHP-8.4`, `PHP-8.5` and `master` emits no deprecation. Nothing to fix.

### 7.2 ~~`sync.js` in `$_old_files` is wrong~~ — **false**
I found `sync.js` absent from the 7.1–7.1.5 release trees and concluded the manifest entry was a mistake. Trac #65813 / changeset r63032 show the opposite: the file *was* shipped in 7.1, was deliberately restored, and the documented plan was to delete it again after Gutenberg PR #81683 was synced. 7.2 carrying the deletion is intentional cleanup.

### 7.3 ~~`package-lock.json` is new for bundled themes in 7.2~~ — **false**
`twentytwentyfive` has shipped `package.json` **and** `package-lock.json` since at least 7.0.9 (checked in the extracted tags). `ipsum` gaining both in 7.2 follows existing practice.

### 7.4 ~~`wp-includes/index.php` guard is a 7.2 regression~~ — **false**
Absent from every tag 6.5 → 7.2 (`gh api …/contents/wp-includes/index.php?ref=<tag>` → 404 each time). It was never shipped.

### 7.5 ~~`vips/worker.min.js` lacks a license sidecar~~ — **not a valid finding**
The `*.LICENSE.txt` convention I compared against is used **nowhere** in `wp-includes/js/dist` or `wp-admin/js` (0 files). Absence is consistent with every other bundle. The real question — LGPL obligations for bundled libvips WASM — is a Legal/packaging matter for the project, and I cannot inspect the WASM without executing it.

### 7.6 ~~`readme.html` MySQL recommendation change is a bug~~ — **not a bug**
7.1.5 recommended MySQL 8.0, 7.2 recommends 8.4, while `$required_mysql_version` remains `5.5.5`. Intended docs change.

---

## 8) Reproducibility appendix

```bash
# identity
gh api repos/WordPress/WordPress/git/ref/tags/7.2 --jq '.object'
# → sha 911ec97ba04253128a0d7c90a0dad65341a33ca4, 2026-12-08T15:24:08Z

# byte-identity
git fetch --no-tags https://github.com/WordPress/WordPress.git refs/tags/7.2:refs/tags/upstream-7.2
git ls-tree -r upstream-7.2 | awk '{print $3"  "$4}' | sort > /tmp/up.txt
git ls-tree -r HEAD          | awk '{print $3"  "$4}' | sort > /tmp/ours.txt
join -j2 -o 1.1,2.1,0 /tmp/up.txt /tmp/ours.txt | awk '$1!=$2 {print $3}'   # empty

# §1.1
grep -n "wp_enqueue_media_frame_upload()" wp-includes/media.php
sed -n '1404p;1499,1505p;1525p' wp-includes/script-loader.php
grep -rn "'media-frame-upload'" --include='*.php' .

# §1.2
grep -n "media_library_mode" wp-includes/media.php wp-admin/upload.php
php -r 'var_dump((bool) "0");'
```
