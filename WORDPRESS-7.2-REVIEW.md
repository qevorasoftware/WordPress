# WordPress 7.2 — Code Review & Vulnerability Report

**Reviewed artifact:** this repo @ `arena/dbdb190c-wordpress`
**Upstream identity:** `WordPress/WordPress` tag `7.2`, commit `911ec97ba04253128a0d7c90a0dad65341a33ca4`, 2026‑12‑08
**Baseline for regressions:** `7.1.5` (plus `7.1`–`7.1.4`, `7.0.9`, `6.9.12` for specific historical claims)
**Tooling actually available:** `bash`, `git`, `curl`, `gh`, `node`, `python3`. **No PHP binary, no MySQL, no browser.**
**Date:** 2026‑12‑08 (revision 3)

---

## 0) Executive summary

1. **No exploitable security vulnerability found — and this revision is the result of a second, adversarial pass specifically hunting for one.** Every line that *removed* a capability check, nonce, escape, or sanitizer between 7.1.5 and 7.2 was extracted and audited individually; every new 7.2 attack surface (Entity Actions/Fields API, `data-wp-html`, `edit_root` chains, ability-to-AI function resolution, `FileInputUtil` local-file reads, icon library) was traced from user input to sink. §3.1 is the resulting matrix.
2. **One real, reportable defect survives: §1.1**, the front‑end `media-frame-upload` dead enqueue.
3. **§1.2 of the previous revision was wrong and is retracted** (§6.7). The `'0'` mode claim was a shell-semantics error on my part, not a WordPress bug. I am keeping the retraction in the document rather than quietly deleting it.
4. **Two new non-security findings this revision:** §1.2 (a dead capability gate in the attachments controller — real code smell, zero security impact because the linked field already discloses the ID) and §1.3 (a hardening note on the Entity Actions capability fallback, **not** a vulnerability).
5. **Do not file anything on HackerOne from this document.** None of it has a working PoC, and the program's stated policy is that *"Submitting an unverified report from an automated scan or AI agent is not acceptable… will be closed as spam."*

---

## 1) Defects

### 1.1 `wp_enqueue_media()` enqueues `media-frame-upload` on the front end, where the handle is never registered — dead code, guaranteed by the function's own docblock

**Severity:** Low (dead code; no functional or security impact)
**Files:** `wp-includes/media.php:4928` (function), `:5306` (call), `:6958–6959` (helper); `wp-includes/script-loader.php:1404–1525` (`is_admin()` block), `:1499/1502/1504` (registrations)
**Introduced:** 7.2

`wp_enqueue_media()` calls `wp_enqueue_media_frame_upload()`, which enqueues the handle `media-frame-upload`. That handle is registered **only** inside the `is_admin()` block of `wp_default_scripts()`:

```bash
$ grep -rn "'media-frame-upload'" --include='*.php' wp-includes wp-admin
wp-includes/media.php:6959   ... wp_enqueue_script( 'media-frame-upload' );
wp-includes/script-loader.php:1502   ... wp_register_script( 'media-frame-upload', ... );
```

`wp_enqueue_media()` is explicitly documented to run on the front end — its own inline comment at `media.php:6927` says *"wp_enqueue_media() can run on the front end, where there is no screen."* `WP_Dependencies::enqueue()` on an unregistered handle records it in `queued_before_register` and never prints it, so the result is a silent no-op, not a fatal.

**Reproduce (no PHP needed):**

```
# 1. the call exists in wp_enqueue_media(), which runs on the front end
sed -n '5306p' wp-includes/media.php
# 2. the registration is inside is_admin()
sed -n '1404p;1502p' wp-includes/script-loader.php
# 3. and nowhere else
grep -rn "'media-frame-upload'" --include='*.php' wp-includes wp-admin | wc -l   # → 2
# 4. the function itself anticipates the front end
sed -n '6927p' wp-includes/media.php
```

**Where to file:** Trac, component `Media`, milestone `7.2.x`, keywords `has-patch, needs-testing`.

---

### 1.2 `WP_REST_Attachments_Controller::prepare_item_for_response()` gates the `edit-root` link on a condition that can never be true for an attachment

**Severity:** Trivial (dead condition; **no security impact**)
**File:** `wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php:1701`
**Introduced:** 7.2

