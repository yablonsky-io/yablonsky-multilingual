# Yablonsky.io — WordPress.org pre-publication guidance

**Version:** 1.7.0 · **Date:** 2026-12-31 · **Scope:** Yablonsky.io WordPress plugin repositories

> **Advisory engineering reference, not an instruction to refactor a product.** This file documents the common concerns seen in the YSEO WordPress.org review on 2026-11-08 and in official WordPress Plugin Directory guidance. Read it while building a feature, at the start of a publication-preparation task, and before a release candidate. Do **not** interpret reading the guidance as authorization to change functional code.

## 1. How to use this guide

1. **During ordinary feature development:** consult the relevant topic before introducing new admin actions, REST/AJAX endpoints, translations, remote API calls, storage keys, or WordPress.org-facing metadata. Follow applicable WordPress requirements as you write new code; do not revisit unrelated existing features.
2. **When a product is feature-accepted:** treat behavior, contracts, compatibility, existing data, and UX as the accepted baseline. WordPress.org preparation is a *narrow compliance review* of that baseline, not a new architecture, security-hardening, optimization, or localization project.
3. **During pre-publication review:** record a finding only with a file/line or reproducible case, the actual WordPress rule or reviewer feedback, its impact, and the minimum remedy. Classify it as `REQUIRED_FOR_PUBLICATION`, `NEEDS_CONFIRMATION`, or `FUTURE_IMPROVEMENT`.
4. **Only implement authorized changes.** Correct isolated, documented publication defects with the smallest possible edit and relevant regression test. If a proposed fix changes runtime behavior, storage, APIs, routing, caching, translations, migration, payment, or integration semantics, **stop and ask for explicit product approval** rather than silently incorporating it into compliance work.
5. **Don't confuse evidence:** Plugin Check, WPCS, PHP syntax, and a manual review each assess different things. Never describe a release as approved solely because one checker is green. Avoid claiming a review finding applies to another plugin without verifying it.
6. This guide is **not** a CI rule, release block, bulk-edit script, migration plan, or a blanket prohibition on normal approved development.

## 2. First-hand lessons from the YSEO WordPress.org review

Source: the WordPress.org Plugins Team's **“Review in Progress: Yablonsky SEO — GEO & AEO”**, received **2026-11-08**. That email was a review of `yablonsky-seo-5.86.1.zip`. The review warns that examples are samples, not necessarily the complete occurrence list, and that parts of the feedback can be automated/AI-assisted. **Check the actual context; do not indiscriminately replace every matching call.**

- **Nonce + capability:** For privileged actions, check request authenticity and user permissions before processing. Check `admin_post_*`, `wp_ajax_*`, REST permissions, data mutations, file operations, and sensitive reads. A nonce is not an authorization check; use an appropriate `current_user_can()` capability and object-level permission where relevant.
- **Input sanitation / escaping:** Review `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`, `$_SERVER`, including nested arrays. Unslash and sanitize to the expected type, validate ranges/allowlists/ownership, use `$wpdb->prepare()` when needed, and escape output according to HTML/attribute/URL/JS context. The YSEO review identified repeated uses of `filter_input(..., FILTER_UNSAFE_RAW)`; **raw collection is not sanitization**. Preserve intentional structured content using fit-for-purpose validation, not destructive blanket text sanitization.
- **Prefix collision prevention:** Use distinctive product-prefixed functions, globals, constants, hooks, option/transient/meta keys, shortcodes, handles and other registrations; properly namespaced classes alone do not solve all registration/storage collisions. The reviewer advised prefixes of at least four characters.
- **Public links and admin notices:** No unsolicited public-site credit/backlinks; require an explicit opt-in for public-facing attribution. Keep admin notices relevant, scoped, and dismissible as required. Review the real UI behavior before changing it.
- **Review scope and evidence:** Apply the pattern to analogous call sites, not merely the sample lines. Identify false positives and ask the reviewer when an interpretation remains unclear, instead of inventing broad functionality changes.

## 3. Practical WordPress.org topics worth checking early

