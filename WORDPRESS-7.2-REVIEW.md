# WordPress 7.2 — Code Review & Vulnerability Report

**Reviewed artifact:** this repo @ `arena/dbdb190c-wordpress`
**Upstream identity:** `WordPress/WordPress` tag `7.2`, commit `911ec97ba04253128a0d7c90a0dad65341a33ca4`, 2026‑12‑08
**Baseline for regressions:** `7.1.5`
**Tooling actually available:** `bash`, `git`, `curl`, `gh`, `node`, `python3`. **No PHP binary, no MySQL, no browser.**
**Date:** 2026‑12‑08

---

## 0) Executive summary

1. **No exploitable security vulnerability was found.** This revision is the result of a second adversarial pass that existed only to disprove that statement. The method and the adjudication are in §3 — full `7.1.5 → 7.2` diff, **every** removed capability check, nonce, escape, or sanitizer printed with context and judged individually; and every new-in-7.2 attack surface traced from user input to sink.
2. **One defect is reportable: §1.** `wp_enqueue_media()` calls `wp_enqueue_media_frame_upload()` on the front end, but `media-frame-upload` is registered only inside the `is_admin()` block of `wp_default_scripts()`. The upload pipeline therefore never loads on any screen outside `wp-admin`, including the case core's own docblock tells developers to build.
3. **A second, trivial observation is in §2** for completeness. It has zero security impact and I recommend not filing it. I include it because you asked for every mistake — but the recommendation is explicit.
4. **Do not file anything on HackerOne from this document.** It has no runtime PoC (no PHP available here), and the program's stated policy is that *"Submitting an unverified report from an automated scan or AI agent is not acceptable… will be closed as spam."* §1 belongs on Trac.

---

## 1) Primary defect — the client-side upload pipeline never loads outside `wp-admin`

**Severity:** normal (broken feature in the 7.2 headline media pipeline)
**Trac component:** `Media` · **Milestone:** `7.2.x` · **Keywords:** `has-patch, needs-testing`
**Introduced:** 7.2 (`wp_admin/js/media-upload-pipeline.js` and both screen integrations are new)

### 1.1 What was built in 7.2

7.2 ships client-side media processing: the browser generates the image sub-sizes (wasm-vips) instead of the server. It needs three things, each added in this release:

| Piece | Where |
| --- | --- |
| `wp_send_document_isolation_policy_header()` — sends `Document-Isolation-Policy: isolate-and-credentialless` and sets `$_wp_cross_origin_isolated = true` | `wp-includes/media.php:6991` |
| `wp_is_cross_origin_isolated_request()` — the flag that decides whether the pipeline may load at all | `wp-includes/media.php:7024` |
| `_wp_enqueue_media_upload_pipeline_script()` — guard + enqueue + inline settings, used by both screen integrations | `wp-includes/media.php:6908` |

`_wp_enqueue_media_upload_pipeline_script()` is the *only* path that loads `media-upload-pipeline.js`. It is:

```php
function _wp_enqueue_media_upload_pipeline_script( string $handle ): void {
    if (
        ! wp_is_client_side_media_processing_enabled() ||
        ! wp_is_document_isolation_policy_supported() ||
        ! wp_is_cross_origin_isolated_request()      // ← true only after the header was sent
    ) {
        return;
    }

    wp_enqueue_script( $handle );                     // ← handle must be registered first
    ...
}
```

Two integrations call it:

- `wp_enqueue_media_frame_upload()` (`media.php:6958`) → enqueues `media-frame-upload`, called from `wp_enqueue_media()` at `media.php:5306`.
- `wp_enqueue_media_new_upload()` (`media.php:6968`) → enqueues `media-new-upload`, called from `wp-admin/media-new.php:20`.

### 1.2 The bug

All three handles the integrations enqueue are registered **inside** the `is_admin()` block of `wp_default_scripts()`:

