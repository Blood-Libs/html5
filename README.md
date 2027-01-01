# `html5` — Pure Blood WHATWG HTML5 Parser, Flat-Arena DOM, Serializer & CSS Selector Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/html5/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/html5/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/html5@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/html5/](https://blood-libs.github.io/html5/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.908 ms | 2.546 ms | **Blood 2.81× faster** |
| WASM32 `Oz` gz | 71.4 KiB | 189.9 KiB | -62% |
| Native ELF / RSS | 349.8 KiB / 2232 KiB | 1165.4 KiB / 3384 KiB | -70% ELF |
| LLVM Tests | 44/44 passed (0.80s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) implementation of the **WHATWG HTML5** tokenizer, tree builder, fragment
parser, flat-arena DOM, HTML5 serializer, and embedded CSS Selectors Level 3/4 matcher, inspired
by [`servo/html5ever`](https://github.com/servo/html5ever).

- **100% Pure & Portable:** `caps: []`, **0 `unsafe`**, **0 external dependencies** (standard
  library only), compatible with native LLVM builds, the Blood BIR VM, and freestanding
  `wasm32-unknown-unknown`.
- **Performance-First Architecture:**
  - **Flat-Arena DOM:** `Document { nodes: Vec<Node>, attrs: Vec<Attr> }` indexed by 4-byte `Copy`
    `NodeId(u32)` handles with intrusive sibling/parent links, zero pointer chasing, zero refcounting,
    contiguous attribute slicing, and `O(1)` amortized text-node coalescing.
  - **SIMD Fast-Scan Tokenizer:** uses `std.bytes.find_byte`, `find_byte2`, and `find_byte3` to
    bulk-copy clean text runs, skip `\r\n` preprocessing when no `\r` exists, and fast-slice
    already-lowercase tag/attribute names without intermediate builders.
  - **Complete 2,231-Entry Entity Table:** all official WHATWG HTML5 named character references
    packed into ~35 KB of static read-only byte tables with first-letter bucketing and
    zero-allocation prefix-narrowing binary search.
  - **Anti-DoS Hardened:** bounded nesting stack (`max_depth = 512`), configurable node budget
    (`max_nodes`), iterative stack-safe traversal/serialization, and `std.Tape` fuzz-verified for
    zero traps on arbitrary bytes.

## Installation

```sh
blood pkg add github:Blood-Libs/html5@v0.1.0
```

## Quick Start

### Parsing, DOM Navigation & CSS Selectors

```blood
let doc = html5.parse("""
<!DOCTYPE html>
<html lang="en">
  <head><title>Blood &amp; HTML5</title></head>
  <body>
    <div class="card featured">
      <a href="https://example.com/1">First</a>
      <a href="http://example.com/2">Second</a>
    </div>
  </body>
</html>
""")

assert doc.quirks_mode == .NoQuirks
assert doc.title() == .Some("Blood & HTML5")

let links = doc.select("div.card > a[href^='https']:first-child")?
assert links.len() == 1u64
assert doc.text_content(links[0u64]) == "First"
assert doc.get_attr(links[0u64], "href") == .Some("https://example.com/1")
```

### Malformed HTML Recovery (Adoption Agency & Foster Parenting)

```blood
// Misnested formatting tags reconstructed via WHATWG Adoption Agency Algorithm:
let d1 = html5.parse("<!DOCTYPE html><b>1<i>2</b>3</i>")
assert d1.inner_html(d1.body() ?? d1.root()) == "<b>1<i>2</i></b><i>3</i>"

// Non-table content inside <table> foster-parented before the table:
let d2 = html5.parse("<!DOCTYPE html><table><b>hi</b><tr><td>cell</table>")
assert d2.inner_html(d2.body() ?? d2.root()) == "<b>hi</b><table><tbody><tr><td>cell</td></tr></tbody></table>"
```

### Fragment Parsing & Serialization

```blood
let frag = html5.parse_fragment("<td>A<td>B", "tr")
assert frag.to_html() == "<td>A</td><td>B</td>"

let svg = html5.parse_fragment("<lineargradient/><rect width='10'/>", "svg")
assert svg.to_html() == "<linearGradient></linearGradient><rect width=\"10\"></rect>"
```

### Standalone Tokenizer & Entity Decoder

```blood
let tokens = html5.tokenize("<DIV class='a'>x &amp; &copy;</DIV>")
let decoded = html5.decode_entities("5 &lt; 10 &mdash; &#x1F600; &#128;")
// "5 < 10 — 😀 €"
```

### Untrusted Bytes & Custom Limits

```blood
let doc = html5.parse_bytes_with_options(raw_bytes, html5.ParseOptions {
    max_depth: 256u64
    max_nodes: 50000u64
    collect_errors: true
})
```

## Public API Overview

| Module | Key Public Types & Functions |
|---|---|
| `dom.blood` | `Document`, `Node`, `NodeId`, `NodeData`, `Attr`, `Namespace`, `QuirksMode`, `ParseOptions`; `Document.root`, `node`, `tag_name`, `namespace`, `attrs_of`, `get_attr`, `has_attr`, `has_class`, `parent`, `first_child`, `last_child`, `prev_sibling`, `next_sibling`, `children`, `element_children`, `descendants`, `text_content`, `get_element_by_id`, `get_elements_by_tag_name`, `get_elements_by_class_name`, `html_element`, `head`, `body`, `title` |
| `tree_builder.blood` | `parse`, `parse_with_options`, `parse_bytes`, `parse_bytes_with_options`, `parse_fragment`, `parse_fragment_with_options` |
| `tokenizer.blood` | `Tokenizer`, `TokenizerState`, `Token`, `TagToken`, `DoctypeToken`, `tokenize` |
| `entities.blood` | `EntityMatch`, `NAMED_ENTITY_COUNT` (`2231`), `decode_entities`, `decode_char_ref`, `match_named_entity`, `decode_numeric_codepoint` |
| `serialize.blood` | `to_html`, `outer_html`, `inner_html`, `write_html`, `Document.to_html`, `Document.outer_html`, `Document.inner_html` |
| `selector.blood` | `SelectorList`, `ComplexSelector`, `CompoundSelector`, `AttrSelector`, `AttrOp`, `Combinator`, `PseudoClass`, `SelectorError`; `SelectorList.parse`, `SelectorList.matches`, `Document.select`, `Document.select_one`, `Document.select_from`, `Document.matches` |

## Parity & Coverage vs WHATWG HTML5 / `servo/html5ever`

| Subsystem | Coverage | Notes |
|---|---|---|
| Named Character References | **2,231 / 2,231 (100%)** | All single & double codepoint entries, legacy semicolon-less entities, attribute `=`/alnum suppression |
| Numeric Character References | **100%** | Decimal, hex, Windows-1252 C1 (`0x80..=0x9F`), NUL/surrogate/overflow -> U+FFFD |
| Tokenizer States (§13.2.5) | **Full Core** | `Data`, `RCDATA`, `RAWTEXT`, `ScriptData` (+ escaped & double-escaped), `PLAINTEXT`, tags, attrs, comments (`<!-->`, `--!>`), bogus comments, `DOCTYPE`, foreign `CDATA` |
| Insertion Modes (§13.2.6) | **23 Modes** | `Initial`, `BeforeHtml`, `BeforeHead`, `InHead`, `InHeadNoscript`, `AfterHead`, `InBody`, `Text`, `InTable`, `InTableText`, `InCaption`, `InColumnGroup`, `InTableBody`, `InRow`, `InCell`, `InSelect`, `InSelectInTable`, `InTemplate`, `AfterBody`, `InFrameset`, `AfterFrameset`, `AfterAfterBody`, `AfterAfterFrameset` |
| Adoption Agency & Noah's Ark | **Full** | Outer=8 / inner=3 bounds, misnested formatting + block splitting, misnested `<a>`, 3-duplicate cap |
| Tables & Foster Parenting | **Full** | Implicit `<tbody>`/`<tr>`, `<caption>`, `<colgroup>`, whitespace-preserving `InTableText`, foster parenting before `<table>` |
| Foreign Content (SVG/MathML) | **Full** | 37 SVG tag adjustments, 58 SVG attr adjustments, MathML `definitionURL`, integration points, HTML breakout tags, foreign CDATA |
| Fragment Parsing (§13.4) | **Full** | Context-aware tokenizer state + insertion mode reset; returns fragment children directly under `doc.root()` |
| HTML5 Serialization (§13.3) | **Full** | SIMD escaping (`&`, `<`, `>`, `"`, U+00A0), raw-text parent preservation, void elements |
| CSS Selectors (L3/L4 core) | **Full Core** | Type, `*`, `#id`, `.class`, 7 attr ops (`i`/`s`), 4 combinators, `,`, `:first/last/only-child`, `:nth(-last)-child(an+b)`, `:first/last/only-of-type`, `:empty`, `:root`, `:not`, `:is`, `:where` |

## Known Limitations

- **Streaming / incremental chunk feeding:** parsing currently operates on a contiguous `str` or `[u8]` slice rather than an incremental push-chunk `TendrilSink` API.
- **Character encoding sniffing:** `parse_bytes` decodes UTF-8 lossily (`U+FFFD`); legacy non-UTF-8 encodings (e.g. Shift_JIS, Windows-1252 byte streams via `<meta charset>`) should be transcoded to UTF-8 before parsing.
- **Declarative Shadow DOM & `<template>` document fragments:** `<template>` children are stored directly under the `<template>` element node rather than in a separate inert `DocumentFragment` host.
- **CSS Selectors:** dynamic user-action pseudo-classes (`:hover`, `:focus`, `:checked`) and pseudo-elements (`::before`, `::after`) are out of scope for static DOM matching.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`3302835111903275671`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 45-html5 Benchmark Workload (WHATWG HTML5 Parse + Pre-Order DOM Tree Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.908 ms/call | 2.546 ms/call | **Blood 2.81× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2232 KiB | 3384 KiB | -34% |
| **Native ELF binary** (stripped release) | 349.8 KiB | 1165.4 KiB | -70% |
| **Release build time** (cold) | 3.2s | 7.3s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 2.040 ms/call | 3.733 ms/call | **Blood 1.83× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 225.8 KiB / **83.0 KiB** | 575.8 KiB / 187.7 KiB | -56% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 174.1 KiB / **71.4 KiB** | 454.3 KiB / 189.9 KiB | -62% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=44 executed=44 passed=44 failed=0 skipped=0 refused=0` (0.80s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.81× faster natively** (`0.908 ms` vs `2.546 ms`) and **Blood is 1.83× faster in WASM32** (-62% `Oz` gz), with `0 unsafe`, `caps: []`, -70% native ELF, and -34% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to
`servo/html5ever` (`1d731576b0b72ebdfc7a9a29cbf0562a24673e60`, `MIT OR Apache-2.0`).
