# WordPress 7.2 — Code Review & Bug Report

**Reviewed artifact:** this repo @ `arena/dbdb190c-wordpress`
**Upstream identity:** `WordPress/WordPress` tag `7.2`, commit `911ec97ba04253128a0d7c90a0dad65341a33ca4`, 2026‑12‑08
**Baseline for regressions:** `7.1.5`
**Tooling available:** `bash`, `git`, `curl`, `gh`, `node`, `python3`. **No PHP binary, no MySQL, no browser.**
**Date:** 2026‑12‑08 · revision 5

---

## 0) Executive summary

Three defects are reportable to Trac. All three are verified against the tree with exact line numbers; none needs a running WordPress.

| # | Defect | Type | Trac component |
|---|---|---|---|
| 1 | `wp_enqueue_media()` enqueues `media-frame-upload` on the front end, where the handle is never registered | functional (dead code path, broken feature) | `Media` |
| 2 | `sanitize_option()` strips `http://` but not `https://` from `wp_random_base` (new in 7.2) | input validation | `Permalinks` |
| 3 | Attachment `edit-root` link is gated on a condition that can never be true | dead code | `REST API` |

**No exploitable security vulnerability was found.** §4 is the adversarial sweep that tried to disprove that, including the five false premises I raised and killed while writing this revision (§5).

**Do not file anything on HackerOne from this document.** No runtime PoC exists here, and the program states that unverified AI/automated reports are closed as spam.

---

## 1) `wp_enqueue_media()` enqueues `media-frame-upload` on the front end, where the handle is never registered

**Severity:** normal · **Milestone:** `7.2.x` · **Keywords:** `has-patch, needs-testing` · **Introduced:** 7.2

### 1.1 Background

7.2 ships client-side media processing. The loader is `_wp_enqueue_media_upload_pipeline_script()` (`wp-includes/media.php:6908`), and it is guarded:

```php
function _wp_enqueue_media_upload_pipeline_script( string $handle ): void {
    if (
        ! wp_is_client_side_media_processing_enabled() ||
        ! wp_is_document_isolation_policy_supported() ||
        ! wp_is_cross_origin_isolated_request()
    ) {
        return;
    }

    wp_enqueue_script( $handle );
    ...
```

Two integrations call it:

- `wp_enqueue_media_frame_upload()` (`media.php:6958`) → enqueues `media-frame-upload`, called from `wp_enqueue_media()` at `media.php:5306`.
- `wp_enqueue_media_new_upload()` (`media.php:6968`) → enqueues `media-new-upload`, called from `wp-admin/media-new.php:20`.

### 1.2 The defect

All three pipeline handles are registered **inside** the `is_admin()` block of `wp_default_scripts()`:

```bash
$ awk 'NR>=1404 && NR<=1560 { d=gsub(/\{/,"{"); e=gsub(/\}/,"}"); depth+=d-e;
        if (NR==1404) print "1404 OPEN depth="depth;
        if (NR==1499||NR==1502||NR==1504) print NR": depth="depth;
        if (depth==0 && NR>1404) { print NR" CLOSE"; exit } }' wp-includes/script-loader.php
1404 OPEN depth=1
1499 depth=1     # media-upload-pipeline
1502 depth=1     # media-frame-upload
1504 depth=1     # media-new-upload
1525 CLOSE
```

Brace depth **1** on all three: they are unconditional children of `if ( is_admin() )`. Their dependencies are **not**:

| Handle | Registered at | Scope |
|---|---|---|
| `plupload` | `:1026` | outside |
| `plupload-handlers` | `:1032` | outside |
| `media-views` | `:1394` | outside |
| `media-editor` | `:1397` | outside |
| `media-upload-pipeline` | `:1499` | **inside** |
| `media-frame-upload` | `:1502` | **inside** |
| `media-new-upload` | `:1504` | **inside** |

