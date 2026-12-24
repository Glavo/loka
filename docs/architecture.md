# Loka Architecture & Baseline Plan

**Loka** (`org.glavo.loka`) is a modern, lightweight, modular, and trimmable **Java 17** localization and Unicode library designed as a clean-slate replacement for ICU4J.

It adopts an ICU4X-inspired separation of algorithms and data while remaining idiomatic to modern Java (`java.time`, `CharSequence`, immutable value types, records/sealed hierarchies, and JPMS), and consolidates the localization, CLDR, and Unicode infrastructure currently maintained separately in **HMCL** and **Oruto**.

> **Status**: Baseline architectural plan. Items under [Open Decisions](#82-open-decisions-pending-refinement) are being refined before implementation begins.

---

## 1. Principles and Scope

### 1.1 Architectural Invariants
1. **Java 17 Baseline & First-Class JPMS**: All published artifacts target Java 17 bytecode (`--release 17`) and declare an explicit `module-info.java`, ensuring compatibility with both Java 17 consumers (such as HMCL) and newer runtimes (such as Oruto on Java 25).
2. **Strict `java.base`-Only Core**: Runtime modules depend solely on `java.base` (plus compile-time JetBrains Annotations). No `java.desktop`, `java.xml`, `java.logging`, JSON libraries, JNA, or native FFM bindings are allowed in core runtime modules.
3. **Zero Runtime Reflection & AOT Tier-1**: No `Class.forName`, reflective instantiation, or dynamic bytecode generation at runtime. Extension points use explicit registration or standard `ServiceLoader`, making Loka compatible with GraalVM `native-image` and Oruto's strict `:oruto-arch-checks` guardrails (`Linker`-free, reflection-free, `java.desktop`-free).
4. **Immutable, `java.util.Locale`-Native, Allocation-Conscious APIs**:
   - **`java.util.Locale` is the sole first-class locale type** across all public APIs (avoiding ICU4J's `ULocale` conversion tax and overload duplication), complemented by the `Locales` utility class and structured subtag/preference types (`Script`, `LocalePreferences`).
   - Every formatter, matcher, catalog, and data table is immutable and thread-safe.
   - No hidden dependence on mutable `Locale.getDefault()`; locale parameters are always explicit.
   - Hot paths (Unicode property lookups, Bidi, segmentation, plural selection) operate on `int` code points, `CharSequence`, streaming states, and zero-allocation callbacks (`BreakSink`, `Appendable`).
5. **Three-Dimensional Trimmability**:
   - **By Capability**: Fine-grained JPMS modules so text-layout consumers pay zero cost for CLDR formatting, and app-localization consumers pay zero cost for Unicode segmentation/Bidi tables.
   - **By Locale**: Build-time CLDR data slicing extracts only the locales and features an application declares into a compact binary pack.
   - **By Data Backend**: Deterministic CLDR binary packs work identically across JDK versions and stripped `jlink` runtimes (even without `jdk.localedata`), with an optional zero-data JDK bridge for ultra-minimal footprints.

### 1.2 Explicit Non-Goals (Dropped ICU4J Legacy)
Loka intentionally omits legacy ICU4J subsystems that bloat JAR size or duplicate modern JDK facilities:
- Legacy character set conversion (`UConverter`, EBCDIC, SCSU, BOCU-1, ISO-2022) — modern systems use UTF-8/UTF-16 and `java.nio.charset`.
- Mutable pre-Java-8 APIs (`Calendar`, `TimeZone`, mutable `Format` hierarchies, `ChoiceFormat`, `MessageFormat 1.0`). All temporal formatting builds directly on `java.time`.
- Monolithic ICU `.res` / `.dat` bundles (~14+ MB).
- Niche or heavyweight subsystems out of core scope: `Transliterator`, `RuleBasedNumberFormat` (spellout), `SpoofChecker`, `StringSearch`, `AlphabeticIndex`, legacy DOS/mainframe visual Bidi transforms, and historical currency tender metadata. (Individual capabilities may be added later as strictly separate optional modules if needed.)

---

## 2. Adoption Targets & Capability Consolidation

Loka is designed to directly replace internal Unicode, CLDR, and localization code in both **HMCL** and **Oruto** while decoupling application-specific concerns.

| Capability Area | Source in HMCL / Oruto | Target in Loka & Decoupling Boundary |
| :--- | :--- | :--- |
| Locale canonicalization, macrolanguages, script inference, fallback chains, matching | HMCL `LocaleUtils`, `DefaultResourceBundleControl`, `sublanguages.csv`, `language_aliases.csv`, `default_script.csv`; Oruto `LocaleMatcher` | Unified in `loka-locale`: CLDR Likely Subtags + UTS #35 Language Distance + IANA Language Subtag Registry (macrolanguages, aliases, variant-implied scripts), plus configurable fallback policies (standard CLDR, macrolanguage expansion, legacy `zh-CN`/`zh-TW` aliases). |
| Writing direction & writing mode | HMCL `TextDirection`; Oruto `TextDirection`, `WritingMode` | Unified in `loka-locale`: inherent `TextDirection` (`LTR`, `RTL`), paragraph input `BidiBaseDirection` (`LTR`, `RTL`, `AUTO`), and `WritingMode` (`HORIZONTAL_TB`, `VERTICAL_LR`, `VERTICAL_RL`), extensible for private-use scripts (`Qabs`). |
| Time zone → region & Windows GeoID | HMCL `RegionUtils`, `UpdateTimeZoneRegions`, `timezone_regions.csv` | `loka-region`: IANA TZDB (`zone1970.tab` + `backward`) mapping, CLDR territory containment, pure-Java `WindowsGeoId` mapping table, and pluggable `SystemRegionDetector` (callers supply OS GeoID via JNA or FFM; zero native deps in Loka). |
| Multi-locale text value object | HMCL `LocalizedText` | `loka-locale`: immutable plain-or-mapped `LocalizedText` resolved via Loka matching/fallback. Completely decoupled from Gson (serialization adapters live in callers or optional bridge modules). |
| Locale display names & build-time pruning | HMCL `SupportedLocale.getDisplayName`, `CreateLocaleNamesResourceBundle`, `LocaleNamesOverride*.properties` | `loka-displaynames` + Gradle slicer: backed by pinned CLDR JSON instead of the host JDK's `Locale.getDisplayName`, supporting standard vs dialect composition, macrolanguage sub-labels (`中文 (文言)`), override layers, and N×N build-time pruning. |
| Locale-dispatched custom translators | HMCL `Translator`, `Translator_lzh`, `SupportedLocale.getTranslator` | `LocaleServiceRegistry<T>` in `loka-locale`: reflection-free, `LocaleMatcher`-driven service dispatch replacing `Class.forName` + `MethodHandles`. Domain logic (such as Minecraft versions or Classical Chinese formatting) stays in the application. |
| Upside-down / pseudo-localization | HMCL `Translator_en_Qabs`, `UpsideDownTranslate`, `upside_down.txt` | `loka-pseudo`: AST-aware pseudo-localizers (`en-Qabs` upside-down, `en-XA` accented/expanded, `ar-XB` pseudo-Bidi) that preserve placeholders and markup structurally rather than via fragile regexes. |
| UCD properties & compact codepoint tries | Oruto `CodepointTrie`, `UnicodeProperties`, `UcdData`, `UcdRangeCompiler` | `loka-unicode-props`: split-domain, lazy-loaded compact binary tries (replacing Base64/GZIP strings in `.class` files). Returns standard ISO 15924 `Script` and `ScriptExtensions` instead of Oruto's OpenType `TableTag` (`oruto-text` keeps a thin `Script -> TableTag` mapping). |
| Code point sets & OpenType range hints | Oruto `UnicodeRangeSet`, `UnicodeRangeBits` | `UnicodeRangeSet` evolves into immutable `CodePointSet` in `loka-unicode-props` (replacing ICU4J `UnicodeSet` + CSS `unicode-range` parsing). OpenType-specific `OS/2` `UnicodeRangeBits` remains in `oruto-font`. |
| UAX #9 Bidi, UAX #29 Segmentation, UAX #14 Line Breaking | Oruto `BidiResolver`, `BidiParagraph`, `BidiRun`, `BidiIsolate`, `GraphemeBreaker`, `LineBreaker`, `BuiltInComplexLineBreakProvider` | `loka-unicode-bidi` and `loka-unicode-segmenter` (+ optional `loka-unicode-segmenter-sea`). Adds UAX #29 Word & Sentence breakers and CSS `LineBreakStyle` options while preserving zero-allocation APIs. |
| Hyphenation | Oruto `HyphenationProvider`, `LiangHyphenator` | Optional `loka-hyphenator` module upgrading the `HashMap` node tree to a compact flat array trie with pluggable pattern packs. |
| CLDR plural rules | Oruto `PluralRules`, `PluralCategory` | `loka-plurals`: retains zero-allocation compiled Java switch rules; adds full CLDR operands (`c`/`e` compact exponent), `PluralRange` selection, and low-allocation decimal fast paths. |
| Number, date, unit, list, relative-time formatting | Oruto `LocaleFormatter`; HMCL `DataSizeUnit`, `Translator.formatDateTime`/`formatSpeed` | `loka-format`: immutable formatters with CLDR semantic date/time skeletons (eliminating manual per-locale date pattern translation), IEC/SI byte & speed units, compact numbers, lists, and relative time. |
| Message catalogs, AOT codegen, & l10n Gradle tasks | Oruto `oruto-i18n/compiler`, `GenerateI18nTask`; HMCL `CheckTranslations`, `SyncTranslations`, `CreateLanguageList` | `loka-message`, `loka-compiler`, and `loka-gradle-plugin`: unified Message IR supporting MF2, Fluent, and legacy `.properties`, offering both AOT typed Java codegen (Oruto) and runtime dynamic catalogs (HMCL), plus lint/sync/manifest/slicing tasks. |

---

## 3. Modular Architecture & Dependency Topology

### 3.1 Acyclic JPMS Module Graph

```text
Layer 3 — Application Localization & Build Tooling:
  loka-message                ──► loka-locale, loka-plurals, loka-format
  loka-pseudo                 ──► loka-locale  (optional integration with loka-message IR)
  loka-compiler               ──► loka-message, loka-locale, loka-data-spi        [build-time only]
  loka-gradle-plugin          ──► loka-compiler, loka-pseudo                      [build-time only]

Layer 2 — CLDR Grammar, Formatting & Collation:
  loka-plurals                ──► loka-locale
  loka-displaynames           ──► loka-locale, loka-data-spi
  loka-format                 ──► loka-locale, loka-plurals, loka-data-spi
  loka-format-jdk             ──► loka-format                                     [optional zero-data JDK bridge]
  loka-collator               ──► loka-locale, loka-unicode-props, loka-data-spi  [optional UCA + tailorings]
  loka-data-cldr-modern       ──► loka-data-spi                                   [optional prepackaged modern CLDR]
  loka-data-cldr-full         ──► loka-data-spi                                   [optional prepackaged full CLDR]

Layer 1 — Unicode Text Engine (Zero CLDR Formatting Data):
  loka-unicode-props          ──► (java.base only)
  loka-unicode-bidi           ──► loka-unicode-props, loka-locale
  loka-unicode-segmenter      ──► loka-unicode-props
  loka-unicode-segmenter-sea  ──► loka-unicode-segmenter                          [optional Thai/Lao/Khmer/Myanmar]
  loka-unicode-normalizer     ──► loka-unicode-props                              [optional UAX #15]
  loka-unicode-case           ──► loka-unicode-props, loka-locale                 [optional Unicode casing/folding]
  loka-hyphenator             ──► loka-locale                                     [optional Liang hyphenation]

Layer 0 — Foundation:
  loka-locale                 ──► (java.base only)
  loka-region                 ──► loka-locale                                     [optional TZDB/GeoID/containment]
  loka-data-spi               ──► loka-locale                                     [minimal binary data provider SPI]

Internal (Unpublished):
  loka-datagen                ──► upstream UCD / CLDR / IANA compilers & conformance runners
```

### 3.2 Target Footprint Profiles (Compressed JAR Estimates)

| Consumer Profile | Modules Included | Estimated Footprint |
| :--- | :--- | :--- |
| **Oruto Text Layout Engine** | `loka-locale`, `loka-unicode-props`, `loka-unicode-bidi`, `loka-unicode-segmenter` (+ optional `-sea`, `loka-hyphenator`) | ~80–150 KB |
| **Oruto AOT i18n Runtime** | `loka-locale`, `loka-plurals`, `loka-format` (or `loka-format-jdk`) + build-time sliced `.loka` | ~40–80 KB |
| **HMCL Full Localization** | `loka-locale`, `loka-region`, `loka-displaynames`, `loka-plurals`, `loka-format`, `loka-message`, `loka-pseudo` + ~12-locale sliced `.loka` | ~150–250 KB |

---

## 4. Subsystem Design Overview

### 4.1 Foundation: `loka-locale` and `loka-region`
- **`java.util.Locale` + `Locales` + Complementary Types**:
  - Uses `java.util.Locale` directly as the universal locale carrier (immutable, thread-safe, BCP 47-capable since Java 7, and free of default `iw`/`ji`/`in` rewriting on Java 17+).
  - `Locales` provides strict BCP 47 parsing (`Locales.parse(String)` via `Locale.Builder`, rejecting silent truncation), canonicalization (immune to `-Djava.locale.useOldISOCodes=true` and ISO 639-3 aliases), `maximize(Locale)`, `minimize(Locale)`, `getScript(Locale)`, `getMacrolanguage(Locale)`, `getTextDirection(Locale)`, `getWritingMode(Locale)`, `toLanguageKey(Locale)` (distinguishing `Locale.ROOT` from `und-Hant`), and hierarchical comparison.
  - `Script` models ISO 15924 script codes (plus private-use scripts such as `Qabs`) as a lightweight value type shared with `loka-unicode-props`.
  - `LocalePreferences` extracts typed Unicode `-u-` extension preferences (`ca`, `nu`, `hc`, `co`, `kf`, `kn`, `rg`, `fw`, `ms`) on demand for `loka-format` and `loka-collator`.
  - Internal lookup and matching paths may pack subtags into compact integers/bytes behind the scenes without exposing a parallel public locale class.
- **Canonicalization & Likely Subtags**:
  - ISO 639-3 → 639-1 and deprecated tag canonicalization from CLDR `supplementalMetadata` and IANA Language Subtag Registry (`eng`→`en`, `zho`→`zh`, `iw`→`he`, `in`→`id`).
  - Standard CLDR `maximize()` (Add Likely Subtags) and `minimize()` (Remove Likely Subtags), augmented with IANA variant-prefix script inference (`zh-pinyin`→`Latn`, `ja-hepburn`→`Latn`).
  - IANA macrolanguage hierarchy (`cmn`/`yue`/`lzh` → `zh`, `nb`/`nn` → `no`, `arb` → `ar`, etc.) and hierarchical locale comparator.
- **Matching & Fallback**:
  - UTS #35 Enhanced Language Matching (`LocaleMatcher`) using CLDR language distance tables so script-sensitive fallbacks (`zh-HK`→`zh-Hant`, `mn-CN`→`mn-Mong`, `mn-MN`→`mn-Cyrl`, `lzh`→`zh-Hant`) work without ad-hoc special cases.
  - Configurable `LocaleFallback` strategies: `STANDARD` (CLDR `parentLocales`), `MACROLANGUAGE` (individual ↔ macrolanguage expansion), and `LEGACY_REGION_ALIASES` (injecting `zh-CN`/`zh-TW` compatibility candidates for external Java bundles).
- **Script & Writing System Metadata**:
  - `ScriptInfo` exposing default `TextDirection` (`LTR`, `RTL`) and `WritingMode` (`HORIZONTAL_TB`, `VERTICAL_LR`, `VERTICAL_RL`), with an explicit registration hook for private-use scripts (such as `Qabs` → `RTL`).
- **Resource & Service Utilities**:
  - `LocalizedText`: immutable plain string or locale-keyed map resolved against candidate locales/matchers.
  - `LocaleResourceBundleControl`: fixes `ResourceBundle.Control`'s default fallback to `Locale.getDefault()` and integrates Loka fallback chains.
  - `LocaleResourceLocator`: discovers localized resources on `Path` or `ClassLoader` (`base[_tag].ext`).
  - `LocaleServiceRegistry<T>`: reflection-free locale-matched service dispatch.
- **Region Detection (`loka-region`)**:
  - Compiled IANA TZDB (`zone1970.tab` + `backward` links) → ordered candidate ISO 3166-1 alpha-2 codes.
  - Pure-Java `WindowsGeoId` → ISO 3166-1 alpha-2 mapping table.
  - CLDR territory containment (`RegionContainment`, e.g., UN M.49 continent/subcontinent containment).
  - `SystemRegionDetector` combining `ZoneId.systemDefault()`, `Locale`, and an optional caller-supplied OS GeoID provider.

### 4.2 Unicode Engine: `loka-unicode-*`
- **Split-Domain Binary Codepoint Tries (`loka-unicode-props`)**:
  - Replaces Base64-in-Java-string storage with compact module-private binary resources (compressed natively by JAR DEFLATE, avoiding constant-pool inflation and double decompression).
  - Separates property domains into lazy-loaded tables (via initialization-on-demand holders) so unused tables cost zero RAM and zero startup I/O:
    - Core general category, ISO 15924 `Script`, `ScriptExtensions`, and common boolean flags.
    - Bidi properties (`BidiClass`, paired bracket type/partner, mirroring).
    - Segmentation properties (`GraphemeBreakClass`, `IndicConjunctBreak`, `LineBreakClass`, `WordBreakClass`, `SentenceBreakClass`, `ExtendedPictographic`).
    - Typography/layout properties (`EastAsianWidth`, `VerticalOrientation`, `JoiningType`, `EmojiPresentation`).
    - Sparse tables (`CanonicalCombiningClass`).
  - Lookup layout follows ICU4X `CodePointTrie` fast-mode principles: flat 2-stage O(1) lookup for BMP (`0x0000..0xFFFF`) and compact 3-stage or range lookup for supplementary planes.
- **`CodePointSet`**: Immutable coalesced interval set (`int[]`), O(log N) `contains`/`intersects`, set algebra (`union`, `intersection`, `difference`, `complement`), CSS `unicode-range` parser, and compact Unicode property set parsing.
- **Algorithms**:
  - **`loka-unicode-bidi`**: Full UAX #9 (`BidiResolver`, `BidiParagraph`, `BidiRun`, `BidiBaseDirection`, pure-LTR fast path, reusable paragraph levels for line re-wrapping, L1/L2 visual runs, isolates, N0 paired brackets) + `BidiIsolate` FSI/PDI helpers.
  - **`loka-unicode-segmenter`**: UAX #29 (`GraphemeBreaker` with streaming `State` and random access, `WordBreaker`, `SentenceBreaker`) + UAX #14 (`LineBreaker` with grapheme-safe wrapping, `BreakSink`, `LineBreakStyle`, and `ComplexLineBreakProvider` SPI). Optional `loka-unicode-segmenter-sea` supplies Thai/Lao/Khmer/Myanmar dictionaries/syllable rules.
  - **`loka-unicode-normalizer`** *(optional)*: UAX #15 (`NFC`, `NFD`, `NFKC`, `NFKD`, quick-check fast path, streaming `Appendable` output) at current Unicode 17.0+.
  - **`loka-unicode-case`** *(optional)*: Unicode Default Case Algorithms & locale-sensitive casing (`toLowerCase`, `toUpperCase`, `toTitleCase`, `foldCase`).
  - **`loka-hyphenator`** *(optional)*: `HyphenationProvider` SPI + compact array-trie `LiangHyphenator`.

### 4.3 Data Architecture: `loka-data-spi`
- Minimal reflection-free `LokaDataProvider` SPI keyed by `(DataMarker, Locale)` returning read-only `ByteBuffer` slices.
- Single-blob `.loka` binary container format: deterministic header + sorted lookup index + compact big-endian/little-endian payloads, loaded once from classpath or filesystem.
- `CompositeDataProvider` layers custom application overrides (such as custom locale display names) over base CLDR packs.
- Supports three deployment modes:
  1. **Build-time sliced `.loka` pack** (via `loka-gradle-plugin` — smallest footprint).
  2. **Prepackaged Maven data artifacts** (`loka-data-cldr-modern`, `loka-data-cldr-full`, discovered via `ServiceLoader`).
  3. **Zero-data JDK bridge** (`loka-format-jdk`) where basic host-JDK formatting suffices.

### 4.4 CLDR Grammar, Display Names, Formatting & Collation
- **`loka-plurals`**:
  - CLDR cardinal, ordinal, and plural-range rules compiled directly into static Java `switch` tables (no runtime rule parser).
  - Complete `PluralOperands` (`n, i, v, w, f, t, c/e`) supporting `long`, `BigDecimal`, and formatted fixed-precision decimals without unnecessary allocations.
- **`loka-displaynames`**:
  - Localized names for languages, scripts, regions, dialects, currencies, calendars, and time zones.
  - Configurable `DialectHandling` (`STANDARD_NAMES` vs `DIALECT_NAMES`), macrolanguage-aware sub-label formatting, and override tables.
- **`loka-format`**:
  - Immutable, fluent, thread-safe formatters with `String format(...)` and `void formatTo(Appendable, ...)`:
    - `NumberFormatter` (grouping, precision, significant digits, rounding, percent, ISO 4217 currency, compact notation, numbering systems).
    - `UnitFormatter` (CLDR units including IEC/SI data sizes `B`/`KiB`/`MiB`/`GiB` and transfer speeds `KiB/s`, plural-aware).
    - `DateTimeFormatter` (`java.time`-native with CLDR semantic skeletons, styles, and date/time intervals).
    - `ListFormatter` (`AND`, `OR`, `UNIT` in `WIDE`/`SHORT`/`NARROW`).
    - `RelativeTimeFormatter` (numeric & auto forms such as "yesterday" / "in 3 minutes").
- **`loka-collator`** *(optional)*:
  - UCA + CLDR tailorings (e.g., Chinese Pinyin/Stroke, Japanese Kana), configurable strength, case-first, and numeric collation (`"file2" < "file10"`).

### 4.5 Message Framework, Pseudo-Locales & Gradle Tooling
- **Unified Message IR (`loka-message`)**:
  - `Literal`, `Placeholder` (typed variable, formatter, options, bidi isolation), `Select` (single/multi-selector exact, cardinal/ordinal plural, string/enum), and `TermRef` (Fluent terms & attributes).
  - Pluggable frontends: **Unicode MessageFormat 2 (`.mf2`)**, **Mozilla Fluent (`.ftl`)**, and a **legacy `.properties` migration adapter** (supporting `printf`/positional placeholders for incremental HMCL adoption).
  - Custom formatter/function registry for domain-specific formatting (e.g., version formatting, hardware models) without reflection.
- **Dual Execution Modes**:
  - **AOT Typed Java Codegen (`loka-compiler`)**: Compiles catalogs at build time into strongly-typed, zero-reflection Java 17 bundle classes with compile-time key/parameter/type validation and zero runtime parsing.
  - **Runtime Dynamic Catalog (`loka-message`)**: Loads compiled compact binary `.lokamsg` packs or runtime source overlays (supporting dynamic keys, external mods/plugins, and live hot-swapping).
- **AST-Aware Pseudo-Localization (`loka-pseudo`)**:
  - Built-in transforms for `en-Qabs` (upside-down), `en-XA` (accented + length expansion for UI overflow QA), and `ar-XB` (pseudo-Bidi for layout mirroring QA), operating on parsed message ASTs so placeholders, format specifiers, and inline tags remain intact.
- **Gradle Plugin (`org.glavo.loka`)**:
  - Configuration-cache compatible, `@CacheableTask` tasks:
    - `compileLokaMessages` (AOT Java codegen or binary `.lokamsg` compilation)
    - `sliceLokaCldrData` (build-time CLDR data slicing with override support)
    - `generateLokaPseudoLocale` (build-time pseudo-locale bundle generation)
    - `checkLokaTranslations` (missing/orphan keys, parameter/type drift, pluggable terminology/punctuation/bidi lint rules)
    - `syncLokaTranslations` (format- and comment-preserving key synchronization against a reference catalog)
    - `generateLokaLocaleManifest` (discovers bundled locales and emits a manifest)

---

## 5. Upstream Data Pipeline & Conformance Verification

The unpublished internal `loka-datagen` module generates all checked-in binary tables and compiled rule tables deterministically from pinned upstream snapshots (version + SHA-256 verified):
- **Unicode UCD** (`17.0.0`+)
- **Unicode CLDR JSON** (`48.0.0`+)
- **IANA Language Subtag Registry**
- **IANA TZDB** (`zone1970.tab` + `backward`)

Testing relies on two verification layers (both strictly test-only, adding zero runtime dependencies):
1. **Official Conformance Suites**: `BidiTest.txt`, `BidiCharacterTest.txt`, `GraphemeBreakTest.txt`, `WordBreakTest.txt`, `SentenceBreakTest.txt`, `LineBreakTest.txt`, `NormalizationTest.txt`, `CaseFolding.txt`, `SpecialCasing.txt`, and CLDR test vectors.
2. **ICU4J Oracle Differential Testing**: `testImplementation` dependency on ICU4J used to cross-check Loka's outputs across thousands of locales and randomized inputs, ensuring deliberate and documented parity/divergences.

---

## 6. Engineering & Code Style Conventions

These conventions apply to all modules in this repository:

- **Java & Build**:
  - Target Java 17 (`--release 17`) with the Gradle 9 wrapper (`gradle-9.9.4`).
  - Every published module must declare a JPMS descriptor in `module-info.java`.
  - Use **LF** line endings for all text files (except `.bat`). Write all code, comments, documentation, and commit messages in English.
  - Run `./gradlew check --configuration-cache` before submitting changes.
- **Nullability & Immutability**:
  - Annotate every class and package with JetBrains `@NotNullByDefault`.
  - Explicitly annotate every nullable type use with `@Nullable` (fields, parameters, return types, locals, array components, and generic type arguments). Nullability must never be implicit.
  - Annotate immutable arrays and collections with `@Unmodifiable` (using type-use array syntax such as `String @Unmodifiable []`), and read-only views backed by mutable state with `@UnmodifiableView`.
- **Documentation**:
  - Document every class, field, and method using `///` Markdown-style Javadoc comments describing observable behavior, constraints, and side effects accurately and concisely.
  - Add concise inline comments inside complex algorithms (bit-packed tries, UAX state machines, CLDR matching) where invariants are non-obvious.
- **Architecture Guardrails**:
  - Core runtime modules require only `java.base` (plus `requires static org.jetbrains.annotations`).
  - Zero `java.desktop`, zero runtime reflection, and zero native FFM/JNA bindings in core modules.

---

## 7. Phased Roadmap

1. **Phase 1 — Core Locale, Region, Plurals & Unicode Text Stack**
   - Deliver `loka-locale`, `loka-region`, `loka-plurals`, `loka-unicode-props`, `loka-unicode-bidi`, `loka-unicode-segmenter` (+ `-sea`), and `loka-datagen` UCD/IANA pipelines.
   - **Adoption Milestone**: Replaces `oruto-text/unicode`, `oruto-i18n` runtime (`PluralRules`, `LocaleMatcher`, `BidiIsolate`), and HMCL `LocaleUtils`, `LocalizedText`, `TextDirection`, `DefaultResourceBundleControl`, `RegionUtils`.
2. **Phase 2 — Data Slicing, Display Names, Message Framework & Gradle Plugin**
   - Deliver `loka-data-spi`, `loka-displaynames`, `loka-message`, `loka-pseudo`, `loka-compiler`, and `loka-gradle-plugin`.
   - **Adoption Milestone**: Replaces `oruto-i18n/compiler` + `GenerateI18nTask`, and HMCL `SupportedLocale` + `buildSrc/l10n` (`CreateLocaleNamesResourceBundle`, `CreateLanguageList`, `CheckTranslations`, `SyncTranslations`, `UpsideDownTranslate`).
3. **Phase 3 — CLDR Formatting Suite & Extended Unicode Algorithms**
   - Deliver `loka-format` (`NumberFormatter`, `UnitFormatter`, `DateTimeFormatter`, `ListFormatter`, `RelativeTimeFormatter`), `loka-format-jdk`, `loka-unicode-normalizer`, `loka-unicode-case`, and `loka-hyphenator`.
   - **Adoption Milestone**: Replaces `LocaleFormatter`, `DataSizeUnit`, manual HMCL date/speed patterns, `LiangHyphenator`, and JDK 17's outdated Unicode 13.0 `Normalizer`.
4. **Phase 4 — Collation & Prepackaged CLDR Ecosystem Packs**
   - Deliver `loka-collator`, `loka-data-cldr-modern`, `loka-data-cldr-full`, and optional serialization adapters if needed.

---

## 8. Design Decisions

### 8.1 Resolved Decisions
1. **Primary Locale Type**: **`java.util.Locale`** is the sole first-class public locale type across Loka (no `ULocale`/`LocaleId` wrapper), paired with `Locales`, `Script`, and `LocalePreferences`.
2. **Code Style & Documentation Conventions**: Follow JetBrains `@NotNullByDefault`/`@Nullable`/`@Unmodifiable`, `///` Markdown Javadoc, strict `module-info.java`, LF line endings, English code/docs/commits, and Gradle 9 Configuration Cache (Section 6).

### 8.2 Open Decisions (Pending Refinement)
1. **Formatting Engine Strategy in Phases 1–2**:
   - Whether `loka-format` starts with a zero-data thread-safe JDK bridge behind the final API while pure-CLDR data formatting lands in Phase 3, or implements pure-CLDR formatting from the outset to avoid `jdk.localedata` coupling immediately.
2. **Message Frontend Priority**:
   - Whether Phase 2 ships **MF2 + Fluent + `.properties`** together (enabling immediate HMCL migration alongside Oruto), or prioritizes MF2 + Fluent first and adds `.properties` compatibility afterward.
3. **Module Granularity & Packaging**:
   - Confirm exact artifact/module granularity (e.g., whether `loka-unicode-bidi` and `loka-unicode-segmenter` stay separate modules or combine into `loka-unicode-text`, and whether `loka-region` stays separate from `loka-locale`).
4. **`.loka` Binary Container Specification**:
   - Exact binary schema, versioning, endianness, alignment, and `DataMarker` registry layout for `loka-data-spi` and `loka-unicode-props`.
