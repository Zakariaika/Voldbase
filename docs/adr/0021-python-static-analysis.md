# 0021 — Python parsing, analysis schema evolution and migration integrity (analysis and storage schema versions deferred to a unified decision)

- Status: Proposed
- Date: 2026-11-23
- Builds on: [0005](0005-execution-isolation.md), [0006](0006-evidence-integrity.md),
  [0007](0007-dependency-policy.md), [0009](0009-local-storage-format.md),
  [0016](0016-static-analysis-boundary.md), [0017](0017-architecture-intelligence.md)
- Amends: [0016](0016-static-analysis-boundary.md): its "Tree-sitter" rejection applies
  to the JavaScript/TypeScript phase only; a second front end is added behind a
  `SourceFrontEnd` seam defined by this ADR (**not present on `main` yet**); and its
  statement that `typescript` is "the single,
  explicitly justified exception" to ADR-0007's zero-runtime-dependency rule is scoped
  to the Phase 2A TypeScript parser. This ADR introduces a second, independently
  justified runtime dependency, so that sentence can no longer be read as "only one
  runtime dependency ever".
- Dependency governance: satisfies [ADR-0007](0007-dependency-policy.md) decision 2 —
  the dependency's purpose, why the standard library is insufficient, its licence, its
  maintenance status and its removal path are recorded in decision 2. No runtime
  dependency is added to `src/domain` (ADR-0007 decision 1).

## Context

VOLDBASE is a platform for researching, studying, experimenting with and verifying
software and AI projects: it imports a project, pins and describes its revision,
helps design reproducible experiments, and records what happened when (and if) they
ran. Static analysis is one capability inside that direction — Phase 2A covers
JavaScript and TypeScript through the TypeScript compiler API (ADR-0016). Python is
the largest remaining language in the projects VOLDBASE is built for, and it is not
reachable through that parser. Adding it widens what the platform can observe; it
does not change what the platform is.

Three things make this expensive to reverse, and therefore an ADR:

1. **A second parser runtime.** ADR-0007 requires an ADR for every new runtime
   dependency, and a Python grammar is a parser we would then own the packaging of.
2. **A recorded-format change.** Analyses are content-addressed records on disk
   (ADR-0009, ADR-0016). Recording Python files requires new domain vocabulary, and
   the `schemaVersion` field is *inside* the hashed content, so when a new version is
   assigned an existing record cannot keep its digest as the digest of a record at
   that version, and a migration of existing records is forced.
3. **A migration that must not damage evidence.** Existing v1 records are the
   product's evidence. A migration that recomputes a digest before proving the
   original is intact would launder a modified record into a "valid" one, and the
   current read path has exactly that shape.

The recorded-format change in item 2 requires a versioning determination, and this ADR
does not make one. `ANALYSIS_SCHEMA_VERSION` (the meaning of one analysis record) and
`ANALYSES_STORAGE_SCHEMA_VERSION` (the envelope document) are **independent version
dimensions**: this ADR does not assume they advance together, and it does not assume a
compatibility pair must be `(next, next)`. Both numbers are deferred to a unified
schema-evolution decision that covers every recorded format — including the Python
vocabulary in item 2, the Workspace Resolution values `resolved-workspace` and its
`resolvedPath` invariants, and any other approved change to persisted analysis records
or storage compatibility. Until that decision is accepted and implemented, this ADR
allocates no version, claims no migration path and is not implemented. The
version-specific vocabulary, envelope and migration material below is a set of
conditional requirements on that decision, not an allocation. Naming Workspace
Resolution here records that dependency only; it does not implement it, change its
design or authorize implementation. If that decision assigns no new version, v1
remains the only recorded format, the migration material below does not apply, and the
Python values this ADR proposes stay unrecorded.

What the investigation established (Steps 3R–3R.3, all read-only, no code changed),
and what the current `main` baseline actually contains:

- The current read path (`analysis-storage-schema.ts`) rebuilds every entry through
  `createAnalysisSnapshot` and only then compares the digest. `summary` is derived by
  `summarizeAnalysis()` and is not part of `StoredAnalysis`; an injected `summary` key
  is ignored and dropped on write. So there is no summary-integrity vulnerability to
  fix, only a derived value to keep deriving.
- `ANALYSIS_SCHEMA_VERSION` (domain content) and `ANALYSES_STORAGE_SCHEMA_VERSION`
  (document envelope) are both `1`; `schemaVersion` participates in the digest.
- A stored entry whose `schemaVersion` is unknown to the build currently surfaces as
  `analysis_corrupted`, because `storedToAnalysis` rewrites every `DomainError` from
  the domain constructor. That is a false diagnostic, not a corruption.
- `AnalysisSettings` counters (`maxFiles`, `maxTotalBytes`, `maxFileBytes`,
  `maxSourceFiles`) are copied into the digest without validation: a forged record
  with `maxFiles: "lots"` and `maxTotalBytes: -1` plus a recomputed digest is
  accepted. Digest recomputation is an unkeyed SHA-256, so this is reachable by
  anyone who edits the file.
- The JSON repository loads entries into a `Map` keyed by `analysisId`, so a document
  with two entries for one id silently keeps the last one.
- No Python implementation artifact exists on `main`: there is no `python-imports.ts`,
  no `tests/python-imports.test.ts` and no Python resolver, extractor or parser adapter,
  so nothing in this ADR was verified against Python code. The resolver described here —
  its outcome vocabulary (`resolved`, `unresolved`, `external`, `unknown-root`,
  `outside-root`, `ambiguous`) and its deliberately distinct relationship to the
  domain's `ImportEdge.resolution` vocabulary (`resolved-relative`,
  `unresolved-relative`, `external`, `outside-root`) — is a requirement of this ADR and
  future work, not an existing, tested module.
- `web-tree-sitter@0.27.2` (MIT, ESM, no `engines` field) plus a vendored
  `tree-sitter-python` grammar at ABI 15 parses Python in WASM. The probe ran on
  **Node 26.13.1 only**; Node 22.18.0 was never exercised.

The work is therefore staged: the parser, its grammar asset, the encoding subset and
the domain mapping are decided here as design only; the schema-version allocation and
the migration are conditional requirements in decision 5; and `.py` activation is a
separate, later review that the roadmap's Python stage must permit first (decision 1).

## Decision

### 1. Python extends the analysis architecture; it does not replace it

VOLDBASE remains the platform ADR-0001 describes — a local-first product for
researching, studying, experimenting with and verifying software and AI projects —
with its closed verdict taxonomy (`PASS`, `FAIL`, `INCONCLUSIVE`, `NOT_TESTED`,
`BLOCKED`) unchanged and its static phase still reading code without running it
(ADR-0005). A static reader is one capability of that platform, not its identity:
Python support widens what VOLDBASE can observe, and does not turn VOLDBASE into a
linter or replace any other capability.

Python is designed as a **second front end** behind a `SourceFrontEnd` seam. That seam
is specified by this ADR and is **not present on `main`**: the current pipeline exposes
the `ProjectAnalyzer` port (`src/application/ports.ts`), implemented by
`TypeScriptStaticAnalyzer` (`src/infrastructure/fs/typescript-analyzer.ts`), and there
is no `SourceFrontEnd` module and no `analysis-runner.ts` file. The front end
contributes only which extensions it owns and how verified text becomes declarations,
import edges and findings. It does not walk the tree, select files, enforce limits, read
from the filesystem, build a result, or choose a schema version — those must stay in
one shared analyzer path, exactly once, for every language; that shared path is future
work, not an existing named module. A Python analysis is the same `AnalysisSnapshot`,
stored in the same append-only document, projected by the same architecture layer.
"Append-only" is a product rule, not a description of a file any code may rewrite:
analyses are appended and are not edited in place. The conditional migration in
decision 5 is an append too: it holds a derived representation beside the untouched
original record and never rewrites, re-digests or removes that original. The document
is still serialised as a whole on save — that is ADR-0009's atomic write mechanism, a
file-write detail, not permission to change an existing record.

**The parser never executes project code.** A tree-sitter parse builds a syntax tree
from bytes; it does not import, evaluate, compile to bytecode or spawn an
interpreter. There is no Python runtime dependency, no `sys.path` inspection, no
`pip`, no `site-packages` lookup and no network. The resolver that classifies imports
is a pure function over the path list the shared analyzer path has already verified.

**This ADR authorizes no implementation.** It records design decisions only. It does
not authorize, schedule or permit any of the following to land: the `web-tree-sitter`
runtime dependency, the vendored grammar assets, the Python extractor or parser
adapter, the frozen validator module, the storage migration, or any related
implementation change. Those changes must not land before the product roadmap's Python
stage (README, stage 8) permits them; at the time of writing that stage is **Deferred**
and **Documented only**. The four activation gates below are additional requirements on
top of that sequencing, not a substitute for it and not an authorization to skip it.
The agreed MVP deferral is unchanged: nothing here activates Python analysis, and the
MVP remains JavaScript/TypeScript-only.

**`.py` activation stays deferred.** Nothing in this ADR turns Python on. Activation
requires, each reviewed on its own:

1. the parser adapter (pinned runtime, vendored grammar, ABI assertion, integrity
   check, cancellation budget);
2. the extractor (declarations, imports, findings) with its tests;
3. the domain mapping (decision 8) and, **if** the unified schema-evolution decision
   assigns one, the schema migration it assigns (decision 5); with no assigned version
   this gate cannot be satisfied and activation cannot proceed;
4. integration review: limits, encoding behaviour, error precedence and the
   regression tests in the testing section below, plus Node 22.18.0 verification
   (decision 2).

Until all four are complete, `.js/.jsx/.mjs/.cjs/.ts/.tsx/.mts/.cts` remain the only
extensions the analyzer owns, and a project of only `.py` files still fails with
`analysis_unsupported_source`.

### 2. Parser runtime and grammar

**Decision: `web-tree-sitter@0.27.2` as a runtime dependency, with the Python grammar
vendored as a WASM asset — `tree-sitter-python` is not an npm runtime dependency.**

Evidence (measured, Steps 3R–3R.2):

| Item | Value |
| --- | --- |
| Runtime package | `web-tree-sitter@0.27.2`, MIT, ESM (`type: module`, also CJS), **no `engines` field**, published from Node 24.22.2 |
| Runtime WASM | `tree-sitter.wasm`, 210,688 bytes, SHA-256 `488beeff7adb7fd7e21e97cc29a43dc6d031977755eda892d6d96c7f456cfdec` |
| Grammar package | `tree-sitter-python@0.25.0`, MIT |
| Grammar WASM | 457,883 bytes, SHA-256 `16108b50df4ee9a30168794252ab55e7c93bfc5765d7fa0aa3e335752c515f47` |
| Grammar ABI | `abi` 15; `LANGUAGE_VERSION` 15; minimum compatible 13; 274 node types |
| Observed on Node 26.13.1 | `Parser.init` ≈ 10 ms; grammar loads as `python`; ABI 13–15 accepted; 1.69 M chars / 40 k lines → 16,404 progress callbacks |

Why vendoring the grammar and not installing it:

- `tree-sitter-python` is a native addon package: it declares `node-addon-api` and
  `node-gyp-build` and has an install-script path. Adding it as a runtime dependency
  would make VOLDBASE's install depend on a compiler toolchain for a file we only
  need as bytes.
- The grammar is generated, immutable and small. A checked-in asset is reviewable,
  hashable and loadable offline; a dependency is neither pinned to a digest nor
  inspectable in review.
- The runtime stays a normal dependency because it is JavaScript that loads and
  drives the WASM; reimplementing its binding would be a much larger surface.

Packaging rules for the asset (`vendor/tree-sitter-python/`):

- the WASM file, the upstream `LICENSE`, and a `PROVENANCE.md` recording the upstream
  repository, tag (`v0.25.0`), the `tree-sitter` CLI/ABI used to generate it, the
  generating command, the source commit and the file's SHA-256;
- the asset is shipped in the package (`files` must list the vendor directory, which
  today contains only `bin/`, `dist/`, `README.md`, `LICENSE`, `NOTICE`,
  `TRADEMARKS.md` and `CONTRIBUTING.md`) and loaded by path resolved from the package
  root, not from `dist/`; never fetched at run time, so no CDN, no network and no
  install-time build;
- before `Parser.Language.load`, the loader hashes the bytes and refuses to proceed
  unless they match the pinned SHA-256 — an offline integrity check, reported as
  `analysis_parser_failure`, never as a finding about the project;
- the loaded language reports ABI 15 and `Parser.Language` accepts it; the adapter
  asserts both the ABI range (13–15) and the language name, so a substituted asset
  fails loudly instead of mis-parsing;
- the runtime's own `tree-sitter.wasm` is located explicitly (`Parser.init({ locateFile })`)
  from the installed package and hashed the same way.

**Dependency governance (ADR-0007 decision 2).** This is the product's **second**
runtime dependency, independent of the `typescript` parser exception recorded in
ADR-0016, which this ADR scopes to the Phase 2A TypeScript parser. Under ADR-0007
decision 2:

- **What it does and why the standard library is insufficient.** It is the JavaScript
  host that loads and drives a compiled grammar WASM and exposes the syntax tree.
  `node:*` provides no parser, no WASM-hosted grammar and no tree API; writing one
  would be a larger, less reviewable surface than the generated grammar plus the
  existing binding.