That asymmetry is the bug. It is not a deliberate admin-only decision — every dependency the new handles need is registered outside the block, and `wp_enqueue_media()` is documented as running on the front end:

```php
// wp-includes/media.php:6927
// wp_enqueue_media() can run on the front end, where there is no screen.
```

and `wp_is_cross_origin_isolated_request()`'s docblock (`media.php:7013-7017`) tells developers exactly how to reach this path:

> *"To run the client-side pipeline on a screen core does not isolate, call `wp_send_document_isolation_policy_header()` before `wp_enqueue_media()`."*

That documented recipe cannot work. On a front-end endpoint the developer calls the header function, `$_wp_cross_origin_isolated` becomes `true`, the guard at `media.php:6909-6915` passes, `wp_enqueue_media()` runs, `wp_enqueue_media_frame_upload()` runs — and `wp_enqueue_script( 'media-frame-upload' )` hits an unregistered handle.

### 1.3 Observable effect

Silent. `WP_Dependencies::enqueue()` records the handle in `queued_before_register` and `do_item()` ignores it. Two consequences:

1. **`media-frame-upload.js` never loads.** Media frames on that screen keep the classic plupload path, so client-side processing does not run.
2. **Pipeline settings never reach the page.** The inline `window._wpMediaUploadPipelineSettings = {...}` added at `media.php:6939` is attached to `media-upload-pipeline`, which is equally unregistered on the front end.

No error, no console warning.

### 1.4 Why core's own screens are unaffected

`wp_set_up_cross_origin_isolation()` — the function that sends the header for core screens — is hooked only to admin screens:

```bash
$ grep -n "wp_set_up_cross_origin_isolation" wp-includes/default-filters.php
716: add_action( 'load-post.php',        'wp_set_up_cross_origin_isolation' );
717: add_action( 'load-post-new.php',    'wp_set_up_cross_origin_isolation' );
718: add_action( 'load-site-editor.php', 'wp_set_up_cross_origin_isolation' );
719: add_action( 'load-widgets.php',     'wp_set_up_cross_origin_isolation' );
720: add_action( 'load-upload.php',      'wp_set_up_cross_origin_isolation' );
721: add_action( 'load-media-new.php',   'wp_set_up_cross_origin_isolation' );
```

Every one is `admin.php`-routed, so `is_admin()` is true and the handles are registered. The break is exactly on the third-party front-end path `media.php:7016` documents — which is why no core test catches it.

### 1.5 Patch

Move the three registrations out of the `is_admin()` block, next to the media handles they depend on. No dependency has to move.

```diff
@@ wp-includes/script-loader.php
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

Registration is not enqueueing, and the only enqueue path stays guarded by the three-condition check, so this adds no bytes to non-isolated front-end pages.

### 1.6 Reproduce

```bash
awk 'NR>=1404 && NR<=1560 { d=gsub(/\{/,"{"); e=gsub(/\}/,"}"); depth+=d-e;
      if (NR==1404) print "1404 OPEN depth="depth;
      if (NR==1499||NR==1502||NR==1504) print NR": depth="depth;
      if (depth==0 && NR>1404) { print NR" CLOSE"; exit } }' wp-includes/script-loader.php
sed -n '1394p;1397p;1026p;1032p;1499p;1502p;1504p' wp-includes/script-loader.php
sed -n '5306p;6927p;6939p;7013,7017p' wp-includes/media.php
grep -n "wp_set_up_cross_origin_isolation" wp-includes/default-filters.php
```

Runtime (needs PHP): theme template `wp_send_document_isolation_policy_header(); wp_enqueue_media();`, load in Chromium ≥ 137 → `media-upload-pipeline.js` and `media-frame-upload.js` absent while `media-views.js` and `plupload` present; `window._wpMediaUploadPipelineSettings` undefined.

---

## 2) `sanitize_option()` strips `http://` but not `https://` from `wp_random_base`