```php
if (
    $edit_root_id &&
    ( 'publish' === get_post_status( $edit_root_id ) || current_user_can( 'read_post', $edit_root_id ) )
) {
```

`$edit_root_id` is always an **attachment** ID (`_wp_attachment_edit_root_id` is written by `wp_insert_attachment()` at `:1376`). Attachments are forced to `inherit` by `wp_insert_post()` (`wp-includes/post.php:4946–4947`) and by the REST schema's own `status` default and `enum` (`class-wp-rest-attachments-controller.php:2137–2138`), which allows only `inherit`, `private`, `trash`. `'publish'` is therefore **unreachable**, and the `||` reduces to `current_user_can( 'read_post', $edit_root_id )`.

The condition looks copied from the `featured_media` link in the posts controller (`class-wp-rest-posts-controller.php:2284`), where the ID is also an attachment. That copy carries the same dead branch.

**Why this is not a vulnerability:** the `edit_root` **field** is returned unconditionally in `context=edit` (`:1536–1537`) and its docblock says so explicitly: *"although the `edit_root` field still reports the ID."* Nothing is disclosed by the link that the field does not already disclose, and the core intent is documented. This is a code-smell report only, and a low-priority one.

**If it is worth a ticket at all,** the fix is to drop the unreachable branch so the code stops lying about its own policy:

```php
if ( $edit_root_id && current_user_can( 'read_post', $edit_root_id ) ) {
```

**Where to file:** Trac, component `REST API`, milestone `7.3`, keywords `good-first-bug`. Expect `wontfix`; it is not worth a HackerOne report under any reading.

---

### 1.3 Entity Actions / Entity Fields capability fallback for unknown `kind` is `edit_posts` (hardening note, **not** a vulnerability)

**Severity:** Informational
**Files:** `class-wp-rest-entity-actions-controller.php:123–150`, `class-wp-rest-entity-fields-controller.php:123–150` (identical)
**Introduced:** 7.2