### A. Plugin identity and packaging
- Choose a distinct, stable plugin name and directory slug. Check brand/trademark and naming restrictions **before submission**. Keep the main PHP header, `readme.txt`, text domain, package folder and release coordinates consistent.
- Use the product's canonical `MAJOR.MINOR.PATCH` scheme, with **MINOR 0–99**. Normalize rollover before external handoff. Keep `YABLONSKY_PRODUCT_VERSIONING_CANON_v1.0.0_2026-09-21.md` in or referenced by release handoffs. This does not imply changes to API contract versions.
- Verify GPL compatibility of code and bundled assets, identify third-party licensing, and include appropriate license text/metadata. Verify that referenced assets actually exist in the shipped package; check filename case and generated versioned filenames.
- The **WordPress.org submission FAQ currently calls for a production-ready plugin ZIP under 10 MB**. Remove *unnecessary* development files from the distribution artifact without deleting working product dependencies. If the genuine release is over the submission limit, investigate packaging and contact the reviewer; never strip runtime assets blindly.
- WordPress.org SVN is a **release distribution channel**, not an active development branch. Keep the GitHub development workflow separate from a deliberate SVN publication.
- `readme.txt` should be human-readable, not keyword stuffed, use at most five meaningful tags, and describe only delivered functionality. A claimed “Tested up to” version should correspond to actual testing, not an aspirational future version.

### B. Auth, inputs, output and data safety
- For admin operations, verify a suitable nonce **and** capability. For REST routes, define and verify a meaningful `permission_callback` appropriate to the endpoint; public routes can be intentionally public but must be designed as such.
- Check permissions on the **specific object** being edited or read, not only general administrator access. Watch for IDOR, CSRF, untrusted nested inputs and exposure of user profile data.
- Sanitize based on semantic type and validate before storage or execution; escape as late as possible when rendering HTML, attributes, JavaScript and URLs. Validate shortcode, dynamic block and REST outputs as appropriate.
- Use WordPress APIs (including Filesystem API where applicable), nonces and capabilities without replacing accepted business logic. An automated scan may flag intentional APIs; confirm the actual risk before adjusting them.

### C. External services, privacy and assets
- Document each external provider that the plugin actually calls: **operator, purpose, conditions/trigger, relevant data transmitted, terms and privacy links**. Identify whether an action is opt-in/user-triggered, and describe that accurately.
- In particular, review external market data, translation/model APIs, currency APIs, Cloudflare, telemetry and auxiliary lookup endpoints. The cross-product review of YMulti identified a **Frankfurter ECB exchange-rate API disclosure gap** as an example; this is a documentation prompt, *not* a request to rewrite the API client.
- Respect consent/authorization requirements for external communication. Don't secretly track users, load unapproved executable code, or bundle remote non-service scripts as an unintended dependency.
- Audit bundled library licenses and WordPress core-provided library duplication before publication. Avoid unnecessary remote fonts/assets.

### D. Compatibility and user experience
- Verify intended PHP and WordPress versions in a representative installation, activation, upgrade, deactivation and uninstall flow; ensure no unexpected output or fatal errors.
- Check existing WooCommerce/multilingual/multisite/RTL paths **only where applicable** and according to the product's already accepted regression matrix.
- Check that administrator locale switching works with shipped PO/MO catalogs, but do not silently retranslate or revise accepted catalogs as part of a WordPress.org-only task.
- Preserve existing feature behavior; compliance work should not mutate production settings, execute migrations, replace cache ownership, or change integrations without authorization.

### E. Tools and the release review
- Run PHP syntax checks, WPCS/PHPCS, WordPress Plugin Check and targeted manual tests against the **actual prospective distribution package**, not merely a development checkout.
- Distinguish blocker vs warning vs false positive. Keep exact evidence, rule, line, patch and test result. Do not broadly apply `--fix` or mass cleanup to a proven codebase.
- Avoid unnecessary temporary release ZIPs. Publish one consolidated external candidate only after verified acceptance and consistent naming/version metadata.
- After an official WordPress.org review, address the whole **proven** set of findings in a cohesive response and reply in the **same existing email thread**; do not submit repeated partial fixes without reason.