```bash
$ awk 'NR>=1404 && NR<=1560 { d=gsub(/\{/,"{"); e=gsub(/\}/,"}"); depth+=d-e;
        if (NR==1404) print "1404 OPEN depth="depth;
        if (NR==1499||NR==1502||NR==1504) print NR": "$0" | depth="depth;
        if (depth==0 && NR>1404) { print NR" CLOSE"; exit } }' wp-includes/script-loader.php
1404 OPEN depth=1
1499 $scripts->add( 'media-upload-pipeline', ... ) | depth=1
1502 $scripts->add( 'media-frame-upload',  ... ) | depth=1
1504 $scripts->add( 'media-new-upload',    ... ) | depth=1
1525 CLOSE
```

Brace depth **1** on all three: they are unconditional children of `if ( is_admin() )`. Compare their siblings, which are registered *outside* the block — `media-views` at `:1394`, `media-editor` at `:1397`, `plupload`/`plupload-handlers` at `:1026`/`:1032`. So the new pipeline handles were put in the wrong scope while all their dependencies were correctly left outside it. That asymmetry is the bug: it is not a deliberate admin-only decision.

And `wp_enqueue_media()` runs on the front end. Core says so in three places:

```php
// media.php:6927 — inside _wp_enqueue_media_upload_pipeline_script() itself
// wp_enqueue_media() can run on the front end, where there is no screen.
$screen = function_exists( 'get_current_screen' ) ? get_current_screen() : null;
```

```php
// media.php:7013-7017 — wp_is_cross_origin_isolated_request() docblock
// To run the client-side pipeline on a screen core does not isolate, call
// wp_send_document_isolation_policy_header() before wp_enqueue_media().
```

That is the exact documented recipe that cannot work: on a front-end endpoint the developer calls `wp_send_document_isolation_policy_header()`, the guard at `media.php:6909-6915` passes, `wp_enqueue_media()` runs, `wp_enqueue_media_frame_upload()` runs — and `wp_enqueue_script( 'media-frame-upload' )` is a no-op because the handle was never registered outside `wp-admin`.

### 1.3 What the user sees

Nothing noisy. `WP_Dependencies::enqueue()` on an unregistered handle records it in `queued_before_register` and `do_item()` ignores it; `wp_add_inline_script()` is not reached because the function already returned at the enqueue. The two consequences are silent:

1. **`media-frame-upload.js` never loads.** Any media frame opened on that screen keeps the classic plupload path, so the client-side pipeline that the developer just enabled simply does not run. No error, no console warning.
2. **The pipeline settings never reach the page.** The inline
   `window._wpMediaUploadPipelineSettings = {...}` added at `media.php:6939` is attached to `media-upload-pipeline` — which is also unregistered on the front end — so `media-upload-pipeline.js` has no settings to `configure()` with either.

Note the ticket impact precisely: the guard at `:6909-6915` **includes** `wp_is_cross_origin_isolated_request()`, so the pipeline is only ever *attempted* when the page is genuinely cross-origin isolated. The bug is not "the pipeline runs unnecessarily"; it is "the pipeline cannot load on a front-end screen even when every precondition passes."

### 1.4 Core itself is not affected — which is why this shipped

`wp_set_up_cross_origin_isolation()` (the function that sends the header for core screens) is hooked only to admin screens:

```bash
$ grep -rn "wp_set_up_cross_origin_isolation" wp-includes/default-filters.php
716: add_action( 'load-post.php',        'wp_set_up_cross_origin_isolation' );
717: add_action( 'load-post-new.php',    'wp_set_up_cross_origin_isolation' );
718: add_action( 'load-site-editor.php', 'wp_set_up_cross_origin_isolation' );
719: add_action( 'load-widgets.php',     'wp_set_up_cross_origin_isolation' );
720: add_action( 'load-upload.php',      'wp_set_up_cross_origin_isolation' );
721: add_action( 'load-media-new.php',   'wp_set_up_cross_origin_isolation' );
```

Every one of those is `admin.php`-routed, so `is_admin()` is true and the handles *are* registered. Core's own screens work. The break is exactly on the front-end integration path that `media.php:7016` documents for third-party developers — which is why it has no core test coverage.

### 1.5 Additional defect in the same block — `media-new-upload` is enqueued sitewide

`wp-admin/media-new.php:20` calls `wp_enqueue_media_new_upload()`, and unlike the frame integration this one is **not** gated by `wp_enqueue_media()`:

```php
<?php
// wp-admin/media-new.php:20
wp_enqueue_media_new_upload();
```

`media-new.php` is the "Add New Media File" screen. The head of `media-new.php` is `require_once __DIR__ . '/admin.php';`, so `is_admin()` is true there and the handle *is* registered — **this caller is fine**. The consequence is only that `media_new_upload()` can be called from an arbitrary context with no guarantee, and it is not wrapped in the same `wp_enqueue_media()` umbrella. Worth a one-line comment in the patch, not a separate ticket.

### 1.6 Proposed patch

Move the three pipeline handle registrations out of the `is_admin()` block, next to the media handles they depend on (`media-views` at `:1394`, `plupload` at `:1026`). All their dependencies — `plupload`, `wp-upload-media`, `wp-media-utils`, `wp-api-fetch`, `wp-data`, `wp-element`, `wp-i18n`, `media-views`, `plupload-handlers`, `wp-a11y` — are **already** registered outside the `is_admin()` block, so nothing else has to move.

```diff
@@ wp-includes/script-loader.php
 	$scripts->add( 'media-editor', "/wp-includes/js/media-editor$suffix.js", array( 'shortcode', 'media-views' ), false, 1 );
 	$scripts->set_translations( 'media-editor' );
 	$scripts->add( 'media-audiovideo', "/wp-includes/js/media-audiovideo$suffix.js", array( 'media-editor' ), false, 1 );
 	$scripts->add( 'mce-view', "/wp-includes/js/mce-view$suffix.js", array( 'shortcode', 'jquery', 'media-views', 'media-audiovideo' ), false, 1 );
 
+	/*
+	 * The client-side upload pipeline can also run on the front end:
+	 * wp_enqueue_media() enqueues media-frame-upload there, and media.php
+	 * documents calling wp_send_document_isolation_policy_header() before it
+	 * on a screen core does not isolate. Register the handles where
+	 * wp_enqueue_media() can reach them, not in the is_admin() block below.
+	 */
+	$scripts->add( 'media-upload-pipeline', "/wp-admin/js/media-upload-pipeline$suffix.js", array( 'plupload', 'wp-upload-media', 'wp-media-utils', 'wp-api-fetch', 'wp-data', 'wp-element', 'wp-i18n' ), false, 1 );
+	$scripts->set_translations( 'media-upload-pipeline' );
+	$scripts->add( 'media-frame-upload', "/wp-admin/js/media-frame-upload$suffix.js", array( 'media-views', 'media-upload-pipeline' ), false, 1 );
+	$scripts->add( 'media-new-upload', "/wp-admin/js/media-new-upload$suffix.js", array( 'plupload-handlers', 'media-upload-pipeline', 'wp-a11y', 'wp-i18n' ), false, 1 );
+	$scripts->set_translations( 'media-new-upload' );
+
 	$scripts->add( 'wp-api', "/wp-includes/js/wp-api$suffix.js", array( 'jquery', 'backbone', 'underscore', 'wp-api-request' ), false, 1 );
 
 	if ( is_admin() ) {
@@ wp-includes/script-loader.php
-		$scripts->add( 'media-upload-pipeline', "/wp-admin/js/media-upload-pipeline$suffix.js", array( 'plupload', 'wp-upload-media', 'wp-media-utils', 'wp-api-fetch', 'wp-data', 'wp-element', 'wp-i18n' ), false, 1 );
-		$scripts->set_translations( 'media-upload-pipeline' );
-
-		$scripts->add( 'media-frame-upload', "/wp-admin/js/media-frame-upload$suffix.js", array( 'media-views', 'media-upload-pipeline' ), false, 1 );
-
-		$scripts->add( 'media-new-upload', "/wp-admin/js/media-new-upload$suffix.js", array( 'plupload-handlers', 'media-upload-pipeline', 'wp-a11y', 'wp-i18n' ), false, 1 );
-		$scripts->set_translations( 'media-new-upload' );
-
```

Filing the registration outside the block does not load anything extra on the front end by itself: registration is not enqueueing, and the only enqueue path is still guarded by `_wp_enqueue_media_upload_pipeline_script()`'s three-condition check. The bytes are only fetched when a page is genuinely isolated and `wp_enqueue_media()` actually ran.