`get_required_capability()` handles `postType` (→ that type's `edit_posts`, `show_in_rest` required), `taxonomy` (→ `manage_terms`, `show_in_rest` required) and `root` (→ `manage_options`), then falls through to a bare `'edit_posts'` for any other `kind`. The docblock states this is intentional so custom entity kinds stay readable behind a baseline capability.

The consequence is that any plugin registering actions or fields under a novel kind is readable by **any** contributor. Output is serializable action metadata and script-module IDs only — JSON, no HTML, no entity data, no server-side sink — so this is a policy question, not a vuln. Core's own registrations use only the three handled kinds.

**If you raise it at all,** raise it as a docs/DX question ("should unknown kinds require an explicit capability?"), on Trac — never on HackerOne.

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

### 2.4 `FileInputUtil` / `File::fromLocalPath()` read arbitrary local files by design

`wp-includes/php-ai-client/src/Files/Util/FileInputUtil.php:34–58` and `Files/DTO/File.php:161–190` accept a local filesystem path, `is_file()` it, and `file_get_contents()` it. Stream wrappers are correctly rejected (`str_contains( $path, '://' )` before any FS access), and the docblock is explicit: *"Never pass untrusted input (user input, API response data)."*

This is reachable **only** from developer code that calls `PromptBuilder::withFile()`/`MessageBuilder::addFile()` with a string. No core REST route, ability, or admin action passes user input into it. `File::fromUrl()` does not fetch anything — the URL is handed to the provider. **Not a finding**; worth a unit test upstream if anything.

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

## 3.1) Second-pass security audit — 7.1.5 → 7.2 regressions

Method: full `diff -r` of 7.1.5 against 7.2 (57 903 lines of PHP diff), then **every removed line** matching `current_user_can|check_ajax_referer|check_admin_referer|wp_verify_nonce|wp_nonce_field|is_user_logged_in|esc_html|esc_attr|esc_url|sanitize_|wp_kses|absint|wp_unslash|validate_file|realpath` was printed with context and adjudicated one by one. Result: **zero live security checks lost.**

| Removed in 7.2 | Adjudication |
|---|---|
| `wp_ajax_wp_compression_test()` — `manage_options`, 2× `check_ajax_referer( 'update_can_compress_scripts' )`, `header()`, `echo` | **Handler deleted wholesale** together with its template nonce (`grep -rn update_can_compress_scripts wp-admin/` → 0 hits in 7.2) and its client caller. Nothing left to call. Clean. |
| `noop.php::get_file()` (`realpath()` + `@is_file()`) | Concatenation of admin scripts/styles removed in 7.2; the shim is now a deprecation stub. No remaining caller outside TinyMCE's own private copy. Clean. |
| `setup-config.php` two `file_exists()` guards on `wp-config.php` | **Refactored, not removed**: `:28–77` still detects root and parent installs, now `require_once`s `wp-load.php` for i18n and dies with HTTP **409**. Guard is stronger. Clean. |
| `class-wp-rest-attachments-controller.php::create_item_from_url()`'s `current_user_can( 'upload_files' )` | The whole method was replaced by `upload_from_url()`, which is called from `insert_attachment()`, which is only reachable through `create_item()` — gated by `create_item_permissions_check()`, which still carries `upload_files` at `:411` **and** `edit_post` for the parent at `:420`. Clean. |
| `class-wp-rest-attachments-controller.php::update_item()` `featured_media` block | Dead removal: `featured_media` is **not** in the attachment schema, and `update_item()` now delegates to `WP_REST_Posts_Controller::update_item()`, which handles it at `:1001–1003`. Clean. |
| `interactivity-api`: `data-wp-bind--on*` "skip if event handler" check inside the generic entry loop | Moved and **strengthened**: `data_wp_bind_processor()` `:1249–1266` now `remove_attribute()`s the whole binding before warning, and additionally rejects KSES-relevant `object` attributes. Not a loss. |
| `users-controller::check_reassign()` `false === $value` | Redundant: `empty( false )` is already true. Docblock/phpstan-only change. Clean. |

**New 7.2 attack surface — traced from input to sink:**

| Surface | Entry point | Gate verified | Sink |
|---|---|---|---|
| `wp/v2/entity-actions`, `wp/v2/entity-fields` | `GET` with `kind`,`name` | `get_items_permissions_check()` → per-kind cap (§1.3) | `rest_ensure_response()` of registry arrays — **JSON only**, no HTML, no SQL, no include |
| `data-wp-html` (new directive) | block markup / plugin state | `get_html()` accepts **only** a `WP_Interactivity_Dangerous_HTML` instance; strings are emptied + `_doing_it_wrong` | `skip_to_balanced_tag_closer()` writes the plugin-supplied string verbatim **by design**; token cannot be forged from JSON (`jsonSerialize()` emits `{"wpServerHtml":true}`, and the server **never** reads that marker back from input) |
| `WP_Interactivity_API::data_wp_text_processor()` | directive | — | `set_content_between_balanced_tags( esc_html( $result ) )` |
| `WP_Icons_Registry::get_content()` skip-sanitization path | `file_path` of a registered icon | `realpath()` **first**, then `str_starts_with( $real, realpath( WPINC . '/images/icon-library' ) . '/' )` — no `../` bypass | `file_get_contents()` of an `.svg` only; non-core paths still `wp_kses` through `sanitize_icon_content()` |
| Icons REST endpoints | `GET` | non-public collections → `rest_icon_not_found` (7.2 **tightened** this) | JSON |
| `wp_get_edit_root_attachment_id()` chain | attachment meta | `check_read_permission()`/`read_post` on every response row | ints |
| `_wp_add_entity_preload_paths()` | `$_GET['p']` | `sanitize_text_field( wp_unslash() )`, values narrowed through a fixed map, `post_type_exists()` re-check | `add_query_arg()` |
| `WP_Ability::check_permissions()` | any ability | `required_capabilities` loop **then** `permission_callback`; missing both → `ability_invalid_permission_callback`; missing cap → generic `ability_invalid_permissions` (no error leak) | — |
| `WP_AI_Client_Ability_Function_Resolver::execute_ability()` | model-supplied function call | allowlist (`ability_not_allowed`) **then** `$ability->execute()` → caps again | — |
| `class-wp-entity-fields-registry.php::register_collection()` | developer-supplied directory | `require $file` on a **developer** path only; no user input reaches it | by design |
| `download_url()` (sideload path) | `POST wp/v2/media` `url` param | `wp_safe_remote_get()` — private-range/loopback blocked by `WP_Http` | — |
| `WP_REST_Revision_Meta_Fields` | `GET …/revisions` | `edit_post` on parent; **narrowed** to revisioned keys only (7.2 fixes a pre-7.2 over-exposure) | — |
| `wp_prepare_json_value_for_client()` | ability output, view config | recursion is schema-bounded and the schema is **developer**-registered | — |

---

## 3.2) Abilities surface — runtime matrix (needs a stack; not executed here)

| # | Actor | Request | Expected |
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
| 11 | any logged-in | same run route with `POST` | 405 `rest_ability_invalid_method` |

Only a running stack turns this into evidence. The sanctioned environment:

```bash
git clone https://github.com/WordPress/wordpress-develop
cd wordpress-develop && docker-compose up -d      # http://localhost:8889, admin/password
```

---

## 4) Bug-report template (Trac)

Use this for **§1.1** (and, if you feel strongly, §1.2), one ticket each, with the repro block attached.

```
Component:      Media
Severity:       normal
Milestone:      7.2.x
Version:        7.2
```

**Title:** `wp_enqueue_media()` enqueues the `media-frame-upload` handle on the front end, where it is never registered

**Description:** `wp_enqueue_media()` (`wp-includes/media.php:4928`) runs on the front end — its own comment at `:6927` says so — and calls `wp_enqueue_media_frame_upload()` (`media.php:5306`), which enqueues `media-frame-upload`. That handle is registered only inside the `is_admin()` block of `wp_default_scripts()` (`wp-includes/script-loader.php:1404–1525`, registration at `:1502`). On the front end the enqueue therefore hits `WP_Dependencies::queued_before_register` and is silently dropped.

**Steps to reproduce:**
1. On a theme template, call `wp_enqueue_media()`.
2. Load that front-end page.
3. Observe there is no `media-frame-upload` `<script>` in the output, and no error.
4. `grep -rn "'media-frame-upload'" --include='*.php' wp-includes wp-admin` → 2 hits: the enqueue and the admin-only registration.

**Expected:** the handle is registered wherever `wp_enqueue_media()` can run, so the enqueue is meaningful.
**Actual:** registration is admin-only, so the front-end enqueue is dead.

**Proposed fix:** move the `media-frame-upload` (and its sibling pipeline handles, `:1499/1504`) registration out of the `is_admin()` block of `wp_default_scripts()`, leaving the admin-only pieces inside it.

---

## 5) Where to file what

| Item | Channel | Component | Milestone |
|---|---|---|---|
| §1.1 front-end dead enqueue | Trac | `Media` | `7.2.x` |
| §1.2 attachments dead `'publish'` branch | Trac (optional, likely `wontfix`) | `REST API` | `7.3` |
| §1.3 unknown-`kind` cap fallback | Trac discussion, docs/DX | `REST API` | — |
| §2.1–2.4 | nowhere (notes) | — | — |
| Anything with a PoC | HackerOne | — | — |

`WordPress/WordPress` has `has_issues=false`; GitHub issues are not a channel.

---

## 6) Retractions — seven claims I made and then disproved

Recording these because each one *looked* like a good bug and each one is false. Every retraction was verified against a primary source, not a secondary summary.

### 6.1 ~~`strtok()` is deprecated in PHP 8.4~~ — **false**
The PHP RFC "Deprecations for PHP 8.4" does contain a section *"Deprecate strtok() function"*. **The vote failed: 6 Yes, 27 No.** `ext/standard/string.c` on `PHP-8.4`, `PHP-8.5` and `master` emits no deprecation. Nothing to fix.

### 6.2 ~~`sync.js` in `$_old_files` is wrong~~ — **false**
I found `sync.js` absent from the 7.1–7.1.5 release trees and concluded the manifest entry was a mistake. Trac #65813 / changeset r63032 show the opposite: the file *was* shipped in 7.1, was deliberately restored, and the documented plan was to delete it again after Gutenberg PR #81683 was synced. 7.2 carrying the deletion is intentional cleanup.

### 6.3 ~~`package-lock.json` is new for bundled themes in 7.2~~ — **false**
`twentytwentyfive` has shipped `package.json` **and** `package-lock.json` since at least 7.0.9 (checked in the extracted tags). `ipsum` gaining both in 7.2 follows existing practice.

### 6.4 ~~`wp-includes/index.php` guard is a 7.2 regression~~ — **false**
Absent from every tag 6.5 → 7.2 (`gh api …/contents/wp-includes/index.php?ref=<tag>` → 404 each time). It was never shipped.

### 6.5 ~~`vips/worker.min.js` lacks a license sidecar~~ — **not a valid finding**
The `*.LICENSE.txt` convention I compared against is used **nowhere** in `wp-includes/js/dist` or `wp-admin/js` (0 files). Absence is consistent with every other bundle. The real question — LGPL obligations for bundled libvips WASM — is a Legal/packaging matter for the project, and I cannot inspect the WASM without executing it.

### 6.6 ~~`readme.html` MySQL recommendation change is a bug~~ — **not a bug**
7.1.5 recommended MySQL 8.0, 7.2 recommends 8.4, while `$required_mysql_version` remains `5.5.5`. Intended docs change.

### 6.7 ~~`wp_get_media_library_mode()` disagrees with `upload.php` for `'0'`~~ — **FALSE. This is my error, not WordPress's.**

Revision 2 of this document reported that a saved `media_library_mode` of `'0'` makes `upload.php` render list mode while `wp_get_media_library_mode()` returns `'grid'`. That is wrong, and the error is mine: I reasoned about `upload.php`'s ternary from a shell boolean test instead of reading the PHP expression correctly.

`upload.php:133–138` is:

```php
$mode = get_user_option( 'media_library_mode', get_current_user_id() ) ? get_user_option( 'media_library_mode', get_current_user_id() ) : 'grid';
if ( 'grid' === $mode ) { /* grid */ } else { /* list */ }
```

With `'0'`, the ternary's condition is falsy, so `$mode` becomes the literal `'grid'`. `'grid' === 'grid'` → **grid mode**. `wp_get_media_library_mode()` also returns `'grid'`. **The two agree for every input**, including `'0'`, `''`, `'foo'`, `'grid'` and `'list'`.

There is no mismatch, no invariant break, and nothing to file. The proposed "fix" in revision 2 (`return 'grid' === $mode ? 'grid' : 'list';`) would in fact have *introduced* the divergence it claimed to repair, because it does not reproduce `upload.php`'s truthiness default. I am glad it was never submitted.

The lesson recorded for the rest of this document: **for PHP semantics, read the PHP expression and evaluate it in PHP terms — do not simulate it with `test`/`[`/shell truthiness.**

---

## 7) Reproducibility appendix

```bash
# identity
cd /home/user/WordPress
git rev-parse HEAD    # working branch, tree byte-identical to upstream tag 7.2
gh api repos/WordPress/WordPress/git/ref/tags/7.2
# → sha 911ec97ba04253128a0d7c90a0dad65341a33ca4, 2026-12-08T15:24:08Z

# byte-identity (5 357 upstream files, 0 blob diffs)
git ls-tree -r 7.2 | ... join on blob hash with `git ls-tree -r HEAD`

# §1.1
sed -n '5306p;6927p;6958,6959p' wp-includes/media.php
sed -n '1404p;1499p;1502p;1504p;1525p' wp-includes/script-loader.php
grep -rn "'media-frame-upload'" --include='*.php' wp-includes wp-admin

# §1.2
sed -n '1701p' wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php
sed -n '4946,4947p' wp-includes/post.php
sed -n '2137,2138p;1536,1537p' wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php
sed -n '2284p' wp-includes/rest-api/endpoints/class-wp-rest-posts-controller.php

# §1.3
sed -n '123,150p' wp-includes/rest-api/endpoints/class-wp-rest-entity-actions-controller.php

# §3.1 regression sweep (rebuild the 7.1.5 tree first)
curl -sL https://codeload.github.com/WordPress/WordPress/tar.gz/refs/tags/7.1.5 | tar xz -C /tmp
diff -r /tmp/WordPress-7.1.5 wp-content wp-includes wp-admin > /tmp/all.diff
# then filter removed lines for cap/nonce/escape and adjudicate each

# §3.1 token cannot be forged from JSON
grep -rn "wpServerHtml" --include='*.php' wp-includes wp-admin   # only class-wp-interactivity-dangerous-html.php
grep -n "isServerHTMLRepresentation" wp-includes/js/dist/script-modules/interactivity/index.js
```