**Severity:** minor · **Milestone:** `7.2.x` · **Keywords:** `needs-patch` · **Introduced:** 7.2 (the option is new)

### 2.1 The defect

`wp-includes/formatting.php:5186-5196`:

```php
case 'permalink_structure':
case 'category_base':
case 'tag_base':
case 'wp_random_base':
    $value = $wpdb->strip_invalid_text_for_column( $wpdb->options, 'option_value', $value );
    if ( is_wp_error( $value ) ) {
        $error = $value->get_error_message();
    } else {
        $value = sanitize_url( $value );
        $value = str_replace( 'http://', '', $value );   // ← https:// is not stripped
    }
```

`sanitize_url()` is `esc_url( $url, $protocols, 'db' )` (`formatting.php:4735`). The `'db'` context preserves the scheme. So:

| input | after `sanitize_url()` | after `str_replace( 'http://', '', … )` | stored |
|---|---|---|---|
| `https://example.com` | `https://example.com` | `https://example.com` | **`https://example.com`** |
| `http://example.com` | `http://example.com` | `example.com` | `example.com` |

The `http://` branch works; the `https://` branch leaks the scheme into an option that is concatenated directly into rewrite rule regexes.

### 2.2 Confirmed writer

`wp_random_base` is written by `WP_Rewrite::set_random_base()` (`class-wp-rewrite.php:2203`), which calls `update_option()`. `update_option()` runs `sanitize_option()` at `wp-includes/option.php:886`, so the block above governs the stored value. There is no other sanitizer for this option:

```bash
$ grep -c "https://', '', \$value" wp-includes/formatting.php
0
```

### 2.3 Observable effect

`WP_Rewrite::get_random_base()` (`class-wp-rewrite.php:2225`) returns the raw option, and `random_rewrite_rules()` (`:1577`) builds:

```php
$random_slug = $this->get_random_base();          // "https://example.com"
$random_base = $this->root . $random_slug;        // "https://example.com"
$rules[ $random_base . '/?$' ] = $this->index . '?random=1';
// → 'https://example.com/?$' => 'index.php?random=1'
```

The rule never matches a real request path, and `/https://example.com/` becomes the only URL that fires it. `get_page_by_path( 'https://example.com' )` is also called at `:1588` against a value that can never be a post path. The site's random-content feature silently stops working for that install until the option is corrected by hand.

### 2.4 Note on scope