### F. WordPress.org community translations (GlotPress)
- **After directory acceptance and WordPress.org SVN publication:** WordPress.org imports plugin source strings into its community GlotPress project at `https://translate.wordpress.org/projects/wp-plugins/{slug}/`. Plugin authors do not need to apply separately for the basic translation project. No need to treat its absence during an initial plugin review as a pre-publication defect.
- **Extraction contract:** use the plugin's actual slug as the single text domain, with correctly internationalized PHP strings and script-translation support where applicable. WordPress.org extracts source strings from code; a bundled POT or a GitHub translation repository is not a prerequisite for extraction.
- **Community moderation:** WordPress.org users can suggest translations. Proposed strings require approval by a locale General Translation Editor (GTE) or authorized Project Translation Editor (PTE); `Waiting` proposals are not delivered as approved language packs. For a first plugin language pack, at least 90% of stable code strings must be approved (`Current`). Requesting PTE status is a separate, optional community process; authors do not automatically control all locales.
- **Translation provenance and human review:** The WordPress Polyglots team does **not accept unreviewed machine translations**. Before proposing/importing AI-assisted strings for community approval, ensure they were reviewed by a fluent human against each locale's terminology and style guidelines. Distinguish an existing shipped catalog from WordPress.org-approved translations; do not assert that all bundled languages are community-approved. This does not trigger retroactive mass retranslation of accepted releases.
- **Protect existing shipped locales:** WordPress.org can import bundled `.mo` files on initial project import. Approved WordPress.org language packs can take precedence over packaged translations. **Do not remove bundled PO/MO catalogs, change accepted wording, or retranslate locales in a pre-publication compliance pass.** Only consider de-duplicating packages after actual import, approved packs, locale quality and administrator UI behavior have been checked for the specific product; use a separately approved release.
- **After approval (operational follow-up, not a release gate):** visit the GlotPress project and language-pack status for the actual slug, check import and locale coverage, and coordinate native-speaker review through the relevant Polyglots locale team when useful. Code updates remain GitHub-driven; WordPress.org SVN distributes the plugin; GlotPress manages translations. These three systems have distinct roles.
- **Boundary:** a project with 35+ bundled translations should not be assumed to have 35+ approved community language packs. Translation adoption and language-pack size optimizations are future distribution decisions, not authorization to alter an accepted plugin while its WordPress.org review is pending.

### G. Component boundary reliability: optional, evidence-led checks
These are general engineering questions from reviewing WordPress plugin implementation patterns, **not universal WordPress.org policy violations or automatic blockers**. Only review a topic when the component and a grounded failure mode actually exist in the plugin under consideration.
- **File ownership and cleanup:** Before replacing, unlinking or rewriting a public root-level artifact such as `llms.txt`, robots rules, sitemap files or generated exports, verify whether this plugin owns that specific artifact and preserve an existing file owned by an administrator or another plugin. Exercise create/disable/uninstall flows in an isolated fixture before changing established file behavior.
- **Missing-option and external-data consent:** For optional AI/content transfer, verify that the behavior when an option is absent matches the accepted consent policy and public disclosure, not merely the option's activation-time value. A change to an accepted opt-in or privacy default requires explicit product/security approval and targeted regression tests.
- **Remote services under failure:** Where the product already calls AI/translation/market APIs, check representative HTTP timeouts, response-size bounds, error handling, key confidentiality and retry semantics, preserving approved API contracts. Do not introduce an external dependency or reroute an established provider as part of documentation or a WordPress.org-only pass.
- **Hot-path database and memory work:** Where a component processes large sitemaps, commerce feeds, 404 traffic or queues, look for demonstrable unbounded scans, repeated writes, stale locks and recovery after interrupted jobs. Test on representative volumes before claiming an optimization need; performance concerns alone do not authorize cache, SQL, scheduler or schema changes.
- **Safety classification:** For any such observation, record the exact source line or isolated reproduction, impact and existing safeguard in the finding template below. Classify as `NEEDS_CONFIRMATION` or `FUTURE_IMPROVEMENT` by default. Upgrade to `REQUIRED_FOR_PUBLICATION` only when applicable official guidance, an actual reviewer requirement, or an independently verified release-blocking security/correctness issue justifies it. **No bulk audits, refactors, automatic tests or release blocks arise from this section.**

### H. Storage location and request-boundary lessons

