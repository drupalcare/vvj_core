# Changelog

All notable changes to the VVJ Core module are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project follows [Semantic
Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [2.1.0] — 2026-11-27

First release from the new `2.1.x` branch. Covers everything since 2.0.2, the
last published release.

### Changed

- Accessibility: the focus trap skips hidden, inert and roving (tabindex -1) controls, reads the controls on every Tab, takes the opener from the caller and removes its listener on release; Left and Right swap on right-to-left pages in keyboard navigation; a segmented control moves its Tab stop on click; the VVJ AI brief panel is a named region, announces itself, returns focus to the format select when closed from inside, and its separator text passes 4.5:1.
- VVJ Patterns has a W3CSS bridge: the W3CSS theme and its sub-themes give the Patterns their `--r-text`, `--r-background` and `--r-border` colors.
- VVJ Patterns W3CSS bridge: the stage (number tiles, glass, dark panels) takes the scheme's brand color (`--w3css-scheme-dark-background`, else `--w3css-custom-header-background`, else `--w3css-scheme-keyframe-border`) instead of a neutral gray from the region text.
- VVJ Patterns Solo bridge reads the current Solo region color names first and the 1.x short names second, so it keeps its colors on current Solo.
- Extend and Appearance pages: every module and theme description is a short, professional statement that begins with a verb; credits, links and version notes moved out of the info files.
- VVJ logo in a header on the VVJ AI page (vvj_core_ai).
- Text follows the drupal.org standards: the module description begins with a verb, settings titles are in sentence case, the reserved-identifier error no longer says "Please", comments use American spelling, and the README has its project and issue queue links.
- Element base: `Drupal.Vvj.ownWidth()` and `Drupal.Vvj.watchOwnWidth()` now live here, so vvjb, vvjf, vvjp and vvjr share one copy of the Pattern-width helpers. Behavior is unchanged.
- JavaScript follows Drupal core's ESLint and Prettier rules. As in core's own JavaScript, files no longer start with `'use strict';`.
- Code style: JavaScript and CSS follow Drupal core's ESLint, Stylelint and Prettier rules, and the spell-check job passes with a project word file. Rendering and behavior are unchanged.

### Added

- Help page: follows the drupal.org help text standard (translatable About and Uses sections) instead of printing README.md as raw text.
- `scripts/check-vvj-bridges.py` and a `vvj-bridges` CI job: fail on a bridge library with `dependencies`, a module bridge token its Pattern base never declares, or a shared `--vvj-theme-*` role missing from one of the two bridges.
- `vvj_patterns` bridges: three new shared roles (`--vvj-theme-active-bg`, `--vvj-theme-active-text`, `--vvj-theme-control-line`) so module bridges never spell `--r-*` names.
- **Patterns theme bridges**: under Solo or APEX (or a sub-theme of either), `vvj_patterns` loads a bridge that takes the Pattern colors from the theme region the Pattern sits in, with lighter, darker and see-through shades mixed from those colors. Every other theme keeps the black-and-white look.
- **Patterns**: two new sub-modules. `vvj_patterns` is the shared base for the ready-made designs each VVJ format ships: it reads each format's `patterns/<id>/pattern.yml` and adds a "Patterns" section with a "Pattern" select to the format settings. `vvj_patterns_demo` is optional example content: a "VVJ Slide" content type, five demo slides with pictures, and example views with one page per Pattern.
- **`vvj_core_ai`**: optional AI sub-module: **Build a VVJ view with AI** on the
  Views admin page. Choose a format, a content type, fields or a view mode (only
  where the format keeps one, asked of the format, not a list) and how many;
  describe it; the model names the view and picks its fields and sort from this
  site's own fields. The view is created **disabled**, as a **block** (a page on
  request), with no pager, its features switched on and named, and it goes
  through Views' own validation before it is saved. Per-format briefs in
  `vvj_core_ai.briefs`. Requires `drupal/ai`; the parent module does not.
  Replaces the chat tools and agent of the first draft (unreleased), removed on
  2026-09-27.

### Fixed