### 1.7 Verification (no WordPress install required)

```bash
cd /path/to/wordpress-7.2

# a) the handles are registered only inside the is_admin() block
awk 'NR>=1404 && NR<=1560 { d=gsub(/\{/,"{"); e=gsub(/\}/,"}"); depth+=d-e;
      if (NR==1404) print "1404 OPEN depth="depth;
      if (NR==1499||NR==1502||NR==1504) print NR" depth="depth;
      if (depth==0 && NR>1404) { print NR" CLOSE"; exit } }' wp-includes/script-loader.php
# expect: depth=1 for all three

# b) nothing else registers them
grep -rn "'media-frame-upload'\|'media-upload-pipeline'\|'media-new-upload'" --include='*.php' wp-includes wp-admin
# expect: only the $scripts->add() lines inside the block + the enqueue calls in media.php

# c) the front-end path is documented, not accidental
sed -n '7013,7017p;6908,6915p' wp-includes/media.php
sed -n '6927p' wp-includes/media.php

# d) core's header sender is admin-only, which is why no core test caught it
grep -n "wp_set_up_cross_origin_isolation" wp-includes/default-filters.php

# e) unregistered enqueue is silent
grep -n "queued_before_register" wp-includes/class-wp-dependencies.php
```

**Runtime reproduction** (the one step this sandbox cannot run — it needs PHP):

1. A theme template: `wp_send_document_isolation_policy_header(); wp_enqueue_media();`
2. Load that front-end page in Chromium ≥ 137 (DIP support required).
3. Network tab: `media-upload-pipeline.js` **and** `media-frame-upload.js` are absent. `media-views.js` and `plupload` **are** present (they are registered outside the block) — that combination is the fingerprint.
4. Console: no error. `window._wpMediaUploadPipelineSettings` is `undefined`.
5. Move the three registrations outside the `is_admin()` block (patch §1.6). Reload: both files load and the settings global is populated.

---

## 2) Second observation — unreachable branch in the attachment `edit-root` link

**Severity:** trivial · **Security impact:** **none** · **My recommendation: do not file.**

`wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php:1701`:

```php
if (
    $edit_root_id &&
    ( 'publish' === get_post_status( $edit_root_id ) || current_user_can( 'read_post', $edit_root_id ) )
) {
```

`$edit_root_id` is always an attachment ID (`wp_insert_attachment()` writes `_wp_attachment_edit_root_id` at `:1376`). Attachments are forced to `inherit` by `wp_insert_post()` (`wp-includes/post.php:4946-4947`) and by this controller's own `status` argument (`:2137-2138`, `enum` = `inherit`, `private`, `trash`). `'publish'` is therefore unreachable and the condition collapses to `current_user_can( 'read_post', $edit_root_id )`.

It is a code smell copied from the `featured_media` link in the posts controller (`class-wp-rest-posts-controller.php:2284`), where the ID is also an attachment and the branch is equally dead.

**Why it is not reportable:** the `edit_root` *field* is returned unconditionally in `context=edit` (`:1536-1537`), and its docblock says so on purpose — *"although the `edit_root` field still reports the ID."* The link discloses nothing the field does not. There is no bypass, no leak, no user-visible misbehavior. Recommend `wontfix` if filed at all; it should never go to HackerOne.

---

## 3) Security sweep — `7.1.5 → 7.2`

Method: `diff -r` of the full extracted trees (57,903 lines of PHP diff), then **every** removed line matching `current_user_can|check_ajax_referer|check_admin_referer|wp_verify_nonce|wp_nonce_field|is_user_logged_in|esc_html|esc_attr|esc_url|sanitize_|wp_kses|absint|wp_unslash|validate_file|realpath` was printed with context and adjudicated one at a time. Result: **zero live security checks lost.**