These checks reflect the November 20 YSEO review and apply to relevant components only. Preserve accepted functionality, existing files, data, and product-specific exceptions. They do not authorize a cross-product refactor.
- **Storage location:** prefer the database for privileged settings and the media APIs for media. For other generated files, resolve the actual uploads directory using `wp_upload_dir()` and use a plugin-slug subdirectory. Check the error state, site context and path validity; do not fall back to a hard-coded uploads path. Do not write to core, plugin, or theme directories. Writes to the site root, wp-content outside uploads, or outside the installation need a genuine applicable exception. Cache drop-ins and genuine backup/migration products can have justified exceptions; SEO metadata export alone was not accepted as a site-backup exception in the YSEO review.
- **Private artifacts:** an uploads directory is normally web-accessible. Protect confidential exports against direct HTTP access across supported server configurations; `.htaccess` alone is not a portable guarantee. Consider database storage or authenticated encryption with keys kept outside public artifacts, with appropriate access checks. Preserve existing verified rollback anchors and do not silently relocate, overwrite or delete historical data. Changes to storage contracts require an approved narrow design and migration/rollback evidence.
- **Reviewable input sanitization:** `FILTER_CALLBACK` is not inherently forbidden, but passing a callback or returning an unchanged string after syntax/length checks does not by itself demonstrate context-appropriate sanitization. Review all analogous request boundaries, including scalar and nested inputs, and prefer explicit WordPress sanitizers after type checks and unslashing superglobals. Use field-specific validation for JSON, CSV, redirect patterns, HTML and credentials; do not apply a destructive blanket text sanitizer to structured content.
- **Structured data and output:** validate decoded schemas, expected keys and types, bounds and permissions before applying values. Keep URLs, regex patterns, HTML, identifiers and secrets semantically intact. For arrays validate shape and individual leaves. Investigate heuristic findings against actual source-to-sink behavior and document justified false positives. Avoid replacing an existing sanitizer with a PHPCS suppression as a substitute for evidence.
- **Release evidence:** check the exact distribution candidate against the complete review history. A green Plugin Check or targeted WPCS run alone does not prove reviewer acceptance. Test clean install with WP_DEBUG, upgrades and the affected user workflows. Reply briefly in the existing reviewer email thread only after uploading the corrected package; mention necessary clarifications rather than a long change inventory.
- **Scope:** keep existing packaged locales; community translation participation is optional. Do not remove or upload machine-generated catalogs for community approval without appropriate human review. Apply new checks during approved development and publication preparation, not as a blanket rewrite or automatic CI requirement.

## 4. Minimal finding / decision record

```text
Product + accepted baseline:
Source / requirement (URL or reviewer quote):
Finding (file:line, exact reproducible behavior):
Classification: REQUIRED_FOR_PUBLICATION | NEEDS_CONFIRMATION | FUTURE_IMPROVEMENT
Effect on accepted functionality: NONE | POSSIBLE | YES
Minimal proposed remedy:
Regression evidence needed:
Decision: DOCUMENT | ASK | PATCH (explicitly approved when behavior changes)
```

A `FUTURE_IMPROVEMENT` stays in the backlog and does not expand the current publication work.

## 5. Where to stop

**Stop and obtain explicit approval** before changing algorithms, cache behavior, migrations, DB schemas, AI/API routing, integration contracts, localization engine behavior, user-facing workflows, billing, or previously accepted UX. A speculative security improvement is not automatically an urgent WordPress.org publication blocker. A verified exploitable security issue should be clearly escalated, with evidence and a narrow corrective plan; do not conceal it and do not unilaterally rewrite unrelated modules.

Keep development open and human-governed. Guidance should prevent repeat review cycles *without creating new product regressions*.

## 6. Canonical sources

- WordPress Plugin Directory guidelines: https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/
- WordPress.org Plugin Developer FAQ (submission/packaging/review): https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/
- WordPress Plugin Check: https://wordpress.org/plugins/plugin-check/
- WordPress plugin security: https://developer.wordpress.org/plugins/security/
- WordPress best practices and namespace/prefix guidance: https://developer.wordpress.org/plugins/plugin-basics/best-practices/
- WordPress.org translation import and language packs: https://make.wordpress.org/meta/handbook/tutorials-guides/translations/
- WordPress Polyglots guide for plugin/theme authors: https://make.wordpress.org/polyglots/handbook/plugin-theme-authors-guide/
- WordPress Polyglots translation review and PTE process: https://make.wordpress.org/polyglots/handbook/plugin-theme-authors-guide/pte-request/
- WordPress plugin internationalization guidance: https://developer.wordpress.org/plugins/internationalization/how-to-internationalize-your-plugin/
- WordPress uploads API: https://developer.wordpress.org/reference/functions/wp_upload_dir/
- WordPress sanitization and escaping: https://developer.wordpress.org/apis/security/sanitizing/ and https://developer.wordpress.org/apis/security/escaping/
- WordPress.org review cases: private YSEO review emails dated 2026-11-08, 2026-11-13 and 2026-11-20. **This guide summarizes lessons; the original reviewer email is not copied into the public repository.**