- Patterns: new shared spacing, radius, type, motion and shadow variables, and `--vvj-accent`, `--vvj-font-mono`, `--vvj-focus`, which Patterns already used but nothing defined.
- Patterns: `scripts/check-vvj-rules.py` and `scripts/browser/` check the Pattern rules, each with a self-test.
- Patterns: on right-to-left pages the Previous and Next arrows point the reading way (Previous on the right points right).
- Patterns: split text (Board, Aperture, Nightstory, Story Reel) follows the text's own direction, so English on an Arabic page no longer prints its words back to front; Arabic and Hebrew text splits by word only, so letters stay joined.
- Patterns under APEX: where a region leaves its button, menu-hover or border colors to APEX (which derives them from Color 1 and 2), Pattern buttons, active tabs, marks and progress fills no longer take the region ground and vanish; they use the region text color with ground-colored words, idle tabs the raised step and progress tracks a light text mix. Schemes that set their own colors are unchanged. Under Solo, Pattern button words no longer read `--r-sc-tx-bt(-h)`, which four predefined schemes set for Solo's own button ground.
- Patterns: under Solo and APEX (same rule in both), the dark stage takes the brand primary color (Solo: the region heading color; APEX: the scheme primary) (lightness capped so its words keep at least 4.5:1; 12.8:1 with the default scheme) and the stage words take the light ink. Both bridges declare the same five brand roles for module bridges: `--vvj-theme-primary`, `-secondary`, `-accent`, `-ink-light` and `-ink-dark`.
- Patterns: under Solo and APEX, muted words (`--vvj-muted`) mix 15% of the ground into the text instead of 30%, so they keep a 4.5:1 contrast (measured 3.58:1 before, 5.0:1 after on apex_theme).
- The foundation and accessibility layers named the 3D carousel `vvjc-carousel-3d`, a tag vvjc never prints; they now use `vvjc-carousel`, so vvjc gets the same container setup, focus ring and visually-hidden rules as the other VVJ elements.
- VVJ Patterns demo: the Stage, Spotlight and Cards example pages show 5, 6 and 8 slides, the most each Pattern is designed for (its pattern.yml), so extra content no longer squeezes them.
- `scripts/check-vvj-motion.py`: a deliberate style-write-then-read can be allowed with `// vvj-motion: allow (d) <reason>` on the function's first line; a marker without a reason still warns (two self-test cases).
- The AI brief and the demo stage remove their event listeners when Drupal detaches the behavior, so content replaced by Ajax no longer leaves listeners behind.

## [2.0.1 to 2.0.2] (last release 2026-10-11)








### Fixed



- **v1 → v2 conversion, and an upgrade audit that tells the truth.** A real v1
  database showed VVJ views keeping their v1 option shapes: numbers stored as
  strings, booleans as integers, and options renamed during 1.x. The views
  failed schema validation, and two renamed options silently stopped working.
  `VvjUpgradeAuditor` gains `normalize()`/`normalizeAll()`, which each
  pattern's update hook now calls, and a real `detectDrift()`. It used to be a
  stub that always answered "no drift". `VvjStylePluginBase` gains
  `upgradeLegacyOptions()` for per-pattern conversions.
- `drush vvj:upgrade` found no views on any site unless `--module` was given:
  Drush lifted "all." out of the option description as its default. Its
  apply step also printed "Migration complete." without changing anything.
  Both fixed.
- **Twenty FunctionalJavascript failures across ten pattern modules**, all on
  `assert($view !== NULL)` in the shared `VvjPatternJavascriptTestBase`. Each
  pattern ships its example view as *optional* config, which installs only once
  its dependencies exist; the view depends on `node.type.article`, which nothing
  supplies at module-install time. The base class created the type afterwards —
  too late, so the view was never there. It now re-runs
  `installOptionalConfig()` once the type exists.
- **`statusCodeEquals()` in JavaScript tests.** A WebDriver test drives a real
  browser through Selenium, which cannot report an HTTP status code, so the
  assertion threw rather than failed. Replaced with a check that works there.
- **Kernel tests on Drupal 12.** `text_with_summary` was removed from core's
  text module; the `body` field these tests create for a config dependency now
  uses `text_long`.
- Four README table rows that had been truncated mid-sentence at exactly 80
  characters, restored from git history.

### Changed

- Lint backlog cleared: stylelint, eslint and cspell all pass. `@media
  (prefers-contrast: high)` was corrected to `more` in the `vvjb` and `vvjc`
  stylesheets (not in vvj_core, which has no such rule): `high` is not a value
  the spec defines, so those accessibility rules had never applied in any
  current browser.