- **Where it lives.** It is an analyzer-adapter dependency, not a domain dependency:
  `src/domain` keeps zero runtime dependencies (ADR-0007 decision 1), and the planned
  `SourceFrontEnd` boundary is the only seam this ADR adds.
- **Licence.** MIT for the runtime (`web-tree-sitter@0.27.2`) and for the vendored
  grammar (`tree-sitter-python@0.25.0`), as recorded in the evidence table above.
- **Maintenance status, with its evidence and its limits.** Observed on 2026-11-29
  from the npm registry and the upstream repository: `0.27.2` is the package's `latest`
  dist-tag and was published on 2026-11-07; the package has 74 published versions since
  2019-05-07 and declares no runtime dependencies; it is maintained from
  `tree-sitter/tree-sitter` (`lib/binding_web`) by eight npm maintainers; that
  repository is not archived, reports MIT, and its latest release is `v0.27.2`
  (2026-11-07). Those are release-activity facts, **not** a support commitment: this
  ADR has not verified a security-response policy, a deprecation policy, long-term
  release cadence or the project's bus factor, and it does not claim the dependency is
  "actively maintained" beyond that evidence. The pinned version is what the design
  depends on, not the upstream's future.
- **Removal or replacement path.** The parser binding is confined to the adapter behind
  the `SourceFrontEnd` boundary (once introduced); the resolver, extractor, domain
  mapping, schema and repository are VOLDBASE's own code. If the dependency is
  abandoned or becomes unacceptable: (1) pin the last reviewed version, or vendor its
  driver and WASM bytes, under the existing hash checks; (2) replace the adapter with
  another WASM tree-sitter binding,
  or with a parser that produces the same front-end output, without changing the
  `SourceFrontEnd` contract, the domain vocabulary or the stored format; (3) if no
  replacement is viable, deactivate the Python front end by removing its extensions,
  so `.py` files return to `analysis_unsupported_source` while existing records stay
  readable under their recorded schema. The stored analysis format does not depend on
  this package's identity; only `analyzerVersion` records which parser generation
  produced a record.

**Node compatibility is not proven.** The only runtime in which the parser, the ABI
acceptance and the cancellation behaviour were observed is Node 26.13.1. The project
supports `>=22.18.0` (`package.json`), and CI's `22.x` entry floats to the newest 22
release, so 22.18.0 itself is never exercised. Before activation:

- add a CI job pinned to **Node 22.18.0 exactly** (not `22.x`) that runs the parser
  probe and the analysis tests;
- treat `web-tree-sitter`'s missing `engines` field as "unconstrained and therefore
  unverified", not as support;
- record the resulting matrix in the analyzer version's release notes.

### 3. Cancellation and resource limits

**Verified behaviour (Node 26.13.1):**

- The progress callback is passed as `parse(text, undefined, { progressCallback })`,
  not as the second positional argument (that slot is `oldTree`). It is invoked
  periodically while a parse is in progress; the parse stops only when it returns the
  **literal boolean `true`**, after which `parse` returns `null`. Returning
  `undefined`, `false` or a non-empty string such as `'stop'` does not cancel. A
  numeric `1` was observed to cancel, but that is an implementation accident, not a
  contract; the front end returns `true` or `false` and nothing else.
- **The callback is not guaranteed to run.** For a 12-character file no progress
  callback was invoked and `parse` returned a tree; the same callback on a
  937,780-character file was invoked once, and returning `true` there produced `null`.
  A callback-count budget can therefore only cancel a parse long enough to report
  progress.
- A cancelled parser must be `reset()` before reuse. Verified on Node 26.13.1: after a
  cancelled 937,780-character parse, parsing `x = 1\ny = 2\n` **without** `reset()`
  returned a tree carrying 51 nodes — duplicated structure for an 11-node input,
  including a stale `binary_operator` subtree — while the same parse after `reset()`
  returned exactly the 11-node tree a fresh parser produces. The abort leaves state
  behind; `reset()` is not optional.
- `parse` also returns `null` when no language has been assigned. That is a
  configuration error, not cancellation: initialization and `setLanguage` run once per
  run before any file, and their failure aborts the run (decision 10.3).
- `currentOffset` is a **UTF-16LE byte offset** into the source, not a character
  index and not a fraction: for a 1.69 M-character source the maximum observed value
  was `3,373,330 = 2 × (length − 1)`. Any progress fraction is
  `(currentOffset / 2) / text.length`.
- Cancellation is **cooperative**. Nothing interrupts a running parse from outside
  the callback: there is no thread, no `AbortSignal`, no worker and no memory guard.
  A parse with no progress callbacks cannot be stopped, and a callback that never
  returns `true` runs to completion.

**Proposed limits (not implemented; values are proposals to be measured):**

- a **deterministic step budget** per file — cancel after a fixed number of progress
  callbacks (initial proposal: 250,000 for one file) and report
  `analysis_limit_exceeded` naming the file and the budget. A step budget is chosen
  over a wall-clock deadline because it does not depend directly on machine speed.
  That is **not** a universal determinism guarantee: callback counts depend on the
  pinned runtime and grammar versions, and an identical input can produce different
  counts across versions. The snapshot digest makes analysis *records* reproducible;
  it says nothing about how the parser executes. Determinism must be established for
  the pinned runtime and grammar with a fixed input before a value is relied on.
  **250,000 is provisional**: it is not a measured safe limit and not a timeout. Before a
  production value is chosen the following are required: (a) callback counts and
  parse wall time per budget on a corpus that includes adversarial input, measured on
  the minimum supported Node version; (b) peak memory per budget on the same corpus;
  (c) a latency target agreed for one analysis run; (d) tests proving the budget is
  reached deterministically for a fixed input, that the error is
  `analysis_limit_exceeded`, and that `reset()` makes the next parse independent
  (D20). Cancellation is never reported as `VB001`; that finding exists only for a
  returned tree (decision 10).
- the existing input bounds apply unchanged before the parser is called:
  `maxSourceFiles` 5,000, `maxFileBytes` 8 MiB, `maxFiles` 20,000,
  `maxTotalBytes` 256 MiB (`DEFAULT_ANALYSIS_LIMITS`). They bound *input*; they do not
  bound parser CPU or memory.
- if measurement later justifies a wall-clock ceiling, it is a safety valve recorded
  as such, and its nondeterminism is documented rather than hidden.

**What this ADR does not claim:** no hard CPU bound, no memory bound, no process
isolation and no timeout guarantee. The parser is a library call in the same process;
worst-case time and memory for adversarial input are not bounded by anything decided
here, and the honest statement is that analysis of a hostile file can be slow.

### 4. Python source encoding (PEP 263 subset)

The shared analyzer path keeps its current behaviour for every language: a file with a
source extension that contains a NUL byte fails with `analysis_unsupported_source`,
and it decodes bytes as UTF-8 (`decodeSource`). **Neither is changed here**,
and TypeScript behaviour is untouched.

Because a PEP 263 source may be neither UTF-8 nor NUL-free-in-the-UTF-8-sense, the
Python front end re-decodes from `SourceEntry.bytes` and treats `SourceEntry.text` as
a UTF-8 view it does not use. The decoding rule is a bounded subset of PEP 263,
verified against CPython 3.12.3's `tokenize.detect_encoding`:

- **Cookie pattern:** `^[ \t\f]*#.*?coding[:=][ \t]*([-_.a-zA-Z0-9]+)`, matched
  against the raw bytes of a physical line. `coding` is lowercase — `# CODING:` is not
  a cookie. The name may be preceded by `-*-` or embedded in a vim modeline
  (`# vim: set fileencoding=…`) because the pattern only requires `coding[:=]` later
  in the comment. A mention inside a string literal is not a cookie, because the line
  must start with optional whitespace and `#`.
- **Position:** the cookie is read from physical line 1, or from physical line 2 only
  when line 1 is blank or a comment (`^[ \t\f]*(?:[#\r\n]|$)`). A cookie on line 2
  after a line of code is ignored, and that is what CPython does (verified).
- **Default:** UTF-8. **UTF-8 BOM:** stripped and recorded as `utf-8-sig`. A BOM with
  a conflicting non-UTF-8 cookie is contradictory; CPython raises
  `SyntaxError: encoding problem: utf-8`. VOLDBASE treats that pair as an
  unsupported-encoding file (rule `VB006`, no extraction) instead of guessing which
  half is right, and never calls the source invalid.
- **Supported declared encodings (bounded allowlist):** `utf-8`, `utf8`,
  `utf-8-sig`/`utf8-sig`, `ascii`/`us-ascii`, `latin-1`/`iso-8859-1`/`iso8859-1`, and
  `cp1252`/`windows-1252`, each only when the decoder used is byte-exact for it.
  Everything else (`cp1251`, `shift_jis`, `big5`, …) is **not** supported.
- **Unsupported or contradictory declared encoding:** the file is **not decoded on a
  guess and not extracted from**. It yields a file-level conditional diagnostic
  (`VB006`, see decision 8) and **no declarations and no import edges**, so no
  confirmed dependency can come from source we could not read as declared.
  Byte-offset preservation is a different property from semantic decoding: even a
  byte-exact fallback decoding (for example ISO-8859-1, which maps one byte to one
  UTF-16 code unit) would keep line and column offsets usable while still
  misrepresenting non-ASCII identifiers and string contents, and a syntactically
  plausible tree over that text would not be evidence about the original source. No
  such tree is produced or interpreted.
- **Remaining representation gap, stated rather than hidden:** no version decided
  here has a per-file "not analysed" status. A file refused for encoding is still
  recorded (path, size, digest) with empty declaration and import lists plus its
  `VB006` finding. The finding is the statement that the file was not read; no
  consumer may interpret the empty lists as "this module has no declarations or
  imports". A per-file status is a later schema decision (see Open questions).
- **UTF-16 / UTF-32 are binary for this path,** not "another unsupported PEP 263
  codec". The shared analyzer path's NUL check runs first: UTF-16/32 text containing any code
  point in `U+0000–U+00FF` carries NUL bytes and is already refused with
  `analysis_unsupported_source`. The Python decoder additionally sniffs the UTF-16/32
  BOMs (`FF FE`, `FE FF`, `00 00 FE FF`, `FF FE 00 00`), but this is **defense in
  depth, not an independently verified path**: it is reachable only for byte sequences
  containing no NUL bytes (pure non-ASCII UTF-16/32, or a lone BOM), and that case was
  not exercised in the probe. The analyzer path's NUL rule is unchanged; an ASCII file that
  merely *declares* `# coding: utf-16` is contradictory and falls under the
  unsupported-encoding rule above.

Codec details that still need implementation-time verification:

- WHATWG `TextDecoder` maps the label `iso-8859-1` (and `latin1`) to **windows-1252**,
  which differs from Python's `iso-8859-1` for bytes `0x80–0x9F`. This must be
  resolved before either name is implemented: `iso-8859-1` needs a true ISO-8859-1
  decoder (for example `Buffer.toString('latin1')`) and `cp1252` needs its own, because
  a single label lookup would silently alias two different codecs and mis-decode the
  same bytes under Python and VOLDBASE. Confirmed on Node 26.13.1:
  `new TextDecoder('iso-8859-1')` reports `windows-1252` and maps `0x80` to `€`, while
  `Buffer.from([0x80]).toString('latin1')` maps it to `U+0080`.
- CPython's cookie regex character class is `[-\w.]` over bytes; the pattern above is
  the ASCII-anchored equivalent. Whether non-ASCII bytes inside the comment before
  `coding` change matching must be tested, not assumed.
- Whether `unused-coding-cookie`/BOM-plus-cookie cases deserve their own diagnostic
  text is a wording question for implementation.

### 5. Analysis schema evolution and migration integrity (version numbers deferred)

**Version numbers are deferred.** This ADR does not assign a value to
`ANALYSIS_SCHEMA_VERSION` or to `ANALYSES_STORAGE_SCHEMA_VERSION`. Both numbers are
deferred to a single unified schema-evolution decision covering every recorded format,
not only analysis. Until that decision is accepted and implemented, this ADR allocates
no version and claims no migration path; the requirements below are what such a
decision must satisfy for Python, with the numbers left as placeholders.

**Two versions, two jobs.** `ANALYSIS_SCHEMA_VERSION` names the meaning of one
analysis record: which vocabularies and rules its fields obey. It is part of the
hashed content. `ANALYSES_STORAGE_SCHEMA_VERSION` names the envelope document
(`{ schemaVersion, analyses }`): which entry versions it may contain and how it is
laid out. It is not hashed. A Python vocabulary change alters the record vocabulary,
and accepting new entry versions alongside v1 is an envelope statement, but neither
statement makes the two numbers equal or ties them to a single move. They must stay
separate constants, because an envelope-only change (a new top-level field) may bump
only the storage version, while a record-only change leaves the envelope number to the
unified decision.

**Independent axes, not one number twice.** `ANALYSIS_SCHEMA_VERSION` and
`ANALYSES_STORAGE_SCHEMA_VERSION` are separate dimensions: this ADR assumes neither
that a new record version forces the same envelope version nor the reverse. The
**declared compatibility matrix** is where the two axes meet, and each pair it declares
carries both numbers explicitly alongside its validator, digest rules and migration
behaviour — so a declared pair whose two numbers differ is as valid as (v1, v1).
`(next, next)` is not an assumed default, and no pair is derived from arithmetic on the
other number.

**Scope of the unified decision.** That decision must account for every approved change
to the recorded format, not only Python's:

- Python analysis vocabulary additions: the domain values `unresolved-root` and
  `ambiguous` (decision 8), plus `python` as a language value.
- Workspace Resolution: the `resolved-workspace` resolution value and its
  `resolvedPath` invariants.
- Any other approved change that affects persisted analysis records or storage
  compatibility.
- The representation and lineage shape decision 5 requires for a derived analysis
  record. That is a recorded-format change like any other: the decision must assign it
  and the compatibility matrix must declare it, and it may not authorize rewriting or
  replacing an existing representation.
- Forward compatibility of representations with older readers: how an older build
distinguishes a valid newer representation (or a document carrying one) from
  corruption, and which mechanism (version-number increase, forward-compatibility
  signal, or both) it provides. ADR-0021 does not assume an envelope-version increase
  and does not invent a signal; the decision must satisfy the requirement stated in
  decision 6.

Recording Workspace Resolution in this scope records its dependency on the version
decision only. It does not implement Workspace Resolution, change its design, or treat
its earlier approval as authorization to implement it.

**What the unified decision must determine, and this ADR must not.** For each change in
scope that decision must record a versioning treatment and a compatibility declaration,
not leave them implied by a number, an adjacency or an equality. For the Python
vocabulary additions — the domain values `unresolved-root` and `ambiguous`, `python` as
a language value, and the resulting six-value import-resolution vocabulary (the existing
`resolved-relative`, `unresolved-relative`, `external` and `outside-root` plus those
two) — it must answer each of the following explicitly, with reasons:

- Whether the additions share **one** new analysis schema version, or whether they
  require **independent** versioning — for example `python` as a language widening and
  the two resolution values as a resolution widening treated as separate moves.
- Whether any part of the change requires **no version increment at all** — for example
  a value already present in the domain vocabulary but never produced by a v1 analyzer
  and never accepted by the frozen v1 rules, or a change the current envelope can carry
  unchanged.
- Whether adopting the additions changes what an existing `ANALYSIS_SCHEMA_VERSION`
  value means, because a value the number previously excluded becomes legal under it.
- Which (envelope, entry) **compatibility pairs** the move declares, which validators
  each declared pair requires, and therefore whether `ANALYSES_STORAGE_SCHEMA_VERSION`
  moves with the entry number, moves on its own, or stays where it is.

This ADR chooses none of those answers. Its only requirement here is procedural: the
unified decision must contain an explicit determination for each question and must
declare its compatibility pairs rather than deriving them from arithmetic. A record that
says "some version, to be decided" satisfies neither this ADR nor the matrix rule above
that an undeclared pair with no supported forward-compatibility evidence is
`analysis_corrupted`.

**What a new version must add (conditional).** Once a version is assigned, the record
vocabulary it defines must contain the `python` language value (already present in the
domain vocabulary since the Stage 1 widening, but never produced by a v1 analyzer and
not accepted by the frozen v1 rules) and six import-resolution values instead of four:
the existing `resolved-relative`, `unresolved-relative`, `external`, `outside-root`
plus `unresolved-root` and `ambiguous` (decision 8). Which versioning treatment
applies to each addition, and which schema versions carry those changes, is the
unified decision's to determine and record against the questions above.
Canonicalisation — key ordering, array ordering, which fields the digest covers — must
be **unchanged**: a new version changes which values are legal, not how bytes are
hashed.

**Frozen v1.** The v1 normaliser and v1 vocabularies are copied into a frozen module
(`IMPORT_RESOLUTIONS_V1`, `DECLARATION_KINDS_V1`, `ANALYSIS_LANGUAGES_V1`,
`ANALYSIS_SETTINGS_RULES_V1`, `normalizeAnalysisContentV1`) and are not edited again.
`ANALYSIS_LANGUAGES_V1` is `['javascript', 'typescript']`: a real v1 analyzer could
not produce `python`, so a v1 record containing it is corrupt, not "forward
compatible". Any later version's vocabularies are separate constants; v1 validation
must never be widened to accept a value the new version introduces, and the new
validation must not be used to verify a v1 record. The v1 canonicalisation is pinned
by a literal digest taken from that pre-freeze implementation and reproduced by the
frozen normaliser (D22); that pin is a mandatory regression requirement, not an open
question.

**Migration order (mandatory, once a version is assigned).** Every step is observable
and aborts on failure. Steps 1–4 are shared by both read paths; steps 5–9 run only for
a (v1, v1) entry, and step 10 only for an entry at the assigned version. The migration
is an **append, never an in-place rewrite**: the v1 entry it derives from is left
exactly as it is. The version numbers in these steps are placeholders; the order, the
verify-before-derive property and the append property are the requirement. If the
unified decision assigns no version, this procedure is inapplicable: there is no
assigned version, no pair beyond `(v1, v1)`, and reads behave as v1 reads do today.

1. Validate the storage envelope version. An envelope version this build does not
   support stops here with `storage_unsupported_schema`; no entry version, pair,
   validator or digest is inspected afterwards.
2. Look the (envelope, entry) pair up in the **declared compatibility matrix**. An
   entry version that is missing or not an integer stops here with
   `analysis_corrupted`. A pair that is absent from the matrix is classified by
   decision 6: if no supported mechanism (numeric version ordering beyond this build's
   known maximum, or a forward-compatibility signal this build already understands)
   identifies it as a newer valid representation, it stops here with
   `analysis_corrupted`; if one does, it stops here with
   `analysis_unsupported_schema`, before any structural or semantic validation,
   projection, partial read or digest processing. A declared pair continues to step 3,
   where validator availability is checked. Version equality is not the rule; the
   matrix is, and a declared pair's two numbers may differ.
3. Check that every validator the declared read path requires is available in this
   build, before any structural or semantic validation, digest work or migration
   begins. A (v1, v1) entry requires both the frozen v1 validator and the validator
   for the assigned version that validates the derived record; an entry at the
   assigned version requires that validator. If any validator the selected path needs
   is unavailable, stop here with
   `analysis_unsupported_schema`.
4. Branch on the declared pair. A (v1, v1) entry continues with steps 5–9; an entry at
   the assigned version continues with step 10. The other path's steps are skipped
   entirely, so an entry at the assigned version is never validated, re-derived or
   hashed as if it were v1, and a v1 entry is never hashed with the assigned version's
   rules.
5. **(v1, v1) Validate with frozen rules.** Apply the **frozen v1** structural and
   semantic validation to the entry and reconstruct the original v1 canonical content
   from it (same normaliser as the v1 build used, including the recomputed `summary`).
6. **(v1, v1) Verify the recorded v1 digest.** Recompute the **v1 digest** under the
   pair's declared digest rules and compare it with the recorded digest — before any
   data is changed. A mismatch is `analysis_corrupted`.
7. **(v1, v1) Derive a migrated representation without touching the original.**
   Transform a **copy** of the validated record into the assigned version
   (`schemaVersion` set to that number, its vocabulary). The stored v1 entry, its
   content and its digest are not modified. The derived representation keeps the
   **same `analysisId`**, so the analysis keeps its identity, and records its source
   representation explicitly (step 9). Nothing is written by the read.
8. **(v1, v1) Validate the derived representation independently.** Apply the assigned
   version's validation to the derived record and compute its digest under the assigned
   version's canonicalisation and digest rules. That digest is the derived
   representation's own current digest; the v1 digest is neither reused, recomputed nor
   compared against it.
9. **(v1, v1) Append the derived representation, or confirm it is already there.**
   Look the **representation key** up — `(analysisId, schemaVersion)` — and:

   - **absent:** append the derived entry beside the untouched v1 entry, and persist it
     with the document atomically on the next save (`#writeToDisk`: temporary file +
     rename under the existing exclusive lock).
   - **present with the same digest:** append nothing and write nothing. The append is
     idempotent by key, so reading the same document twice cannot duplicate a
     representation or accumulate a second one on each save.
   - **present with a different digest:** `analysis_corrupted`, naming the analysis id
     and the entry version, with nothing written. Neither representation is chosen over
     the other, replaced or silently dropped.

   Failure behaviour of the write itself is decision 9.
10. **(assigned entry version) Validate and verify.** Apply the **assigned entry
    version's** structural and semantic validation to the entry and recompute its
    digest under the declared pair's rules, comparing it with the record's **current**
    digest — never with a source representation's digest. An entry in this pair is not
    migrated, not transformed and not hashed twice; a mismatch is `analysis_corrupted`.
    If the entry declares a source representation, that source must be present in the
    same document and its own digest must verify against it; an unresolved or
    mismatched lineage is `analysis_corrupted` (see *Representation identity, linkage
    and provenance* below). A v1 entry never declares a source.

**The matrix decides compatibility; equality is not a substitute.** The only pair
declared today is (v1, v1); every further pair is declared when its envelope number,
its entry number, its validator, its digest rules and its migration behaviour are
decided and implemented, never in advance. The two numbers of a declared pair are
independent and may differ; `(next, next)` is not a default, and no pair is inferred
from the other number. A future mixed pair — a newer envelope with an older entry
version, or an older envelope with a newer entry version — is accepted only once it is
explicitly declared with its validator, its digest verification rules and its
migration behaviour, never because the two versions happen to be adjacent, one of them
matches the envelope, or both would carry the same number.

**Migration applies only if a version is assigned.** The migration steps above are
mandatory *once the unified decision assigns a version*. If that decision assigns no
new version, no migration exists: v1 remains the only recorded format, `(v1, v1)` is
the only declared pair, steps 3 and 7–10 are inapplicable, reads validate v1 records
exactly as the current build does, and the Python vocabulary additions cannot be
recorded. This ADR does not treat an assignment as having happened.

Under the proposed migration — conditional on that assignment — the v1 read path derives
the migrated representations in memory and they are appended only on the next save;
nothing is written by a read, and nothing already stored is changed. That derivation
and its cache semantics are the intended post-implementation behaviour (decision 9);
today the read path validates v1 records and derives nothing.

**Representation identity, linkage and provenance.** An analysis and its stored
representation are different things, and the migration keeps them apart:

- **The analysis identity is `analysisId`.** It is generated once per analysis run
  (`IdGenerator.next()` in `analyze-project-service.ts`) and is **not** part of the
  hashed content, so it survives a schema change unchanged. The migration never invents
  a new analysis, never assigns a second `analysisId`, and never makes a derived record
  look like a fresh run of the analyzer.
- **The representation identity is `(analysisId, schemaVersion)`.** No new id format is
  introduced: both fields already exist in `StoredAnalysis`, and `schemaVersion` is
  already hashed and already distinguishes a v1 record from a record at any other
  version. A document may hold more than one entry for one analysis only when each is
  at a *different* entry version. Two entries with the same representation key are a
  duplicate, not two representations (see the duplicate rule below).
- **A derived representation declares its source.** It carries an explicit lineage
  record naming the representation it was derived from and the digest that
  representation had when it was verified: its `analysisId`, its `schemaVersion` and
  the verified v1 digest. The shape and placement of that field — a field inside the
  derived entry's hashed content, a sibling field outside the hashed content, or an
  envelope-side record — is **not decided here**. The unified schema-evolution decision
  must assign it and the compatibility matrix must declare it; until then this ADR
  states the requirement and allocates nothing. If that decision assigns no version, no
  derived representation exists and there is no lineage field to carry.
- **The link points one way.** A v1 entry declares no source, so the original cannot be
  read as a derivative of its own migration. The derived entry names the v1 entry; the
  v1 entry never names the derived one, which is why retaining it leaves its content and
  its digest untouched.

**Both representations remain independently verifiable.** Because `schemaVersion` is
hashed, the two representations cannot share a digest, so neither may stand in for the
other:

1. The **v1 entry is not touched.** Its content, its bytes and its recorded digest are
   exactly what was originally written, and the frozen v1 rules still verify that
   digest against that content. It remains the evidence of what the v1 analyzer
   recorded.
2. The **derived representation has its own** integrity verification: the digest
   computed under the assigned version's canonicalisation and digest rules (steps 8 and
   10), which is that record's current digest.
3. The two digests are **never compared with each other** and are never expected to be
   equal. The v1 digest answers "is the original intact?"; the assigned-version digest
   answers "is the derived representation intact?".
4. Neither digest is presented as, or used as, proof of the other's integrity, and no
   consumer may call a difference between them corruption.
5. The migration **verifies the original before deriving from it** (step 6). An entry
   whose v1 digest does not verify is `analysis_corrupted`; nothing is derived from it
   and nothing is appended.
6. The lineage record is a **pointer, not a replacement**: it is labelled as a source
   reference, it is never written over the original digest, and it is never used as the
   derived record's current digest or as a reason to skip verifying either
   representation.
7. Nothing is deleted or displaced. **Retaining only the original digest does not
   preserve the original evidence** — a digest of content that no longer exists proves
   nothing and cannot be re-verified — so the original **content** stays in the document
   and stays readable, and the derived entry is an addition beside it.

**Reconciling the migration with ADR-0006 and ADR-0009.** ADR-0006 governs terminal
runs and the evidence they carry: a run in `completed`, `failed` or `cancelled` state
cannot be overwritten, corrections are new runs rather than edits, and storage grows
append-only. ADR-0006 does not itself define a record type called an "analysis" or
its representations; what it establishes is the evidence-preservation principle and
its append-only consequences. ADR-0021 **applies that principle to analysis
representations** explicitly: an analysis representation is evidence of what the
analyzer recorded, so it is not edited, re-digested or replaced in place, and a
representation change is expressed as an appended record. The migration **adds a
record and mutates none**, which is what append-only storage permits; it is not a
correction run and not a licence to edit evidence. It is permitted only when all of
the following hold:

- the source representation is verified before anything is derived from it (step 6);
- the derivation is lossless with respect to every recorded fact — ids, project
  revisions, paths, sizes, timestamps, declarations, imports, findings and settings are
  carried over unchanged — and it produces a **new entry**, not a rewritten old one;
- the source entry is left in place with its content and digest unchanged, and the
  derived entry gets its own independently computed digest;
- the derived entry is linked to its source by an explicit lineage record, and each
  digest verifies against its own representation;
- no read writes anything; the appended entry is persisted on the next save through the
  existing atomic write under the lock; and
- there is no editing path: ordinary `analysis_immutable` comparisons still apply to
  every representation, and no save may replace one representation with the other.

ADR-0009 is not authority for anything here. Its ordered `STORAGE_MIGRATIONS` rewrite
the **project-metadata** document from one envelope layout to the next; that document
holds the only copy of that data, so there is nothing to preserve beside the new form.
The precedent is about envelope shape in `projects.json`, and it is **not** extended to
analysis evidence: decision 5 does not rewrite a stored analysis, and nothing in
ADR-0009 authorizes doing so. The whole-document serialisation the two stores share is
the atomic write mechanism of ADR-0009 decision 4, not a migration rule.

**Append-only and `analysis_immutable` are not weakened.** The analysis document stays
append-only in the product sense: analyses are added, and a stored record is not
edited, corrected, re-digested or "fixed up" by hand or by a tool. The only addition
this ADR permits beyond an ordinary analysis run is the derived representation of an
existing analysis, and it must not be cited as precedent for mutating, re-digesting or
deleting an ordinary analysis record. Writes that would do that are still refused:

- `analysis_immutable` compares an incoming save against a fresh read of the document
  under the lock. It now compares the **representation** the save names — its
  `analysisId` and its `schemaVersion` — not just the id: an equal digest is a no-op
  and a different digest is refused.
- A save may **not** create a representation for an existing `analysisId` at a
  different entry version. Only the migration derives that entry, and only with the
  content and digest step 8 produced; otherwise `save()` would be a second, unverified
  route to "migrating" a record by writing whatever the caller supplied.
- A duplicated representation key is refused rather than merged, and no representation
  is ever replaced by another.
- Deletion still removes whole analyses or documents, consistent with ADR-0006's
  append-only evidence rule (deletion removes whole runs or projects, not individual
  records), never a single representation; no read path may drop the v1 entry once a
  derived one exists.

**Only the migration path may produce or persist a derived representation.** The
migration in steps 1–10 is the only authorized producer of a derived representation,
and its persistence happens only through the existing atomic write after the
validation above has succeeded. No other caller, internal or external, may produce
or persist one:

- `AnalysisRepository.save()` is a repository operation for an analysis record that
  the analyzer produced — it carries a fresh `analysisId` and is refused when that id
  already exists with different content. It is **not** a schema-translation operation
  and must not be used to "migrate" an analysis by submitting a record at a different
  entry version.
- An ordinary caller that submits a snapshot whose `analysisId` already exists at a
  different entry version is refused under `analysis_immutable` (see above). It is
  never interpreted as a migration, and the document is not rewritten to accommodate
  it.
- The migration's derivation, validation and persistence must stay inside one path
  that no caller can reach with arbitrary content — so that a derived representation
  can only ever carry the content and digest that step 8 produced. Whether that path is
  a separate repository method, a migrator object, or an internal flag on the existing
  save path is an **implementation decision for the storage adapter**; this ADR
  specifies the boundary and the invariant, not the API. Until that seam is designed,
  the requirement is that no second entry point to "append a derived representation"
  exists.

**`summary` is derived, never stored and never trusted.** `StoredAnalysis` has no
`summary` field; `summarizeAnalysis()` recomputes it from the validated files and
findings during step 5 (v1) and step 10 (the assigned version). An injected `summary`
key is ignored in memory and dropped on the next write. There is no summary
comparison to add.

**Settings counters are validated.** `maxFiles`, `maxTotalBytes`, `maxFileBytes` and
`maxSourceFiles` must be positive safe integers (`Number.isSafeInteger(value) &&
value >= 1`). This is the only constraint the domain actually has: no cross-field
relation (`maxFileBytes ≤ maxTotalBytes`) is asserted, because none is implemented
today and inventing one would reject legitimately recorded settings. No numeric
limit is invented here; the values in the snapshot remain whatever the run used.

**Duplicate representations are rejected, and projections show one analysis.** The
document is keyed by representation key `(analysisId, schemaVersion)`, not by
`analysisId` alone. A document containing the same representation key twice fails with
`analysis_corrupted` naming the id, the entry version and both positions, instead of
the current silent last-entry-wins behaviour of `new Map(...).set(...)`.

The same `analysisId` at two different entry versions is legal exactly when the higher
one is the migration's derived representation of the lower one: the derived entry must
carry a lineage record naming its source, and an entry that names a source absent from
the document — or records a source digest that does not verify against that source — is
`analysis_corrupted`. Two unrelated entries for one `analysisId` at different versions
are refused the same way.

**Projections resolve one head representation per analysis, only after full validation.**
`listByProject`, `findById` and every CLI path that reads them first validate the
whole document, and only then resolve the **head** of each `analysisId` — one entry per
analysis, never two. Validation must complete successfully before any projection is
produced:

1. Envelope version (decision 5 step 1) — an unsupported envelope aborts the read
   (`storage_unsupported_schema`) with no entry, pair, validator or digest inspected.
2. Declared compatibility pair (step 2) — an undeclared pair is
   `analysis_corrupted` **unless** a supported mechanism (numeric version ordering
   beyond this build's known maximum, or a forward-compatibility signal specified by
   the unified decision and implemented by this build) identifies it as a newer valid
   representation, in which case it is `analysis_unsupported_schema`. No validator runs
   and no digest rule is applied in either case, and the pair is never validated,
   projected or partially read.
3. Validator availability (step 3) — a declared pair whose validator is unavailable
   in this build is `analysis_unsupported_schema`, an upgrade instruction, not
   corruption. A required representation that has a declared pair but no available
   validator is reported as `analysis_unsupported_schema`; **it is never silently
   skipped, and an older v1 projection is never returned in its place.** Silent
   fallback to v1 would present a migrated analysis as though it were still v1 and
   would hide an upgrade requirement from the caller.
4. Structural and semantic validation of every entry (steps 5–10), including duplicate
   representation keys and lineage resolution.
5. Digest verification of every representation, each against its own digest.

Only after all five succeed may the projection select one head per `analysisId`: the
highest entry version for which this build has a declared pair and an available
validator — a property that is guaranteed for every representation that survived
steps 1–5, so no fallback is needed or permitted. The v1 entry stays in the document
and stays verifiable, but it is not returned as a second analysis, and the CLI keeps
its current output shape — one row per analysis, sorted by `analysisId` as today.
Reading a specific non-head representation (such as the original v1 record) requires
an explicit representation-scoped read; whether that is a repository method, a CLI
flag or direct inspection of the (by design hand-readable) document is an
implementation decision for the unified schema decision and is not chosen here. What
is decided here is that no default projection may present one analysis twice, and no
projection may be produced from a document that failed any of steps 1–5.

Silent fallback to an older representation is not authorized by this ADR. If a future
architecture decision wants a build to tolerate a document whose newer representation
it cannot validate, that must be an explicit, reviewed change — not a property of
the projection.

### 6. Error precedence

One rule per failure, decided in this order:

| Condition | Error |
| --- | --- |
| Envelope `schemaVersion` is a supported integer but **newer** than this build | `storage_unsupported_schema` |
| Envelope `schemaVersion` is a supported integer but **older** than any migration path this build has (today: `< 1`) | `storage_unsupported_schema` |
| Envelope `schemaVersion` missing, non-numeric, non-integer, or the document is not an object | `analysis_corrupted` |
| Entry `schemaVersion` missing or not an integer | `analysis_corrupted` |
| Envelope version is supported but the (envelope, entry) pair is absent from the declared compatibility matrix, and no supported mechanism identifies it as a newer valid representation | `analysis_corrupted` |
| Envelope version is supported, the (envelope, entry) pair is absent from this build's matrix, but a supported mechanism (numeric version ordering beyond this build's known maximum, or a forward-compatibility signal specified by the unified decision and implemented by this build) identifies it as a newer valid representation | `analysis_unsupported_schema` |
| The (envelope, entry) pair is declared but this build lacks the validator it requires | `analysis_unsupported_schema` |
| Invalid entry structure, invalid semantic values (including settings), duplicate representation key | `analysis_corrupted` |
| A representation's lineage names a source absent from the document, or its recorded source digest does not verify against that source | `analysis_corrupted` |
| Reconstructed content does not match the recorded digest | `analysis_corrupted` |

**Envelope/entry compatibility pairs.** The table is a matrix over
(`ANALYSES_STORAGE_SCHEMA_VERSION`, entry `schemaVersion`) pairs, declared explicitly
in the storage-schema module and read top to bottom as the validation order: envelope
first, pair second, validator third, content fourth, digest last. A pair is classified
by looking it up in that matrix; neither equality between the two numbers nor the
adjacency of the versions is consulted.

- Under a supported envelope, an **undeclared** pair — an envelope/entry version pair
  that is absent from the explicitly declared compatibility matrix — is rejected with
  `analysis_corrupted` **unless** a supported mechanism (numeric version ordering beyond
  this build's known maximum, or a forward-compatibility signal specified by the unified
  decision and implemented by this build) identifies it as a newer valid representation,
  in which case it is `analysis_unsupported_schema`. No validator runs and no digest
  rule is applied in either case, and the pair is never validated, projected or
  partially read, because there is no declared meaning to check.
- A **declared** pair with no available validator in this build returns
  `analysis_unsupported_schema`: an upgrade instruction, not corruption, with no
  validation or digest rule applied.
- Only a **declared** pair whose required validator exists proceeds to structural and
  semantic validation, and then to digest reconstruction and comparison.

**Compatibility failure is not corruption.** An undeclared pair is `analysis_corrupted`
only when this build cannot establish that it is a newer valid representation. The only
mechanisms this build supports for that establishment are (a) numeric version ordering
— an envelope or entry version beyond this build's known maximum is already reported as
`storage_unsupported_schema` (step 1) or `analysis_unsupported_schema` before the matrix
is consulted — and (b) a forward-compatibility signal that the unified schema-evolution
decision specifies and this build implements. If neither applies, the pair is treated as
`analysis_corrupted`, because this build has no basis to claim it is a valid newer
representation rather than damaged data, and it will not validate, project or partially
read it.

This rule does not let an older build silently accept unknown data: an unknown pair is
never validated, never projected and never trusted. It is either rejected as an upgrade
instruction (when a supported mechanism identifies it as newer) or as corruption (when
no such mechanism applies). The choice between those two outcomes for a pair whose
numbers stay within an older build's known range is not something ADR-0021 can settle,
because it depends on whether the unified decision (a) increases a version number or
(b) specifies a forward-compatibility signal. That decision is therefore required to
satisfy the following: any representation it introduces must be either (i) numerically
newer than older builds' known maxima, so they report an upgrade instruction rather
than corruption, or (ii) accompanied by a forward-compatibility signal those older builds can evaluate
without validating or partially reading the unknown pair, where that signal is part of a
format or contract they already understand (see *Forward-compatibility signals must be
readable by the readers they target* below). If the decision
can do neither, it must not introduce the representation. ADR-0021 forces no
envelope-version increment and allocates no version or pair; it records this
requirement and leaves the choice to that decision.

**Forward-compatibility signals must be readable by the readers they target.** The
existing architecture provides no forward-compatibility signal mechanism: an older
released reader knows only the integer envelope version and the integer entry version,
compares them against its own known maxima, and consults its declared-pair matrix. It
cannot evaluate a marker, registry, field, API or protocol that it does not already
understand. Consequently:

1. A signal-based solution is valid only if the signal is part of a format or contract
   that the relevant older readers already understand and can safely evaluate. A signal
   introduced by a later build is not automatically readable by builds released before
   it.
2. If older readers do not already understand such a signal, introducing it cannot
   retroactively make those readers compatible. They will continue to classify an
   unknown pair by the rules they already implement.
3. In that case the unified schema-evolution decision must use a versioning boundary
   those older readers already enforce (a number they already compare), or explicitly
   accept that those older builds cannot safely distinguish the new representation and
   must not claim forward compatibility for them.
4. ADR-0021 invents no marker, registry, field, API or protocol in this correction,
   and it does not force an envelope-version increase. It states the constraint and
   leaves the concrete choice to that decision. If the existing architecture cannot
   establish a safe signal contract, the mechanism is deferred rather than implied to
   already exist.

A declared pair fixes the entry version it validates, and therefore which
representations it can carry: under a pair whose entry version is v1, every v1 entry is
validated with frozen v1 rules, and an entry at another version is not read as v1. A
document may hold entries belonging to more than one declared pair only when each entry
is validated under its own pair — which is exactly the source/derived shape of decision
5 — and each `analysisId` appears **at most once per entry version**.

Two corrections to today's behaviour are explicitly part of this decision:

- `storedToAnalysis`'s catch-all must **not** rewrite `analysis_unsupported_schema`
  into `analysis_corrupted`. Only genuinely structural/semantic failures keep the
  corruption code; a known-but-unavailable entry version is an upgrade instruction.
- A malformed envelope version is a **structural** failure (`analysis_corrupted`),
  matching the current `detectVersion` behaviour. It is not reported as
  "unsupported schema", because nothing in the document proves which schema it meant.

### 7. Digest security boundary

The recorded digest is an **unkeyed SHA-256** over canonical JSON. It detects
accidental corruption, truncation, hand-edits and inconsistencies between a record and
the evidence it claims to summarise. It is **not** a digital signature, not a MAC and
not authentication: an actor who can write `analyses.json` can also recompute the
digest, and a record with a recomputed digest is accepted — this was observed in the
Step 3R.3 probe and is a property of the design, not a bug to paper over. Nothing here
may be described as tamper-proof, tamper-evident against a deliberate editor, or
"cryptographically verified evidence". Integrity against a local attacker is out of
scope; the architecture layer re-verifies the digest it is given (ADR-0017) for
consistency, not for authenticity.

### 8. Domain mapping and diagnostics

The resolver's vocabulary and the domain's vocabulary are **not the same**, and must
not be merged by widening the domain to match the resolver. The mapping is explicit:

| Resolver outcome (required) | `ImportEdge.resolution` | `resolvedPath` | Evidence kept |
| --- | --- | --- | --- |
| `resolved` | `resolved-relative` | the resolved file (module or `__init__.py`) | the path the snapshot proves |
| `unresolved` | `unresolved-relative` | — | containing packages are known, the module is not |
| `external` | `external` | — | nothing in the snapshot names it anywhere |
| `outside-root` | `outside-root` | — | the dots climb above the project root |
| `unknown-root` | **`unresolved-root`** (new) | — | a plausible local module exists under a single top-level directory |
| `ambiguous` | **`ambiguous`** (new) | — | the layout cannot prove a unique target |

Both `unresolved-root` and `ambiguous` are conditional requirements: they cannot be
recorded under the frozen v1 vocabulary. They become recordable only if the unified
schema-evolution decision (decision 5) assigns a version whose vocabulary carries them
and declares a compatibility pair that the storage layer accepts; this ADR allocates no
such version. If that decision assigns no new version, v1 remains the only recorded
format, the four-value v1 vocabulary remains the only recorded vocabulary, and Python
records carrying these values are not written at all — the Python front end stays
inactive rather than writing a value the recorded format cannot represent.

- `unknown-root` must **not** map to `external`: the point of the outcome is that the
  snapshot contains a plausible local module and the import root is unconfigured.
- `ambiguous` must **not** map to `unresolved-relative`: "the path matches nothing" and
  "the paths conflict" are different statements, and only one of them is about a
  missing file.
- **What the resolver must prove, and what has not been verified.** No resolver
  implementation or test suite exists on `main` (see Context), so the following are
  **requirements for the future implementation**, not statements checked against
  existing code: `external` must mean no analysed path names the module anywhere;
  `unknown-root` must mean nothing at the project root names it but a module or package
  for that dotted name exists under **exactly one** top-level directory, so the import
  root is unconfigured; `unresolved` must mean the containing packages are visible and
  the leaf is not; `ambiguous` must mean the layout cannot establish a unique target
  (module and package of the same name, a missing `__init__.py` in the chain, a bare
  directory, or a root-level relative import whose root package cannot be known).
  These cases are acceptance requirements (D18 and the pre-activation checks below),
  including "a `src/`-layout package is `unknown-root`, not `external`" and "a
  genuinely absent name stays `external`". They are unverified until the resolver and
  its tests are implemented and reviewed.
- **Limits of that distinction, kept as limits:** `unknown-root` is conservative by
  design. It is only considered for absolute imports and only for a module under a
  single top-level directory, so a root such as `backend/src` stays `external`, while
  a `docs/` or `examples/` directory holding a same-named module can produce
  `unknown-root` where nothing local is intended. The snapshot alone cannot separate
  documentation or fixtures from an import root; the ADR records that as an open
  limitation rather than adding heuristics.
- `implicitPaths` and `itemCandidates` are **conditional evidence and do not become
  edges.** They are not fields of `ImportEdge` in the version this ADR proposes
  (should the unified decision assign one): the architecture
  layer turns
  every `resolved-relative` edge into a dependency edge (ADR-0017), so putting
  implicit `__init__.py` files or `from package import item` candidates into `edges`
  would silently manufacture dependencies that Python may not have (CPython imports
  `package.item` only when the package does not already define that name). Carrying
  them in the snapshot needs its own field and its own ADR (a later schema version).
- The invariant "`resolvedPath` is present if and only if `resolution` is
  `resolved-relative`" (and names an analysed file) is kept for a later version and
  becomes that vocabulary constant's rule; the frozen v1 rule stays exactly as it is.
- **JavaScript/TypeScript behaviour is unchanged.** Their front end keeps producing
  the four v1 values for the same inputs, and the same digests for the same content.

Diagnostics: a parser diagnostic is evidence of a limit of our reading, not a verdict
on the source.

- **`VB001` for Python keeps its identity but not its severity:** rule id, meaning
  ("the parser could not read this file"), location and evidence stay; severity is
  `warning` and certainty is `conditional`. Tree-sitter recovers from syntax errors and
  returns a tree containing `ERROR`/`MISSING` nodes for constructs it cannot place;
  that is the only case `VB001` covers for Python (decision 10.1). Parser
  initialization, grammar loading, language loading, ABI mismatch and runtime parser
  failures are not syntax recovery: they fail before or during the call and are
  reported as `analysis_parser_failure`, never as `VB001` (decision 10.3). Calling a
  recovered tree an `error` about the project
  would be a false claim, so the message states what could not be read and that
  VOLDBASE does not conclude the file is invalid Python. TypeScript's `VB001` stays
  `error`/`certain`.
- **`VB005` (new, proposed):** `warning`/`conditional` — an absolute import is
  classified `unresolved-root`, i.e. a plausible local module exists but the import
  root is not configured. Message names the candidate directories, never a verdict.
- **`VB006` (new, proposed):** `warning`/`conditional` — the file declares an encoding
  outside the supported subset (including a contradictory BOM/cookie pair). The message
  names the declared encoding and states that the file was not read or extracted from,
  so no declarations or imports exist for it.
- `ambiguous` resolutions carry no separate finding: the resolution value is the
  statement, and a finding would duplicate it in every list.

### 9. Migration persistence failure and repository state

`save()` in `json-analysis-repository.ts` builds the next in-memory map, awaits
`#writeToDisk(next)`, and only then assigns `this.#analyses = next`. The consequences
are decided here explicitly because a migration is written by exactly this path:

- **Memory is updated after a successful write, never before.**
- `#writeToDisk` serialises the whole document, writes
  `<file>.${pid}.${uuid}.tmp` with mode `0600`, then renames it onto the document. A
  temporary-file creation or write failure is caught there: the temporary file is
  removed (best effort) and `storage_write_failed` is thrown.
- **A rename failure takes the same path:** the temporary file is removed, the error
  is `storage_write_failed`, and the document on disk is untouched — both the v1 source
  entries and any already-persisted derived entries remain exactly as they were. Rename
  within one directory is atomic on POSIX, so a concurrent reader sees either the whole
  old document or the whole new one — never a partial one, and therefore never a
  derived entry without its source or a source whose derived entry half-exists.
- **Cache state, narrowed to what the code proves:** the cache mechanics below are
  current; the derived entries and append retry semantics are intended behaviour once
  the decision 5 migration is implemented. Today `ANALYSES_STORAGE_SCHEMA_VERSION` is `1`
  and a read validates v1 records without deriving anything. `this.#analyses` still
  holds the map from the last successful `#load()` or the last successful write.
  `findById` and `listByProject` go through `#load()`, which returns that map and
  **never re-reads** while it is defined (`json-analysis-repository.ts:118–125`).
  Under the proposed migration the map is keyed by representation key and a read
  populates it with the v1 entries **plus** the derived representations it appended in
  memory, so after a failed migration write the cache can hold derived entries the
  document does not yet carry: the projections are equivalent, but the cache is not
  byte-identical to the file. Re-deriving from the unchanged document is deterministic,
  so this is a staleness statement about the cache, not about the evidence. If no read
  has populated the cache, the
  next `findById`/`listByProject` calls `#readFromDisk()` and derives the entries from
  the unchanged v1 document again. After a failed save the reader therefore sees this
  process's
  pre-save state, which matches disk only while no other process has written since the
  map was loaded or assigned. `save()` is different: it always calls
  `#readFromDisk()` under the lock
  (`json-analysis-repository.ts:84`), so a write is based on fresh disk state.
  Read freshness after a concurrent writer is **not** guaranteed and is not claimed
  here. The lock is released in `finally` in every case.
- **Leftovers:** if removing the temporary file also fails, a `*.tmp` file may remain.
  It is never the document, and reads ignore it.
- **Reads never write.** A migration that fails in memory (bad v1 digest, assigned-
  version validation failure, or a derived entry already present with a different
  digest) persists nothing. It is recomputed only on the next read
  that actually reaches disk: `#load()` returns the cached map without re-reading once
  `this.#analyses` is populated (`json-analysis-repository.ts:118–125`), so an
  already-loaded repository instance does not retry the migration on every subsequent
  read. This retry statement is part of the intended post-implementation behaviour,
  not current code.
- **Next save** starts from a fresh `#readFromDisk()` under the lock, so the derived
  entries are re-derived and appended once — the representation-key lookup (step 9)
  keeps a second attempt from appending a duplicate — and a repeated failure leaves the
  v1 file readable again next time.
- **Process death** between the temporary write and the rename leaves at most a stray
  temporary file; the document remains the previous complete one.

What is *not* claimed: none of these failure paths has a failure-injection test today,
which is why D16 and D17 exist. Directory problems are reported as
`storage_write_failed`, but not always before locking: `save()` prepares the directory
before taking the lock (`json-analysis-repository.ts:75–80`), while `#writeToDisk()`
calls `mkdir` again inside the locked section (`:165`). Disk-full and power-loss
durability (`fsync`) are not addressed by the current implementation and are not
claimed here.

### 10. Parser failure categories and partial recovery

Tree-sitter is error-tolerant: it returns a tree even when it could not place every
construct, marking nodes `ERROR`/`MISSING` and the tree `hasError`. A recovered tree is
not a reading of valid Python, and treating it as one would fabricate confirmed
structure.

**Detection.** A file is *partially read* when the returned tree has `hasError` or
contains any node with `isError`/`isMissing`. The flags are per node: a probe of
`def f(:` returned a tree whose root reported `isError = false` while the root's
`hasError` was `true`, so testing the root's own flags alone is insufficient; the tree
is scanned.

Three failure categories are separated on purpose. They produce different evidence and
must not be collapsed into one another.

**10.1 A returned tree containing `ERROR`/`MISSING` (syntax recovery).**

- **Extraction:** none. Zero declarations and zero import edges.
- Exactly one file-level `VB001` finding (`warning`/`conditional`) naming the first
  error range, with bounded evidence quoted.
- **No confirmed dependency can come from it.** `ImportEdge` has no uncertainty field
  and the architecture layer turns every `resolved-relative` edge into a dependency
  edge (ADR-0017), so the only guarantee that cannot be violated is that no edge is
  emitted. Emitting `VB001` alongside extracted edges would not be a safeguard:
  consumers read `imports[]`, not the finding list.
- **Representation:** the file record keeps path/size/digest with empty lists, and
  `VB001` is the statement that it was not read. This is the same representation gap as
  decision 4 — no version decided here has a per-file status — and it is recorded
  as an open question rather than disguised.
- **Deliberate cost:** one unparsable line loses that file's declarations and imports.
  That is coarse on purpose. Per-subtree extraction guarded by "no `ERROR`/`MISSING`
  ancestor", with an explicit certainty marker on `ImportEdge`, is a later schema
  design that needs its own schema and its own evidence.

**10.2 Cancellation by the deterministic step budget.**

- `Parser.parse` returns `null` when the progress callback fires and returns `true`
  (a parser with no assigned language also returns `null`, which initialization and
  the ABI/name assertion prevent from reaching this path); no partial result is used
  and no declarations or edges are produced for the file.
- The run fails with `analysis_limit_exceeded`, naming the file and the budget.
- The parser is `reset()` before reuse, and the next parse must be independent of the
  aborted one (decision 3, D20).
- Cancellation is **not** `VB001`: no tree was returned to diagnose, and the finding
  list describes what was read, not a limit of the run.

**10.3 Parser initialization, grammar loading, ABI or runtime failure.**

- Initialization, grammar-loading, ABI or runtime parser failures abort the whole
  analysis run. No per-file record is persisted for that failed run; no partial
  analysis result is used, and no declarations or edges are produced.
- The run fails with `analysis_parser_failure`, the existing documented error code for
  "a front end could not account for a file it was given" (already used by
  `TypeScriptStaticAnalyzer`; there is no `analysis-runner.ts` module on `main`). A
  more specific code is used only where an existing documented contract already
  requires one — for example `analysis_unsupported_source` for a binary source, which
  is a source-selection decision made before the parser is called, not a parser
  failure.