**Simple rule:** Build correctly the first time. Preserve accepted functionality. Correct only evidenced WordPress.org publication issues, with proportionate tests and clear human approval for behavioral changes.

## Additional review lessons — November–December 2026

**Advisory checklist only.** These generalized lessons are not evidence of defects in this repository. Read and check applicable paths during normal feature development and pre-publication review. Do not start a refactor, mass replacement, new audit project, translation rewrite, release, or automation because this section exists. Preserve accepted behavior, stored data, public contracts, performance and earlier compliance fixes. Only a proven, explicitly authorized defect warrants a minimal correction.

- **Read authorization and background jobs:** Apply object-level permissions to sensitive reads as well as writes. Inspect localized JavaScript, initial page payloads, REST/AJAX status responses, exports and background job state. Do not expose private/unpublished object IDs, cursors, queues or job diagnostics to users lacking access. Match the visibility of global job state to the existing job-management capability; preserve permitted per-object editing. Test administrator and restricted roles separately.
- **Request data through its final use:** Treat server headers, request paths and query strings as untrusted. Validate and sanitize according to semantic type, including after percent-decoding or other transformations, before URL construction, filters, storage or execution. Check malformed escapes, control characters, markup, Unicode, encoded slugs, subdirectory installations and legitimate query parameters. Do not apply a generic text sanitizer to complete URLs or structured payloads if it damages their syntax. Explain custom boundary validators and prove their behavior with focused tests.
- **Regex and CSV:** Syntax compilation is not input sanitization. Validate regex origins with a context-specific policy before persistence, for both manual entry and imports. Preserve legitimate captures, escapes and replacement semantics; reject unsafe markup/control data rather than silently changing the meaning of a rule. Keep existing execution limits and destination validation. Parse bounded CSV first and sanitize individual columns, with the same validation for interactive and imported values.
- **Nested arrays and structured text:** Verify type, depth/size bounds, allowlisted fields, scalar leaves, numeric IDs and per-object permissions. For multiline keyphrases or JSON, preserve meaningful delimiters and sanitize parsed values before use. Do not flatten nested arrays or corrupt HTML/JSON/CSV/regex by mass replacement. Review heuristic warnings in context; retain precise explanations and tests for intentional structured data.
- **Protected filesystem storage:** Resolve permitted locations through WordPress APIs; do not fall back to hard-coded paths. For private artifacts in uploads, check direct HTTP access protection, directory/file permissions and any existing encryption. Apache deny rules are not universal on other servers; preserve independent protections. Do not change accepted backup formats or storage architecture based solely on this checklist.
- **External services:** Distinguish automatic outbound calls from ordinary reference links. Verify disclosures, actual triggers, transmitted data and current terms/privacy destinations. Do not alter integrations merely because a URL appears in code.
- **Cumulative regression review:** Keep prior confirmed fixes (nonces, capabilities, prefixes, prepared SQL, output escaping, storage and compatibility) in the regression matrix. A new review mentioning fewer topics is not proof that earlier topics are formally cleared. Run targeted positive and negative cases, compare the actual distribution against the accepted baseline, and test a clean WordPress installation with WP_DEBUG enabled. Record unavailable checks as such; a green Plugin Check alone is not directory approval.
- **Localization:** If an authorized correction introduces or changes translatable messages, reconcile the source catalog and every existing shipped locale together, preserve unrelated translations, and validate compiled catalogs/placeholders. No per-language release or mass retranslation is implied; community approval remains separate.