| Removed in 7.2 | Adjudication |
| --- | --- |
| `wp_ajax_wp_compression_test()` — `manage_options`, 2× `check_ajax_referer( 'update_can_compress_scripts' )`, `header()`, `echo` | **Handler deleted wholesale** with its template nonce and its client caller. `grep -rn update_can_compress_scripts wp-admin/` → 0 hits in 7.2. Nothing left to call. |
| `noop.php::get_file()` (`realpath()` + `@is_file()`) | Admin script/style concatenation removed in 7.2; the file is now a `_deprecated_file()` stub. Only TinyMCE's own private copy remains. |
| `setup-config.php` two `file_exists()` guards on `wp-config.php` | **Refactored, not removed.** `:28-77` still detects root and parent installs, now `require_once`s `wp-load.php` for i18n and dies with HTTP **409**. Stronger than before. |
| `create_item_from_url()`'s `current_user_can( 'upload_files' )` | Method replaced by `upload_from_url()`, reachable only via `insert_attachment()` ← `create_item()` ← `create_item_permissions_check()`, which still checks `upload_files` (`:411`) **and** `edit_post` for the parent (`:420`). |
| `update_item()` `featured_media` block | Dead removal — `featured_media` is not in the attachment schema; `update_item()` now delegates to `WP_REST_Posts_Controller::update_item()`, which handles it at `:1001-1003`. |
| `data-wp-bind--on*` skip-check in the generic entry loop | Moved and **strengthened**: `data_wp_bind_processor()` `:1249-1266` now `remove_attribute()`s the binding outright and additionally rejects KSES-relevant `object` attributes. |
| `users-controller::check_reassign()` `false === $value` | Redundant — `empty( false )` is already true. Docblock/phpstan-only change. |

**Every new-in-7.2 attack surface, traced from input to sink:**

| Surface | Gate verified | Sink |
| --- | --- | --- |
| `wp/v2/entity-actions`, `wp/v2/entity-fields` | `get_items_permissions_check()` → per-kind capability (`postType` → `edit_posts` + `show_in_rest`; `taxonomy` → `manage_terms`; `root` → `manage_options`) | `rest_ensure_response()` of registry arrays — JSON only, no HTML, no SQL, no include |
| `data-wp-html` directive | `get_html()` accepts **only** a `WP_Interactivity_Dangerous_HTML` instance; strings are emptied and reported | plugin-supplied string written verbatim **by design**; token cannot be forged — `jsonSerialize()` emits `{"wpServerHtml":true}` and the server **never** reads that marker back from input |
| `WP_Interactivity_API::data_wp_text_processor()` | — | `set_content_between_balanced_tags( esc_html( $result ) )` |
| `WP_Icons_Registry::get_content()` skip-sanitization path | `realpath()` **first**, then `str_starts_with( $real, realpath( WPINC . '/images/icon-library' ) . '/' )` — no `../` bypass | `file_get_contents()` of an `.svg`; non-core paths still `wp_kses` through `sanitize_icon_content()` |
| Icons REST endpoints | non-public collections → `rest_icon_not_found` (7.2 tightened this) | JSON |
| `WP_REST_Revision_Meta_Fields` | `edit_post` on the parent; **narrowed** to revisioned keys only — this *fixes* a pre-7.2 over-exposure of parent meta on revisions | — |
| `WP_Ability::check_permissions()` | `required_capabilities` loop **then** `permission_callback`; missing both → `ability_invalid_permission_callback`; missing cap → generic error, no leak | — |
| `WP_AI_Client_Ability_Function_Resolver::execute_ability()` | allowlist (`ability_not_allowed`) **then** `$ability->execute()` → capabilities again | — |
| `FileInputUtil::fromString()` / `File::fromLocalPath()` | developer-only API; local path `is_file()` + `file_get_contents()`, stream wrappers rejected before FS access | no core REST route, ability, or admin action passes user input here; docblock forbids it explicitly |
| `class-wp-entity-fields-registry.php::register_collection()` | `require $file` on a **developer-supplied** directory only | by design |
| `download_url()` sideload path | `wp_safe_remote_get()` — private-range and loopback blocked by `WP_Http` | — |

**Non-security clean results:**