- `composer.json` now suggests `drupal/ai`, naming the sub-module that needs it.

---

## [2.0.0] (2026-08-30)

**Initial release.** VVJ Core is the foundation module for the VVJ Views
renderer family: required by `drupal/vvja`, `drupal/vvjb`, `drupal/vvjc`,
`drupal/vvjf`, `drupal/vvjh`, `drupal/vvjl`, `drupal/vvjp`, `drupal/vvjr`,
`drupal/vvjs`, `drupal/vvjt`.

### Added

- **`VvjStylePluginBase`** abstract Views Style plugin base class providing
  standardized form-section construction (`buildAdvancedSection`,
  `buildDeepLinkingSection`, `buildBreakpointSelect`, `buildAnimationSelect`,
  `buildTokenDocumentation`, `buildWarningMessage`, `setDefaultElementWeights`),
  unique-id generation, library list construction, validate(), render(), and a
  `requiresFieldsRow()` hook (default TRUE; patterns that can render arbitrary
  row plugins, like vvjs's regular slideshow, override it to relax the
  Fields-row requirement/enforcement). Pattern modules subclass and only
  implement pattern-specific concerns.
- **Shared services**:
  - `vvj_core.svg_sanitizer`: allowlist-driven SVG sanitizer (defense in depth)
  - `vvj_core.token_resolver`: `[vvjX:field]` and `[vvjX:field:plain]` token
    replacement
  - `vvj_core.breakpoint_registry`: canonical responsive-breakpoint values +
    labels
  - `vvj_core.unique_id_generator`: random_int-based stable IDs
- **Constants enums**: `Breakpoints`, `Easing`, `AnimationDirection`,
  `ValidationBounds`: typed PHP 8.3 constants shared across all VVJ modules.
- **OOP `#[Hook]` classes** under `src/Hook/`:
  - `VvjCoreHelpHook`: README rendering on `help.page.vvj_core`
  - `VvjCoreThemeHook`: placeholder for future shared theme hooks
  - `VvjCorePreprocessHook`: base preprocess primitives consumable by pattern
    modules
- **`safe_html` Twig filter** via `VvjCoreTwigExtension`, replaces the
  per-module duplicates that previous v1 VVJ modules each shipped.
- **`drush vvj:upgrade`** post-upgrade audit command (backed by the
  Drush-independent, unit-tested `vvj_core.upgrade_auditor` service): scans
  every View using a VVJ style plugin and confirms it is on the current schema,
  reporting any option-key drift. Run after updating a site from v1 to v2.
  Because the v2.0 drop-in upgrade has no breaking renames, it reports "No
  migration needed". Supports `--dry-run` and `--module=vvja,vvjs`.
- **JS Custom Element base class** at `js/vvj-element-base.js`:
  - `VvjElementBase extends HTMLElement` with lazy IntersectionObserver
    hydration (lighthouse-100 by default)
  - AbortController-tracked listeners (clean disconnect)
  - Reduced-motion awareness via `prefers-reduced-motion` media query
  - `withTransition()` helper for `document.startViewTransition()` with graceful
    fallback
  - `emit()` helper for `vvj:*` CustomEvent dispatch on `document`
- **JS helper modules**:
  - `vvj-deeplink-bridge.js`: URL-hash sync + `history.replaceState` for any
    pattern that supports deep-linking
  - `vvj-keyboard-nav.js`: Up/Down/Home/End primitives shared by accordion /
    tabs / carousels
  - `vvj-focus-trap.js`: modal focus trap for lightbox-style patterns
  - `vvj-token-bridge.js`: Drupal.behaviors → custom-element handoff
- **CSS architecture**:
  - `vvj-tokens.css`: APEX `--apex-*` and `--r-*` token bridge with
    system-color-keyword fallbacks for non-APEX sites
  - `vvj-base.css`: cascade-layer ladder (`vvj.foundation, .tokens, .base,
    .pattern, .theme`), container-query setup, reduced-motion baseline
  - `vvj-a11y.css`: AAA-level focus indicators, forced-colors fallbacks

### Drupal core / PHP

- Requires Drupal `^11.3` or `^12`
- Requires PHP `>=8.3`

### Planned for a later 2.0.x release

- `drush vvj:upgrade [--dry-run]`: audit helper for future option-key
  migrations (not in 2.0.0-alpha1).