References: [Sanitizing data](https://developer.wordpress.org/apis/security/sanitizing/), [Escaping data](https://developer.wordpress.org/apis/security/escaping/), [User capabilities](https://developer.wordpress.org/plugins/security/checking-user-capabilities/), [Nonces](https://developer.wordpress.org/plugins/security/nonces/), [Plugin guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/), [Debugging WordPress](https://developer.wordpress.org/advanced-administration/debug/debug-wordpress/).


## Final cumulative review checklist — 2026-12-17 (v1.4.0)

YSEO 5.87.8 was approved on 2026-12-13 after successive reviews. This is a reusable advisory pre-submission pass, not a guarantee of first-pass approval for other products and not authorization to refactor. Preserve all earlier sections and product-specific accepted behavior.

| Check | Evidence to collect |
|---|---|
| Request authenticity and authorization | Nonce and capability before actions; per-object permissions for reads/writes; restricted-role tests; no global job state or private IDs exposed in page bootstrap, AJAX or REST. |
| Input boundaries | Type check, unslash, context-appropriate sanitization and validation of GET/POST/REQUEST/COOKIE/SERVER, filter_input/filter_var callbacks and nested arrays; reject malformed inputs; repeat validation after decoding/transformation. |
| Structured data | Bound CSV/JSON/arrays; sanitize fields individually; test multiline phrases, legitimate regex captures/escapes and Unicode; manual and imported redirects follow equivalent validation; syntax compilation alone is insufficient. |
| Output and SQL | Escape late for actual HTML, attribute, URL, JS, XML or plain-text context; prepared SQL for untrusted values; document justified context-specific false positives, not blanket suppressions. |
| Unique identifiers | Distinct prefix of at least four characters for owned global identifiers, hooks and stored keys; preserve historical data through explicitly approved compatibility mechanisms. |
| File placement and privacy | WordPress-resolved uploads/plugin-slug location or documented applicable exception; no hard-coded fallback; protect private artifacts from HTTP access (including Apache deny rules where applicable and independent protection on other servers); retain rollback/encryption. |
| External services | Actual outbound calls versus reference links; document operator, purpose, data, trigger, terms and privacy; check live links; preserve consent and local functionality. |
| Distribution | GPL/licensing, correct slug/text domain, actual package inventory, lowercase installer, normalized version, header/stable tag/changelog/checksums; check current WordPress stable version immediately before submission; test that version before declaring Tested up to. |
| Acceptance | Exact ZIP: Plugin Check, relevant WPCS/PHPCS, PHP compatibility, clean install with WP_DEBUG=true and inspect logs, upgrade and targeted positive/negative functional tests. Distinguish observed success from untested cases. |
| Regression preservation | Diff against accepted release; enumerate allowed files and justify each change; preserve previous fixes, stored data, locales, APIs and accepted UX. Re-run applicable cumulative regression cases. |
| Submission | Verify GitHub stable source/tag/release and installer digests; upload corrected ZIP and reply concisely in same review thread. After approval, follow SVN release procedure; no unsolicited reply when approval email asks not to reply. |

The December 9 YSEO upload rejection was a stale Tested up to declaration after the WordPress stable release changed; not a code regression. Check official releases again on the day of submission (https://wordpress.org/download/releases/). Never claim compatibility without testing. For confirmed findings use the existing finding template; only minimal authorized patches. No GitHub Actions or broad automated fixes. Public guidance summarizes engineering lessons without reproducing private correspondence.

## Directory publication and verification — v1.5.0

Apply these manual checks at the relevant stage. Keep the existing scope and approval rules. No workflow runs, product changes or deployment are authorized by this guidance.

### Before submission
- Check Contributors against intended WordPress.org user IDs, independently of GitHub handles, branding and SVN permissions. Verify the proposed slug, text domain, plugin folder, tested WordPress/PHP versions and release metadata against the actual installer. Recheck the stable WordPress release on submission day.
- Prepare approved English directory artwork separately from runtime assets. Inspect both banner sizes (772×250, 1544×500), icons (128×128, 256×256) and any gallery at actual size, narrow width and thumbnail scale. Check edges, clipped rows, outdated version labels, contrast, demo data and privacy. Match screenshot-N images to the numbered Screenshots section in readme.txt. Artwork is optional directory presentation.
- Preserve the exact submitted archive and SHA-256. Record the reviewed version, assigned slug and any required follow-up. Never share credentials or private correspondence.

### After approval
- Approval, a signed-in preview, an SVN commit, public listing and availability to sites are distinct milestones. Read the actual status notice. Public SVN listing alone does not establish write access.
- Review the target and current contents before committing. For first publication, reconcile any existing files before proceeding. Put approved plugin files directly in trunk, copy the release to tags/<version>, match Stable tag and main header, and keep directory artwork in top-level assets. Do not upload the installer ZIP or internal tooling. Preserve runtime assets.
- With release authorization, record the SVN revision, verify exported files against the approved payload and check the release dashboard or email for required confirmation. If interrupted, inspect remote state before retrying. Do not repeat a successful commit to address propagation delay.
- Verify anonymously: page, version, download, artwork and gallery order. Compare extracted distribution files with the approved payload, accounting for documented packaging differences. Test installation and activation from the directory on a clean site. Track pending distribution, indexing and translation import separately. Check the submission page before submitting the next plugin.
- Artwork-only corrections can be committed separately to top-level assets without retagging or bumping plugin code. Allow for CDN caching. Recheck captions if screenshot order changes.

References: [Readme](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/) · [Artwork](https://developer.wordpress.org/plugins/wordpress-org/plugin-assets/) · [SVN](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion/) · [Confirmation](https://developer.wordpress.org/plugins/wordpress-org/release-confirmation-emails/).

## Submission ZIP size and translation verification (1.6.0)

- For each initial or revised web submission, check the live [submission form](https://wordpress.org/plugins/add/) again. On 2026-12-31 the ZIP field advertised data-maxbytes=10485760 (10 MiB). Record the exact compressed installer size in bytes, current limit, remaining bytes and SHA-256 after final packaging. Stop that upload if over the applicable limit. This observation does not establish a limit for SVN, extracted files, GitHub or site uploads.
- Exclude separate directory graphics, local tooling and internal evidence. Preserve runtime assets, required libraries, licenses, source availability and shipped translations. If oversized, report largest entries and propose safe packaging changes before removing anything required. Re-test any changed archive.
- In addition to section F, track separately: English source plus shipped locale pairs, actual runtime language switching, WordPress.org Stable strings and published packs, and Stable Readme (directory copy). A directory translation prompt alone cannot establish missing runtime support. Count actual locales, do not double-count PO/MO or assume full coverage from filenames.
- Check source-equivalent strings in context, placeholders, plurals, JS and PHP. Test user and site locales independently with and without official packs on a disposable install. Compare updates to reviewed local catalogs. Preserve shipped support and report conflicts. After publication record locale-specific Current/Waiting counts and readme coverage separately, or mark unavailable. See the [Polyglots author guide](https://make.wordpress.org/polyglots/handbook/plugin-theme-authors-guide/).

## 1.7.0 — Product descriptions and release integrity

These are Yablonsky editorial conventions. Apply them during an authorized documentation pass. They do not authorize a release or changes to accepted behavior.

- Preserve existing benefits, free feature boundaries, supported integrations, limitations, attribution, community translation options and service disclosures. For an addition, start with the actual current copy and show the exact diff. Flag any removal or semantic change for explicit approval. Avoid unsupported comparisons or implying optional paid services are free.
- In GitHub README.md and the Description of WordPress readme.txt, use **Multilingual interface** without a numerical headline. Name each verified interface language in its own language. Start with English, then Simplified and Traditional Chinese where shipped. Use one flowing paragraph with a middle dot between every pair. Avoid manual line breaks or an RTL-first paragraph. Review desktop and narrow layouts, including RTL names. Keep About concise without a numerical sales claim.
- Derive the list per product from actual runtime support. Reconcile source English, usable catalogs, locale variants and fallback behavior. Distinguish interface languages, site content languages, AI capabilities and community language packs. Preserve invitations to improve translations and link the assigned WordPress.org project when available. Do not promise complete coverage solely from file counts.
- Do not bump a product version solely for listing copy or artwork. Compare the intended diff with the published baseline. Keep GitHub and distribution documentation consistent; refresh applicable checksums and record any distribution digest change. Preserve existing release artifacts. An SVN documentation change may regenerate the downloadable ZIP.
- Batch editorial changes. Check the effective stable readme and release policy before an authorized publication. A trunk-only edit may not reach the page. Never assume a released tag is mutable based on another plugin. Respect tag locks and [Release Confirmation](https://developer.wordpress.org/plugins/wordpress-org/release-confirmation-emails/); defer protected changes to the next planned release. No forced retagging or repeated submissions.
- Verify the resulting public text against the previous page, including commerce, FAQ, service links, translation link and screenshot captions. Track SVN acceptance, search indexing, rollout and installation separately. Recheck the next submission form rather than assuming availability from an approval notice.