| Check | Result |
| --- | --- |
| Tree identity vs upstream `7.2` | 5,357 files, **0 differing blobs** (git blob-hash join) |
| PHP syntax, 2,072 `.php` files | 1 "error", a **false positive**: `wp-includes/php-compat/readonly.php` declares a function named `readonly`, legal only below PHP 8.1 — exactly when it loads |
| JSON validity, 207 `.json` files | 0 invalid |
| Literal `require`/`include` targets | 149/149 exist |
| `script-modules/registry.php` · `script-loader-packages.php` | 42/42 · 65/65 entries resolve |
| `.js` syntax | 283 classic + 39 ES modules via `node --check`, 0 failures |
| `$_old_files` direction | 1,016 entries, **0** still present in 7.2 |
| `eval` / `base64_decode` / `gzinflate` / `unserialize()` on request data | 0 in first-party code |
| `call_user_func*` on `$_GET`/`$_POST` · file writes driven by request | 0 · 0 |
| Anonymous `wp-abilities/v1/*/run` | `rest_authorization_required_code()` → 401 |

---

## 4) Report template for Trac

Paste this as the ticket body. Keep the code blocks; they are the evidence.

```
Title: wp_enqueue_media() enqueues media-frame-upload on the front end,
       where the handle is never registered

Component: Media
Version:   7.2
Severity:  normal
Milestone: 7.2.x
Keywords:  has-patch, needs-testing

Description
-----------
7.2 added the client-side upload pipeline. _wp_enqueue_media_upload_pipeline_script()
(wp-includes/media.php:6908) is the only path that loads it, and it is used by
wp_enqueue_media_frame_upload() (called from wp_enqueue_media() at media.php:5306).

The three handles it enqueues — media-upload-pipeline, media-frame-upload,
media-new-upload — are registered inside the is_admin() block of
wp_default_scripts() (wp-includes/script-loader.php:1404-1525, adds at
:1499/:1502/:1504). Every dependency those handles need (plupload,
media-views, wp-upload-media, wp-api-fetch, wp-data, wp-element, wp-i18n,
plupload-handlers, wp-a11y) is registered OUTSIDE that block, so the
pipeline handles are the only ones scoped to admin.

wp_enqueue_media() is documented and commented as running on the front end
(media.php:6927), and wp_is_cross_origin_isolated_request()'s docblock
(media.php:7013-7017) tells developers to call
wp_send_document_isolation_policy_header() before wp_enqueue_media() on a
screen core does not isolate. On any such front-end screen the guard in
_wp_enqueue_media_upload_pipeline_script() passes, wp_enqueue_script()
targets an unregistered handle, WP_Dependencies records it in
queued_before_register, and the pipeline silently never loads. The inline
window._wpMediaUploadPipelineSettings added at media.php:6939 is attached
to the same unregistered handle, so it never reaches the page either.

Core's own screens are unaffected because wp_set_up_cross_origin_isolation()
is hooked only to admin screens (default-filters.php:716-721), which is why
no core test catches this.

Steps to reproduce
------------------
1. In a theme template:
       wp_send_document_isolation_policy_header();
       wp_enqueue_media();
2. Load the page in Chromium 137+ (Document-Isolation-Policy support).
3. Network tab: media-upload-pipeline.js and media-frame-upload.js are
   absent, while media-views.js and plupload are present.
4. Console: window._wpMediaUploadPipelineSettings is undefined, no error.

Patch
-----
Move the three $scripts->add() calls out of the is_admin() block, next to
media-views/media-editor (script-loader.php:1394/1397). No dependency needs
to move: they are all already registered outside the block. Registration is
not enqueueing, and the single enqueue path stays guarded by
_wp_enqueue_media_upload_pipeline_script()'s three-condition check, so this
does not add bytes to non-isolated front-end pages.
```

---

## 5) Where to file what

| Item | Channel | Component | Milestone |
| --- | --- | --- | --- |
| §1 front-end dead enqueue | **Trac** | `Media` | `7.2.x` |
| §2 unreachable branch | Trac, optional — expect `wontfix` | `REST API` | `7.3` |
| Anything with a runtime PoC | HackerOne | — | — |

`WordPress/WordPress` has `has_issues=false`; GitHub issues are not a channel.

---

## 6) Retractions — claims I made and then disproved

Kept because each one looked like a good bug and each one is false.

### 6.1 `strtok()` is *not* deprecated in PHP 8.4 — **false**
The "Deprecations for PHP 8.4" RFC contains the section, but **the vote failed: 6 Yes, 27 No**. `ext/standard/string.c` on `PHP-8.4`, `PHP-8.5` and `master` emits no deprecation.