- **Not** `VB001`: these are failures of the parser or its environment, not syntax
  recovery in a returned tree. Verified runtime behaviour (Node 26.13.1,
  `web-tree-sitter@0.27.2`, grammar `tree-sitter-python@0.25.0` at ABI 15; cases that
  could be masked by `Parser.init` caching were run in a fresh process):
  - `Language.load` on bytes without a WASM header throws
    `Error: need to see wasm magic number`; on a WASM file lacking the dylink section
    the same call threw `Error: need the dylink section to be first`.
  - `Language.load` on a missing grammar path throws an `Error` with code `ENOENT`.
  - `Parser.init` with a missing runtime WASM rejects with
    `RuntimeError: Aborted(Error: ENOENT: …)`; with invalid runtime bytes it rejects
    with `RuntimeError: Aborted(CompileError: WebAssembly.instantiate(): expected
    magic word …)`.
  - An incompatible language version makes `setLanguage` throw
    `Error: Incompatible language version 99. Compatibility range 13 through 15.`
    This was induced by writing version 99 into the loaded grammar's version field in
    WASM memory, because no genuinely incompatible grammar binary was built; it
    exercises the runtime's ABI guard, not a real version-skew pair.
  - `parse` on a deleted parser throws `RuntimeError: memory access out of bounds`.
  None of these returns a tree; no tree exists to contain `ERROR`/`MISSING` nodes, and
  `parse` is never reached for the initialization and language-loading cases.
- Initialization and language loading happen once per run, before any file is parsed;
  a failure there aborts the analysis instead of producing per-file findings.

A tree is only ever examined by 10.1; 10.2 and 10.3 abort the run.

## Rationale

**Why a second front end rather than a second analyzer.** The expensive properties of
Phase 2A — revision verification before and after parsing, per-file digest re-checks,
source selection, bounds, deterministic result assembly — belong to the shared analyzer
path. On `main` those responsibilities are split between
`analyze-project-service.ts` and `TypeScriptStaticAnalyzer`; the single
`analysis-runner.ts` named in this ADR is the design target, not an existing module.
A second analyzer class would have to reuse that shared path anyway, so a front end that
only owns extensions and extraction is the smallest seam that cannot re-implement (and
thus weaken) the integrity checks. It also makes the language boundary testable: a
front end cannot touch the filesystem because it is handed text and bytes.

**Why WASM rather than a native grammar.** A native addon reintroduces exactly what
ADR-0016 rejected for this phase: a build step at install time, platform binaries and
a supply chain users cannot inspect. A generated grammar is a single immutable file;
vendoring it makes the parser's input to the analysis auditable and the install
network-free. The trade-off is real — WASM is slower than a native parse and the
runtime is a dependency we do not control — and is accepted because correctness and
reviewability matter more here than parse throughput, which the input bounds already
cap.

**Why a new digest is needed, and why appending is safe.** `schemaVersion` is hashed,
so a record at a new version cannot keep a v1 digest as its current digest. Keeping v1
digests valid as current digests would mean hashing `schemaVersion` out of the content,
which would invalidate every existing v1 digest (all of them were computed with it) and
destroy the only check that proves an old record is intact. Re-digesting the existing
entry in place would be worse: it would put a digest over content that the stored
evidence no longer is. Instead, the v1 entry is verified under frozen v1 rules and left
exactly as it is, a derived entry is appended with its own digest, and the derived
entry records where it came from. Old evidence keeps its own integrity check and the
record of what it was; the derived representation gets the check that describes it now,
and neither claims the other's.

**Why verify before deriving.** Validating a v1 record with the next version's
rules and hashing the result would accept a record whose stored digest was never
valid — exactly the laundering the migration must avoid. It would also silently
reinterpret v1 data (a v1 `resolved-relative` entry is valid under the next version's
wider vocabulary but the reverse is not). Frozen rules plus "verify first, derive
second, append and never overwrite" keeps both directions honest and leaves the
verified original where the next reader can verify it again.

**Why `unknown-root` and `ambiguous` are new domain values.** They describe things the
snapshot can see and the existing four values cannot say. Collapsing them into
`external` or `unresolved-relative` would make the recorded analysis assert something
it did not establish, and the architecture layer would then draw a graph edge or omit
one for the wrong reason. Whether recording the new values requires a schema version at
all — and which one — is the unified schema-evolution decision's to determine (decision
5), not this ADR's; this ADR allocates none. Asserting a false classification, by
contrast, costs the product's credibility immediately.

**Why the encoding subset is explicit and small, and why there is no fallback.** PEP
263 permits any registered codec. Implementing "any codec" means shipping a codec
table and trusting a decoder per label; the failure mode is silent mis-decoding. A
short allowlist whose decoders are byte-exact plus a conditional diagnostic for
everything else is honest about the limit. A fallback decoding was considered and
rejected as *evidence*: preserving byte offsets is a property of the mapping, not of
the characters. A tree built over ISO-8859-1 readings of, say, cp1251 bytes has the
right line and column numbers and the wrong identifiers, so its declarations and
imports would be confident statements about text nobody decoded. The diagnostic is the
one honest output for such a file, and it is emitted without extraction. Treating
UTF-16/32 as binary is not a gap being hidden: those files do not satisfy the "source
text" assumption the pipeline is built on, and the existing NUL rule already says so.

**Why a partially recovered tree is not extracted from.** Tree-sitter's recovery is a
feature for editors and a hazard for evidence: the tree always exists, so "the parser
produced a tree" proves nothing about the source. Since `ImportEdge` cannot express
uncertainty and the architecture layer trusts every `resolved-relative` edge, the only
policy that cannot manufacture a dependency is to extract nothing from a tree that
reports an error and to record the limitation as a finding. The cost — losing a whole
file's structure to one bad construct — is accepted because a missing edge is visible
as a finding, while a fabricated edge is not visible at all.

**Why the digest boundary is stated so bluntly.** The audit's probe showed a record
with a recomputed digest is accepted, including nonsense settings. The mitigation is
validation of the record's values, not a stronger digest: a local-first tool cannot
keep a key the user cannot read, and pretending SHA-256 is authentication would invite
reliance it cannot support. Validation closes the reachable false-acceptance cases;
the remaining boundary is documented rather than described as security.

## Alternatives considered

- **Install `tree-sitter-python` as a runtime npm dependency.** Rejected: native
  addon, install-script path, per-platform build, for a file whose only role is bytes.
  Installing with `--ignore-scripts` and reaching into `node_modules` for the WASM
  would still make installability depend on the package's build metadata.
- **Fetch the grammar WASM from a CDN at run time.** Rejected: network at analysis
  time, unpinned bytes, and a hash that cannot be verified before use is decoration.
- **Port the grammar to a pure-JS parser / use a regular-expression reader.**
  Rejected: regex cannot distinguish strings from code, and a hand-written Python
  parser is a much larger, less reviewable surface than a generated grammar.
- **Keep one schema version and add Python under v1.** Rejected: v1 records would then
  contain `unresolved-root`/`ambiguous`/`python`, which v1-era builds reject — the
  vocabulary would silently widen historical rules, which is what this ADR forbids.
- **Bump only `ANALYSIS_SCHEMA_VERSION` and leave both the envelope number and the
  compatibility matrix untouched.** Rejected as a shape, independent of the numbers: an
  envelope that accepts an entry version its declared matrix does not pair with it is
  lying about what it contains. Whether the envelope *number* must change, or whether
  the new entry version is declared as a pair under the existing envelope number, is
  the unified decision's to make (decision 5). Moving only `ANALYSIS_SCHEMA_VERSION` is
  therefore not rejected as such — only the undeclared widening of entry versions is.
- **Keep v1 digests valid by excluding `schemaVersion` from the hash.** Rejected: it
  invalidates every existing v1 digest and removes the check that proves old records
  are intact. A categorical version marker outside the hash was also rejected:
  it is the same information with weaker guarantees.
- **Trust `summary` from the stored record to avoid recomputation.** Rejected: it is
  derived in one line, it is not stored, and a stored summary would be a second source
  of truth that can disagree with the files it counts.
- **Compare the stored summary against the recomputed one as an integrity check.**
  Rejected: there is nothing stored to compare; a forged summary is inert because the
  digest is computed from the recomputed value.
- **Rewrite each v1 entry in place to the new version, keeping its digest as
  provenance.** Rejected: it replaces the content the original digest proved, so the
  retained digest describes nothing that is still stored and cannot be re-verified, and
  a failed or partial rewrite is unrecoverable evidence loss. Appending a derived
  representation keeps both forms verifiable.
- **Keep the original digest and overwrite the original content.** Rejected: a digest
  over content that no longer exists is evidence of nothing and is exactly the
  laundering decision 5 exists to prevent.
- **Give the migrated representation a new `analysisId`.** Rejected: it would present
  one analysis as two, change what `findById` and `listByProject` mean, and leave the
  lineage as the only thing distinguishing a re-encoding from a genuinely new run.
- **Allow unrelated entries at different versions for one analysis in one envelope.**
  Rejected: "which one is the analysis" would become ambiguous. Mixed entry versions are
  permitted only as the source/derived pair decision 5 defines, linked by lineage and
  projected as one analysis — never as two independent records for one `analysisId`.
- **Map `unknown-root` to `external`, or `ambiguous` to `unresolved-relative`.**
  Rejected: both assert a conclusion the snapshot does not support.
- **Record `implicitPaths`/`itemCandidates` as edges.** Rejected: the architecture
  layer would turn conditional candidates into confirmed dependencies.
- **Make Python `VB001` an error like TypeScript.** Rejected: tree-sitter's recovery
  means an `ERROR` node is evidence about our reading, not about the project.
- **Wall-clock-only cancellation.** Rejected as the primary mechanism: nondeterministic
  results for identical input. Kept only as a possible documented safety valve.

## Security considerations

- **No project code is executed.** Parsing is a pure function of bytes. There is no
  Python interpreter, no `pip`, no `site-packages` access, no import hooks and no
  `child_process`. The resolver reads a set of paths, not a filesystem.
- **Untrusted input reaches a WebAssembly parser.** The attack surface is a WASM
  module processing bytes: malformed input, deeply nested expressions, pathological
  repetition and very large tokens. The mitigations decided here are input bounds
  before parsing, an ABI/name assertion, and a deterministic cancellation budget after
  which the parse is abandoned. What is *not* mitigated: the parser runs in-process
  with the CLI's memory, so a WASM bug or an adversarial input can still consume CPU
  or memory until the process is killed by the OS. No sandbox is introduced, and none
  is claimed.
- **Grammar and runtime bytes are pinned and verified offline.** Substituting either
  WASM file is detected before it is loaded (SHA-256 of both assets). This protects
  against corrupted downloads and accidental version skew, not against an attacker who
  can modify the installed package and its expected hash.
- **Encoding handling is a parsing decision, not a trust decision.** A cookie cannot
  make VOLDBASE read outside the snapshot, change a path or execute anything; the
  worst outcome is a file that is recorded but not extracted, with a conditional
  diagnostic and no structure claimed for it.
- **The digest is not authentication.** Stated in decision 7. A local actor able to
  rewrite `analyses.json` can forge a self-consistent record; value validation (settings
  counters, duplicate ids, vocabularies, path invariants) removes the cheap forgeries
  that previously slipped through, and nothing more is claimed.
- **Licensing and provenance.** Both packages are MIT. The vendored grammar keeps the
  upstream copyright and permission notice next to the asset and in `NOTICE`; MIT
  permits redistribution of the binary, and the repository's own source-available
  licence (ADR-0020) does not relicense the vendored file. Provenance (upstream commit,
  tag, generating command, hash) is recorded so the asset can be rebuilt and compared.
- **No new network, telemetry or credential surface.** The parser loads local bytes and
  returns a tree.

## Compatibility and migration strategy (conditional)

Everything in this section is conditional on the unified schema-evolution decision
assigning a version (decision 5); the version numbers are placeholders. If that
decision assigns no version, only the `(v1, v1)` bullet under **Reading** below
describes behaviour, nothing in **Writing** beyond v1 applies, and no migration or
deployment ordering exists to carry out.

**Reading.**

- Envelope v1: the (v1, v1) pair is declared and supported; validated with frozen v1
  rules and the v1 digest verified. Once a new version is assigned, the derived
  representation is appended in memory beside the untouched v1 entry and persisted on
  the next save. Reading never writes.
- The envelope version the unified decision pairs with the assigned entry version —
  which may be a different number — is declared as a pair once it exists, and its
  entries are validated with that pair's rules, their own digests verified, and the
  lineage of a derived entry checked against the source it names.
- A projection returns **one** entry per `analysisId` — its head representation under
  the declared pairs this build can validate — **but only after** the five validation
  steps above have all succeeded for the whole document. A document whose
  representations do not form a consistent source/derived chain is `analysis_corrupted`.
  A document that carries a declared pair this build cannot validate is
  `analysis_unsupported_schema` in full: it is never partially projected, and it is
  never silently downgraded to an older representation.
- Forward compatibility of an unknown pair: if a document carries a pair this build
  does not declare, it is `analysis_corrupted` unless a supported mechanism (numeric
  version ordering, or a forward-compatibility signal specified by the unified decision
  and implemented by this build) identifies it as a newer valid representation, in
  which case it is `analysis_unsupported_schema` (or `storage_unsupported_schema` at
  envelope level) and is not validated, projected or partially read. ADR-0021 does not
  itself specify such a signal, and any such signal must be part of a format or contract
  that the readers expected to evaluate it already understand (see below).