This is a **new occurrence of a pre-existing pattern**: 7.1.5 has the same `str_replace( 'http://', … )` at its `formatting.php:5142` for `permalink_structure`, `category_base` and `tag_base`. 7.2 adds `wp_random_base` to that same `case` list (7.2's `:5189`), carrying the defect into the new option. A reviewer may reasonably prefer to fix the block once for all four options.

### 2.5 Patch

```diff
@@ wp-includes/formatting.php
-				$value = sanitize_url( $value );
-				$value = str_replace( 'http://', '', $value );
+				$value = sanitize_url( $value );
+				$value = str_replace( array( 'https://', 'http://' ), '', $value );
```

Or, avoiding substring damage (the current code turns a legitimate base like `myhttp://x` into `myx`):

```diff
-				$value = str_replace( 'http://', '', $value );
+				$value = preg_replace( '#^https?://#i', '', $value );
```

### 2.6 Reproduce

```bash
sed -n '5186,5196p' wp-includes/formatting.php
sed -n '4735,4737p' wp-includes/formatting.php     # sanitize_url = esc_url(..., 'db')
sed -n '886p' wp-includes/option.php               # update_option → sanitize_option
sed -n '1582,1583p;1647p' wp-includes/class-wp-rewrite.php
grep -c "https://', '', \$value" wp-includes/formatting.php
```

Runtime: Settings → Permalinks → Random base = `https://example.com`, save, then inspect `wp_options` for `wp_random_base` — it stores the scheme. Flush rules; the `random` URL 404s.

---

## 3) Attachment `edit-root` link is gated on a condition that can never be true

**Severity:** trivial · **Milestone:** `7.3` · **Keywords:** `good-first-bug` · **Introduced:** 7.2

`wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php:1701`:

```php
if (
    $edit_root_id &&
    ( 'publish' === get_post_status( $edit_root_id ) || current_user_can( 'read_post', $edit_root_id ) )
) {
```

`$edit_root_id` is always an attachment ID (`wp_insert_attachment()` writes `_wp_attachment_edit_root_id` at `:1376`). Attachments are forced to `inherit`:

- `wp_insert_post()` — `wp-includes/post.php:4946-4947`
- this controller's own `status` argument — `:2137-2138` (`enum` = `inherit`, `private`, `trash`)

`'publish'` is unreachable, so the condition collapses to `current_user_can( 'read_post', $edit_root_id )`. It mirrors the `featured_media` link in `class-wp-rest-posts-controller.php:2284`, where the ID is also an attachment and the branch is equally dead.

**No security impact.** The `edit_root` field is returned unconditionally in `context=edit` (`:1536-1537`) and its docblock says so on purpose — *"although the `edit_root` field still reports the ID."* The link discloses nothing new.

**Patch:** drop the unreachable branch so the code states its own policy.

```diff
-		if (
-			$edit_root_id &&
-			( 'publish' === get_post_status( $edit_root_id ) || current_user_can( 'read_post', $edit_root_id ) )
-		) {
+		if ( $edit_root_id && current_user_can( 'read_post', $edit_root_id ) ) {
```

**Reproduce:**

```bash
sed -n '1701p' wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php
sed -n '4946,4947p' wp-includes/post.php
sed -n '2137,2138p;1536,1537p' wp-includes/rest-api/endpoints/class-wp-rest-attachments-controller.php
```

---

## 4) Adversarial sweep — why there is no security finding

Method: `diff -r` of the extracted 7.1.5 and 7.2 trees (57,903 lines of PHP diff). Every removed line matching `current_user_can|check_ajax_referer|check_admin_referer|wp_verify_nonce|wp_nonce_field|is_user_logged_in|esc_html|esc_attr|esc_url|sanitize_|wp_kses|absint|wp_unslash|validate_file|realpath` was printed with context and judged individually. Then every new-in-7.2 surface was traced from input to sink.

**Removed checks — none is a live check loss:**

| Removed in 7.2 | Adjudication |
|---|---|
| `wp_ajax_wp_compression_test()` (`manage_options`, 2 nonces, `header()`, `echo`) | Handler deleted wholesale with its template nonce and client caller. `grep -rn update_can_compress_scripts wp-admin/` → 0 hits. |
| `noop.php::get_file()` | Script/style concatenation removed; file is now a `_deprecated_file()` stub. |
| `setup-config.php` `wp-config.php` guards | **Refactored, not removed** — `:28-77` still detects root/parent installs, now dies with HTTP 409. |
| `create_item_from_url()`'s `upload_files` check | Method replaced; the capability check moved to `create_item_permissions_check()` `:411` plus `edit_post` at `:420`. |
| `update_item()` `featured_media` block | Dead removal — not in the attachment schema; the parent controller handles it at `:1001-1003`. |
| `data-wp-bind--on*` skip-check | **Strengthened** — `data_wp_bind_processor()` `:1249-1266` now removes the binding outright and rejects KSES-relevant `object` attributes. |
| `check_reassign()` `false === $value` | Redundant with `empty()`. |

**New attack surface — traced to sink:**

| Surface | Gate | Sink |
|---|---|---|
| `wp/v2/entity-actions`, `wp/v2/entity-fields` | per-kind capability; `show_in_rest` required for post types/taxonomies | JSON only — no HTML, SQL, or include |
| `data-wp-html` | `get_html()` accepts only a `WP_Interactivity_Dangerous_HTML` instance | plugin-supplied HTML by design; token cannot be forged — server never reads `{"wpServerHtml":true}` back from input |
| `data-wp-text` | — | `set_content_between_balanced_tags( esc_html( … ) )` |
| `WP_Icons_Registry::get_content()` skip-sanitize path | `realpath()` first, then prefix check against `realpath( WPINC . '/images/icon-library' )` | no `../` bypass; non-core paths still `wp_kses` |
| `WP_REST_Revision_Meta_Fields` | `edit_post` on parent; narrowed to revisioned keys | fixes a pre-7.2 over-exposure |
| `WP_Ability::check_permissions()` | `required_capabilities` then `permission_callback`; missing both is an error; generic message on failure | — |
| `WP_AI_Client_Ability_Function_Resolver` | allowlist, then `$ability->execute()` (capabilities again) | — |
| `FileInputUtil::fromString()` / `File::fromLocalPath()` | developer-only; stream wrappers rejected before FS access | no core route passes user input |
| `download_url()` sideload | `wp_safe_remote_get()` | private-range/loopback blocked |
| random-content feature (699 new lines) | GET/HEAD only, main query only, `randomable` types only, published + no password | traced: `handle_random()`, `wp_get_random_content_sample_ids()`, `_wp_random_content_sample_clause()` (`intval`-mapped), `wp_random_content_posts_pre_query()` |

**Non-security clean results:** 5,357 files byte-identical to upstream `7.2` (0 blob diffs) · 2,072 PHP files parse (sole "error" is the by-design `php-compat/readonly.php`) · 207 JSON valid · 149/149 include targets exist · 42/42 script-module and 65/65 package registry entries resolve · 283 classic + 39 module JS pass `node --check` · 1,016 `$_old_files` entries, 0 still present · 0 `eval`/`unserialize`/dynamic-call sinks on request data.

---

## 5) False premises I raised and disproved while writing this revision

Recorded because each looked like a real bug for a few minutes. None is reportable.

| Premise | Why it is false |
|---|---|
| `human_time_diff( $next_update_time )` in `wp_get_auto_update_message()` produces an inverted duration | `human_time_diff()` computes `abs( $to - $from )` (`formatting.php`), so direction is irrelevant. |
| `options-permalink.php` has a CSRF hole on `wp_random_base` | The `wp_random_base` block is **inside** the `check_admin_referer( 'update-permalink' )` block (`:107` … `:162`). A `wp_random_base`-only POST skips the whole block, including the writer. |
| `wp_get_random_content_sample_ids()` loops forever when `$max_id` is small | `if ( $max_id <= 50 ) return range( … )` returns before the loop. |
| `sanitize_option()` for `wp_random_base` is never reached | `update_option()` calls `sanitize_option()` at `option.php:886`. It is reached — which is what makes §2 real. |
| `wp_get_media_library_mode()` disagrees with `upload.php` for a saved `'0'` | `upload.php:136`'s ternary yields the literal `'grid'` for any falsy value; both sides return `grid`. Verified for `'0'`, `''`, `'foo'`, `'grid'`, `'list'`. |

Earlier revisions of this document also retracted: `strtok()` deprecation (RFC failed 6/27), `sync.js` in `$_old_files` (Trac #65813), `package-lock.json` in bundled themes, `wp-includes/index.php` (never shipped), `vips` license sidecars, `readme.html` MySQL recommendation.

---

## 6) Where to file

| Item | Channel | Component | Milestone |
|---|---|---|---|
| §1 front-end dead enqueue | Trac | `Media` | `7.2.x` |
| §2 `https://` not stripped | Trac | `Permalinks` | `7.2.x` |
| §3 unreachable branch | Trac (optional) | `REST API` | `7.3` |
| Anything with a runtime PoC | HackerOne | — | — |

`WordPress/WordPress` has `has_issues=false`; GitHub issues are not a channel.