### 6.2 `sync.js` in `$_old_files` is not wrong — **false**
Trac #65813 / r63032: the file *was* shipped in 7.1, was deliberately restored, and the documented plan was to delete it again after Gutenberg PR #81683 synced. 7.2 carrying the deletion is intended cleanup.

### 6.3 `package-lock.json` is not new for bundled themes — **false**
`twentytwentyfive` has shipped `package.json` **and** `package-lock.json` since at least 7.0.9.

### 6.4 `wp-includes/index.php` is not a 7.2 regression — **false**
Absent from every tag 6.5 → 7.2. It was never shipped.

### 6.5 `vips/worker.min.js` license sidecar — **not a valid finding**
The `*.LICENSE.txt` convention is used **nowhere** in `wp-includes/js/dist` or `wp-admin/js`. Absence is consistent with every other bundle.

### 6.6 `readme.html` MySQL recommendation — **not a bug**
Intentional docs change (8.0 → 8.4) while `$required_mysql_version` stays `5.5.5`.

### 6.7 `wp_get_media_library_mode()` disagrees with `upload.php` for `'0'` — **FALSE. My error, not WordPress's.**
An earlier revision of this report claimed a saved `media_library_mode` of `'0'` makes `upload.php` render list while `wp_get_media_library_mode()` returns `'grid'`. Wrong. I reasoned about `upload.php`'s ternary from shell boolean semantics instead of reading the PHP.

`upload.php:133-138`:

```php
$mode = get_user_option( 'media_library_mode', get_current_user_id() ) ? get_user_option( 'media_library_mode', get_current_user_id() ) : 'grid';
if ( 'grid' === $mode ) { /* grid */ } else { /* list */ }
```

With `'0'` the ternary condition is falsy, so `$mode` becomes the literal `'grid'` and the screen renders **grid**. `wp_get_media_library_mode()` also returns `'grid'`. **The two agree for every input** — `'0'`, `''`, `'foo'`, `'grid'`, `'list'`. Nothing to file. The "fix" I proposed in that revision would have *introduced* a divergence, because it did not reproduce `upload.php`'s truthiness default.

Recorded rule: for PHP semantics, read the PHP expression — never simulate it with `test`/`[`/shell truthiness.

---

## 7) Reproducibility appendix

```bash
# identity
gh api repos/WordPress/WordPress/git/ref/tags/7.2
# → 911ec97ba04253128a0d7c90a0dad65341a33ca4, 2026-12-08T15:24:08Z

# byte-identity: 5,357 upstream files, 0 blob diffs
git ls-tree -r 7.2 | ...   # join on blob hash against HEAD

# §1 — the whole finding is reproducible from these six commands
awk 'NR>=1404 && NR<=1560 { d=gsub(/\{/,"{"); e=gsub(/\}/,"}"); depth+=d-e;
      if (NR==1404) print "1404 OPEN depth="depth;
      if (NR==1499||NR==1502||NR==1504) print NR" depth="depth;
      if (depth==0 && NR>1404) { print NR" CLOSE"; exit } }' wp-includes/script-loader.php
sed -n '1394p;1397p;1404p;1499p;1502p;1504p;1525p' wp-includes/script-loader.php
sed -n '5306p;6908,6915p;6927p;6939p;6958p;6968p;7013,7017p' wp-includes/media.php
grep -n "wp_set_up_cross_origin_isolation" wp-includes/default-filters.php
grep -rn "'media-frame-upload'" --include='*.php' wp-includes wp-admin
grep -n "queued_before_register" wp-includes/class-wp-dependencies.php

# §2
sed -n '1701p' wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php
sed -n '4946,4947p' wp-includes/post.php
sed -n '2137,2138p;1536,1537p' wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php

# §3 regression sweep (rebuild the 7.1.5 tree first)
curl -sL https://codeload.github.com/WordPress/WordPress/tar.gz/refs/tags/7.1.5 | tar xz -C /tmp
diff -r /tmp/WordPress-7.1.5 wp-content wp-includes wp-admin > /tmp/all.diff
```