- Any pair the matrix does not declare — including an envelope/entry combination whose
  two numbers differ that the unified decision has not declared — is rejected per
  decision 6, before any validation or digest work: undeclared pairs are
  `analysis_corrupted` unless a supported mechanism identifies them as a newer valid
  representation, in which case they are `analysis_unsupported_schema`; a declared pair
  this build cannot validate is `analysis_unsupported_schema`.
- Envelope newer than the build: `storage_unsupported_schema` with an upgrade message.
  This is what an older VOLDBASE says when it meets a file at a newer schema version,
  and it is correct — the alternative (trying to read it) would be guessing. The
  envelope version is checked first (decision 5 step 1), so an unsupported envelope
  never surfaces an entry-version error such as `analysis_corrupted`.
- Envelope older than any path this build has: `storage_unsupported_schema`
  ("no migration path"), also at step 1.
- Structural damage anywhere: `analysis_corrupted`, file left byte-for-byte as found.

**Writing.** In the assigning branch a document that held v1 entries ends up carrying,
for each migrated analysis, the **untouched v1 entry plus one derived entry** at the
assigned entry version, under the declared envelope version (which may differ from the
entry version), written by `#writeToDisk` under the exclusive lock and atomically
(temporary file + rename). The migration appends; it does not replace. A failed
migration never writes, and a successful read followed by an unrelated save persists the
derived entries beside their sources. Retrying after a failure is safe because the
append is keyed by representation: an entry already present with the same digest is not
added again (step 9), so repeated attempts cannot duplicate a representation. If no
version is assigned, every write stays at v1 under `(v1, v1)` and no derived entry
exists.

**Document growth is accepted, not hidden.** A migrated document is larger than the v1
document, because both representations are stored, and that duplication is permanent
under this decision. Compaction — dropping an older representation once its derived
representation has been verified — is **not** authorized here: it is a deletion of
recorded evidence, ADR-0006 leaves retention and compaction deferred, and a later
decision would have to establish when, if ever, an older representation may be removed.
Until then the storage cost of migration is roughly double the analysis bytes.

**Older readers.** A v1 build cannot read a document that contains a derived entry: if
the envelope version moved it fails with `storage_unsupported_schema` (decision 5 step
1), and if the envelope stayed put the entry version is either an undeclared pair
(`analysis_corrupted`, unless a supported mechanism identifies it as a newer valid
representation, in which case `analysis_unsupported_schema`) or a declared pair without
an available validator (`analysis_unsupported_schema`). That ordering is correct. An
envelope or entry version this reader can identify as newer — because it exceeds the
reader's known maximum, or because a forward-compatibility signal the reader already
understands marks it as newer — is reported as an upgrade instruction, not corruption.
An undeclared pair for which this reader has no supported evidence that it is newer
remains `analysis_corrupted`; a signal introduced later does not retroactively change
what an already released reader does. In no case is an unknown pair validated, projected,
partially read or silently downgraded. Deleting the derived entries to "downgrade"
the file is not a supported operation: it would be a hand edit of evidence and would
leave the lineage of a re-created derived entry unverifiable. Whether a build may ever
read *only* the v1 entries of a migrated document is left open below; this ADR does not
authorize that partial read.

**Digest continuity and provenance.** Each representation's digest is authoritative for
that representation only. The v1 entry keeps the digest it was written with; the
derived entry has the digest computed for it at step 8 and additionally records the
verified v1 digest as a labelled source reference. The two are never expected to be
equal and are never compared with each other: the v1 digest is (a) the verification
input at step 6 and (b) the lineage value carried by the derived entry, per decision 5.
That value is never a digest of the derived representation and never proof of its
integrity. Where the lineage is stored — a field inside the derived entry's hashed
content, a sibling field outside it, an envelope-side record, or another shape — is
deferred to the unified schema-evolution decision and is not allocated here. Storing it
must never overwrite the original digest or present the retained value as current.

**Compatibility with the rest of the product.** Import, storage and architecture
behaviour is unchanged. The architecture layer reads `resolved-relative` edges only;
`unresolved-root` and `ambiguous` produce no edge, which is the same treatment
unresolved imports already receive. JavaScript/TypeScript analyses keep their
  vocabulary, their analysis behaviour and their CLI output, and v1 verification keeps its
  frozen canonicalisation and digest rules (`normalizeAnalysisContentV1`). In the
  assigning branch their documents do change when an analysis is migrated: a derived
  entry is appended with its own digest (step 8) beside the unchanged v1 entry, and the
  projection still returns one analysis per id. That addition applies to every migrated
  analysis, not only to JavaScript/TypeScript ones. If no version is assigned, no
  derived entry and no digest exist and no record is rewritten.

**Deployment order.** In the assigning branch, the new entry version, its declared
envelope version and the append path between them land **before** the Python front end
is enabled, so that no build can write a Python record it cannot read. Enabling `.py`
without the append path would produce records that a build cannot validate — the
failure this ordering prevents. If no version is assigned, there is no append path to
deploy and the Python front end stays disabled (decision 1).

## Testing and verification requirements

These are the regression tests the change must ship with; expected results are exact,
and each protects a named code path. None of them exists today: there is no Python
resolver, extractor or parser adapter on `main`, so no D-row can be reported as passing,
and D18 in particular is an acceptance requirement for code that does not exist yet.
Tests that depend on a new schema version (D4, D7–D9, D11–D13, D18, D19) are
conditional on the unified decision assigning one; their version numbers are
placeholders.

| # | Test | Expected | Protected path |
| --- | --- | --- | --- |
| D1 | Inject a `summary` object with wrong counts into a stored v1 entry, digest untouched | Loads; `summary` is the recomputed one; the key is absent after the next save | `storedToAnalysis`, `analysisToStored`, `summarizeAnalysis` |
| D2 | Alter a finding message in a v1 entry, keep the digest | `analysis_corrupted` | frozen v1 validation + v1 digest check |
| D3 | Alter a finding message **and** recompute the v1 digest | Accepted (documents the non-authenticating boundary) | decision 7 |
| D4 | Set an unknown `resolution` value with a recomputed digest | `analysis_corrupted` | v1 and next-version vocabularies |
| D5 | `settings: { maxFiles: "lots", maxTotalBytes: -1, … }` with a recomputed digest | `analysis_corrupted` (today: accepted) | settings validation |
| D6 | Two entries with the same representation key (`analysisId` + entry version), both otherwise valid | `analysis_corrupted` naming the id, the entry version and both positions (today: last wins silently) | duplicate detection before the `Map` |
| D7 | Envelope at the assigned envelope version, entries at the assigned entry version — the pair the matrix declares — valid | Loads with no migration and no write | new-version path |
| D8 | Envelope at the assigned envelope version, one entry at a version the matrix does not pair with it (for example `schemaVersion: 1` when that pair is not declared), and no supported mechanism identifies the pair as newer | `analysis_corrupted` (undeclared pair, no supported evidence that it is newer) | decision 6, undeclared-pair rows |
| D8b | Same as D8, but the entry version exceeds this build's known maximum, or carries a forward-compatibility signal this build already understands | `analysis_unsupported_schema` (an upgrade instruction; the pair is not validated) | decision 6, compatibility-failure rule |
| D9 | Envelope `schemaVersion: 99` | `storage_unsupported_schema` | envelope check |
| D10 | Envelope missing, `null`, `"1"`, `1.5` | `analysis_corrupted` | `detectVersion` policy |
| D11 | Envelope v1 document, all entries valid v1 | A derived representation is appended **in memory** beside each untouched v1 entry without the v1 entry appearing as a second analysis; ids, timestamps and file content preserved; the derived digest differs from the v1 digest; the v1 entry's content and recorded digest are unchanged and still verify; `listByProject` returns one analysis per id; save is not rejected as `analysis_immutable`; the file is unchanged until a save | steps 1–9 and the representation lookup |
| D12 | Envelope v1 entry with `language: 'python'` and a valid-looking v1 digest | `analysis_corrupted` (v1 vocabulary is frozen) | `ANALYSIS_LANGUAGES_V1` |
| D13 | v1 entry whose recorded digest was computed over a **non-canonical input** (for example extensions hashed unsorted, or an extra key folded into the hash), so the digest cannot be reproduced from the canonical form | `analysis_corrupted` — the digest is over canonical JSON and is not recomputed under a looser rule | frozen v1 normaliser + `analysisContentDigest` |
| D14 | A `.py` file declaring `# coding: cp1251` (outside the allowlist) whose ASCII body contains a `def` and an `import pkg.mod`; a second file with a UTF-8 BOM plus `# coding: latin-1` | Both recorded (path, size, digest) with **zero** declarations and **zero** imports, one `VB006` `warning`/`conditional` finding each, and no `ImportEdge` at all | encoding gate before extraction (decision 4) |
| D15 | A `.py` file whose tree contains an `ERROR`/`MISSING` node while other lines are valid, including a resolvable `from pkg import mod` | Zero declarations and zero imports for that file; one `VB001` `warning`/`conditional` finding; no `resolved-relative` edge, therefore no architecture edge | partial-tree policy (decision 10) |
| D16 | A save that would persist an appended derived entry, with the temporary-file write forced to fail | `storage_write_failed`; the document on disk byte-identical to before (v1 sources and any already-persisted derived entries unchanged, none added); `listByProject` still returns one analysis per id; no `.tmp` left (or, if cleanup fails too, only a `.tmp`); a later save succeeds and appends the derived entry once | `#writeToDisk` + `save` ordering (decision 9) |
| D17 | The same save with **rename** forced to fail, retried several times | `storage_write_failed`; disk unchanged; in-memory map unchanged (no entry added); a following successful save writes the complete document once, with **exactly one** derived entry per analysis — no duplicate representation from the retries — no lost v1 entry and no lost record | decision 9, append idempotence (step 9) |
| D18 | `fromPath: app.py`, paths `src/myapp/__init__.py`, `src/myapp/core.py`, import `myapp.core` (acceptance requirement for the future resolver; it cannot run today because no resolver exists) | Resolver status `unknown-root` → domain `unresolved-root`; no `resolvedPath`; no architecture edge. A genuinely absent name (`requests`) stays `external`; neither becomes `unresolved-relative` | resolver → domain mapping (decision 8) |
| D19 | A valid v1 entry whose stored `files`/`declarations`/`imports`/`findings`/`supportedExtensions` arrays are permuted, digest left as recorded | The **original recorded v1 digest still verifies** — the frozen v1 normaliser sorts those arrays before hashing, so a permitted permutation is not a content change and preserves the original v1 digest. Migration **appends a derived entry** with a **newly computed digest for the new version**, because `schemaVersion` is hashed and changes, while the v1 entry is left in place. The v1 and derived digests are never expected to be equal and are never compared with each other: the v1 digest is the pre-derivation check and the lineage value, the derived digest is the derived record's current digest. Re-saving serialises the already-ordered v1 entry — the existing normalise-on-read behaviour, not the migration changing a record — and appends exactly one derived entry; the recorded v1 digest still verifies | frozen v1 normaliser (permitted reordering) |
| D20 | Cancel a parse of a fixed, checked-in Python fixture using a deliberately small, explicit step budget (not the production proposal) chosen so the fixture demonstrably reaches it under the pinned runtime; the fixture and its expected callback count are recorded. The callback asserts every invocation and returns literal `true` when the configured threshold is reached; then call `reset()`, parse a second file and re-parse the first | The callback count reaches the configured threshold (the test asserts the counter equals the budget at cancellation); `parse` returns `null` at budget exhaustion; the run reports `analysis_limit_exceeded`; **no `VB001`** and no partial analysis result are produced; the parses after `reset()` each match a fresh parser's tree (same structure, no `ERROR` attributable to the aborted parse), proving the next parse is independent. This tests budget exhaustion only; it is not a hard timeout and not a CPU-time guarantee | cancellation + `reset()` (decisions 3, 10.2) |
| D21 | Parser/environment failures kept distinct: (a) grammar loading — invalid grammar WASM and a missing grammar file; (b) ABI incompatibility — a genuinely rebuilt incompatible grammar artifact (a patched version field may document the runtime guard but is not sufficient proof); (c) runtime initialization — missing and invalid runtime WASM rejected by `Parser.init`, with each scenario executed in a fresh Node.js process so cached `Parser.init()` state cannot hide the failure; (d) runtime parse failure — a `parse` call that throws. Add repository-level integration coverage that drives parser initialization and runtime parse failures through the analysis runner and repository boundary | `analysis_parser_failure` in every case; **no `VB001`**; no tree is used and no partial analysis result is produced; no analysis record is persisted for the failed run. Grammar loading, ABI incompatibility, runtime initialization and runtime parse failures remain distinct triggers: initialization cases are testable before any file is parsed, runtime parse failures during a parse | parser initialization, language loading, the parse call and the persistence boundary (decision 10.3) |
| D22 | A checked-in v1 fixture (specified below) canonicalised by the frozen v1 normaliser; the expected digest `36c3084b405194a16122df4c6d84a01a7d57740e684cfb2b4b2dd6d5b68c0028` is stored as a literal in the test source | The normaliser reproduces the literal exactly, with no ordering, escaping or key-order drift; the expected value is never computed from the implementation under test at run time and never regenerated dynamically | frozen v1 normaliser (`normalizeAnalysisContentV1`) + v1 canonical JSON ordering |

D13 and D19 are complementary on purpose: reordering of the arrays the canonical form
sorts is permitted and must not change the digest (D19), while a digest computed over a
different canonical layout is a mismatch (D13). Neither test changes the frozen v1
rules, and D16/D17 require a failure-injection seam that the repository does not have
today (see Open questions).

**D22 fixture and the source of its digest.** The fixture is one v1 `AnalysisContent`:
`schemaVersion: 1`, `analyzerVersion: "1.0.0"`, `projectId: "prj_frozen_v1"`,
`projectRevision` a 40-character `c` hex string; settings
`{ supportedExtensions: ["ts", "js"], maxFiles: 3, maxTotalBytes: 4096,
maxFileBytes: 2048, maxSourceFiles: 2 }` with the extension list deliberately unsorted;
two `typescript` files supplied in reverse path order — `src/b.ts` (size 12, digest
`"b"` × 64, one `static` import of `./a` at 3:1 with `typeOnly: false`, resolving to
`src/a.ts`) and `src/a.ts` (size 5, digest `"a"` × 64, no declarations or imports).
`src/b.ts` declares, in the original input order, `function zeta` at 2:1 with
`exported: true` first, then `class Alpha` at 1:1 with `exported: false`; normalisation
orders them `class Alpha` (1:1) followed by `function zeta` (2:1). Two findings come
in reverse rule order, both `warning`/`conditional` on `src/b.ts`: `VB002` at 3:1 with
message `Import specifier could not be read statically.` and evidence `./a`, then
`VB001` with no location, message
`File contains a syntax node the parser could not interpret.` and evidence `ERROR`.

Its expected digest, **`36c3084b405194a16122df4c6d84a01a7d57740e684cfb2b4b2dd6d5b68c0028`**,
was captured from the original v1 implementation — not from the frozen copy, which does
not exist yet, and not from any code implementing a later schema version:
`analysisContentDigest` over the normalised fixture in `src/domain/analysis.ts`
(`ANALYSIS_SCHEMA_VERSION = 1`, blob
`a4efe2e6f0f387893bfcfd640fff3438488991e3`) as merged on `main` at
`bed3f52a136d4b46d0361b3eee4c8cc2b3f21f3a`. The value was produced identically in
three independent processes, so the literal is reproducible from the fixture
description. The fixture and the literal **must be checked in as data when D22 is
implemented**; as of this ADR they are not yet in the repository. The test may not
derive the expected value from `normalizeAnalysisContentV1` or from any code
implementing a later schema version.

Additional verification required before activation (not migration tests): parser probe
on Node 22.18.0 exactly; grammar and runtime hash mismatch → `analysis_parser_failure`;
language name assertion; an incompatible `abiVersion` from a genuinely rebuilt grammar
artifact throwing at `setLanguage` rather than producing a tree (D21), with a
memory-patched version field used only to demonstrate the runtime guard; `Parser.init`
failure with missing and invalid runtime WASM; a runtime parse exception; cancellation
returning literal `true` → `null` →
`analysis_limit_exceeded`, and a clean tree after `reset()`; `undefined`/`false`/string
returns not cancelling; cookies on line 1, line 2 after a comment, line 2 after code
(ignored), inside a string (ignored), `# CODING:` (ignored); BOM + UTF-8 cookie, BOM +
conflicting cookie, declared `utf-16` in ASCII bytes, UTF-16LE bytes with BOM (noting
that most such files are refused by the analyzer path's NUL rule before the Python decoder
runs); `unknown-root` → `unresolved-root` with no edge and no `resolvedPath`;
`ambiguous` → `ambiguous`; `implicitPaths`/`itemCandidates` never becoming edges; and
the JavaScript/TypeScript digest freeze
(`b155ad91a377dd900e17e6e50eabdcf598599efee76f67239ba70901aa970376`) still passing.

## Consequences

- **If** the unified schema-evolution decision assigns a compatible version, recording
  Python analyses requires that analysis record version and an envelope whose declared
  compatibility matrix accepts it — the two numbers need not be equal. A v1 build
  meeting such a file cannot read it. When the envelope version moved it reports
  `storage_unsupported_schema`; when the envelope is supported and the pair is declared
  but its validator is unavailable, or the pair is undeclared but this reader can
  already identify it as newer, it reports `analysis_unsupported_schema`; an undeclared
  pair with no supported evidence that it is newer is `analysis_corrupted`. In no case
  is the evidence treated as editable or silently downgraded. Which numbers those are,
  and which pair is declared, remain deferred (decision 5); this ADR allocates none.
- **If that decision assigns no new version**, v1 remains the only recorded format and
  the only declared pair is `(v1, v1)`. Python's `python` language value,
  `unresolved-root` and `ambiguous` are then not recordable at all, the migration in
  decision 5 does not apply, no existing analysis is rewritten, and Python analysis
  cannot be activated. That branch is a valid outcome of the unified decision, not a
  failure of this ADR; it simply leaves this ADR's Python vocabulary as unactivated
  future work.
- In the assigning branch, every existing analysis gains a derived representation in
  memory on first read, and that representation is appended beside the untouched v1
  entry on the next save once the migration is implemented. Ids, project revisions,
  files, findings and timestamps are preserved; the derived record has its own digest
  and the v1 entry keeps its own, with neither standing in for the other (decision 5).
  No ordinary analysis record becomes editable: append-only and `analysis_immutable`
  still apply, and no representation replaces another.
- The analysis document roughly doubles in size for migrated analyses, because both
  representations are stored. That is the accepted cost of keeping the original
  verifiable; compaction is not authorized by this ADR (see Compatibility).
- A document containing a derived representation is not readable by a v1 build. It
  reports `storage_unsupported_schema` if the envelope version moved,
  `analysis_unsupported_schema` if the pair is declared without an available validator
  or is undeclared but identifiable as newer by a mechanism this reader already
  supports, and `analysis_corrupted` for an undeclared pair with no such evidence. The
  original v1 entries remain in the file, but reading only them is not a supported
  downgrade.
- The analysis document gains a stricter read path: settings counters are validated,
  duplicate representation keys are refused, lineage records must resolve, and entry
  versions this build can already identify as newer stop being reported as corruption.
  A previously "readable" hand-edited file may now be refused; that is the
  intended direction.
- Python adds a second parser generation to the recorded `analyzerVersion`. A change in
  grammar or runtime version changes what is extracted, which is why the version is part
  of the snapshot and its digest.
- The vendored grammar becomes a maintained asset: upstream upgrades are a reviewed
  change with a new hash, a new provenance entry and a re-run of the parser tests.
- WASM parsing is slower than the TypeScript compiler path and allocates outside the
  heap VOLDBASE controls; large Python projects pay that cost, bounded only by the
  existing input limits and the proposed step budget.
- Python findings are deliberately weaker claims than TypeScript's: `VB001` is a
  warning with `conditional` certainty, so a Python file with a parse problem cannot be
  read as "this project is broken".
- In the assigning branch, `unresolved-root` and `ambiguous` appear in the stored
  vocabulary and in JSON output, so downstream consumers (architecture, future
  reports) must treat them as "no edge", not as errors. If no version is assigned they
  are never recorded (decision 8).
- A file whose declared encoding is unsupported or contradictory is recorded but not
  extracted: it contributes a conditional `VB006` finding and no declarations or
  imports. A file containing a NUL byte is not in this category: the shared analyzer
  path rejects it with `analysis_unsupported_source` before the Python decoder runs, and it
  is never recorded as an unsupported-encoding file. Reports must read that finding,
  because the empty lists alone do not mean "empty module".
- A file whose tree contains `ERROR`/`MISSING` nodes loses all of its declarations and
  imports, not just the affected region. That is a deliberate trade of recall for the
  guarantee that partial parsing cannot fabricate a dependency.

## Open questions

**Established by experiment (not assumptions).**

- `web-tree-sitter@0.27.2` loads the vendored Python grammar (ABI 15, minimum compatible
  13) and parses Python on **Node 26.13.1**; `Parser.init` ≈ 10 ms; 274 node types.
- Cancellation requires the progress callback to return literal `true` (then `parse`
  returns `null`); `undefined`, `false` and strings do not cancel; `reset()` after a
  cancelled parse yields a clean tree; `currentOffset` is UTF-16LE bytes
  (`2 × (length − 1)` maximum observed).
- The stored record has no `summary`; an injected one is inert and dropped on write.
- A stored semantic alteration with a recomputed digest is accepted; unknown
  resolutions and invalid settings were the reachable false-acceptance cases.
- CPython 3.12.3 cookie behaviour: line 1 always; line 2 only after a blank or comment
  line; `# CODING:` is not a cookie; a cookie inside a string literal is not a cookie; a
  BOM with a non-UTF-8 cookie is a `SyntaxError`.
- Parser failure modes (Node 26.13.1): malformed grammar bytes and a missing grammar
  path throw from `Language.load`; missing or invalid runtime bytes reject
  `Parser.init`; an ABI version outside 13–15 throws from `setLanguage` (probed by
  patching the loaded version field; a genuinely incompatible grammar artifact remains
  untested); a deleted parser throws `RuntimeError` from `parse`; none returns a tree.
  A 12-character input invoked no progress callback, so no callback-count budget could
  cancel it.
- Package metadata: both packages MIT; `web-tree-sitter@0.27.2` declares no `engines`
  and has `type: module`.

**Requires implementation-time verification (do not treat as settled).**

- Which version numbers the unified schema-evolution decision assigns to the analysis
  schema and to the storage envelope, which compatibility pairs it declares (including
  any pair whose two numbers differ), and how it schedules the recorded-format changes
  in decision 5's scope.
- Whether the parser and grammar actually work on **Node 22.18.0** exactly — never
  exercised; CI floats `22.x`. A pinned job is required before activation.
- The correct step-budget value: 250,000 callbacks per file is a proposal, not a
  measurement of acceptable latency or of worst-case adversarial input.
- Worst-case parse time and memory for hostile Python input, including deeply nested
  expressions, on the minimum supported Node version. No hard bound is claimed.
- Whether node 22's WebAssembly feature set accepts the same ABI 15 module without
  flags.
- The exact codec allowlist implementation: WHATWG label aliasing
  (`iso-8859-1` → windows-1252) must be resolved before `cp1252` and `iso-8859-1` can
  both be supported; non-ASCII bytes before the cookie keyword need a test.
- How a future version should represent a file that was deliberately not extracted
  from (unsupported encoding, partially recovered tree). Today the only carrier is a
  finding plus empty lists; a per-file status field would be a schema change of its
  own. Cancellation is not part of this question: it aborts the run with `analysis_limit_exceeded` and
  produces no persisted per-file record.
- Whether the whole-file loss on partial trees is acceptable in practice, or whether
  per-subtree extraction with an explicit certainty marker on `ImportEdge` is worth a
  later schema version.
- The failure-injection seam needed for D16/D17: the repository has no hook for
  injected filesystem failures today, so adding one is an implementation decision, not
  something this ADR can assume.
- Read freshness under concurrent writers: `#load()` never re-reads once it holds a map,
  so another process's write is invisible to an already-loaded repository instance.
  Whether that matters for the CLI (one process per command) or needs invalidation is
  undecided; nothing here claims reads are fresh.
- Whether `VB001` as `warning`/`conditional` is the right presentation for Python, or
  whether parse problems need a dedicated rule id. This needs a corpus of real files,
  not intuition.
- Whether `VB005`/`VB006` are the right rule ids and whether `ambiguous` needs its own
  finding in some contexts.
- How the Python extractor should set `Declaration.exported`: the working decision is
  `false` for every Python declaration (the language has no export modifier, and
  `__all__`/star-import rules are runtime facts), but a `visibility` field may be a
  better answer and would be a later schema decision.
- Whether `implicitPaths`/`itemCandidates` ever belong in the snapshot, and with what
  edge semantics — deliberately out of scope for a new version.
- Whether a future storage version should ever permit mixed entry versions (currently:
  no), and what would justify it.
- The concrete replacement parser if `web-tree-sitter` is abandoned: decision 2
  records the removal path through the `SourceFrontEnd` seam, but which alternative
  WASM binding or parser fills it has not been evaluated.
- Where the lineage record of a derived representation is carried (inside the derived
  entry's hashed content, a sibling field outside it, an envelope-side record, or
  another shape), and how an explicit representation-scoped read exposes the original
  v1 entry without turning it into a second analysis in any default projection —
  required by decision 5, assigned by the unified schema-evolution decision, and not
  chosen here.
- Whether the unified schema-evolution decision will introduce any new representation
  pair by (a) increasing a version number, (b) specifying a forward-compatibility
  signal, or (c) both, and, if (b), what that signal is and how an older build
  evaluates it without validating or partially reading the unknown pair. ADR-0021
  invents no such signal and forces no version increase. Given the existing
  architecture, such a signal is only feasible if it is part of a format or contract
  older readers already understand; otherwise those readers cannot evaluate it and
  must not be claimed forward-compatible.
- Whether older representations may ever be compacted away once their derived
  representation has been verified, and what evidence such a compaction would have to
  retain. Not authorized here; ADR-0006 defers retention and compaction.
- Whether a v1 build should ever be able to read only the v1 entries of a document that
  also holds derived representations. This ADR refuses that as a partial read, but the
  question is not closed permanently.
- Whether a wall-clock safety valve is worth its nondeterminism, and if so, where it is
  recorded.
