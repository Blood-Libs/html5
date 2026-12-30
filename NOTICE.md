# Third-Party Notices and Attribution

This package (`html5`) is an independent, clean-room implementation of the WHATWG HTML Living
Standard tokenizer (§13.2.5), tree construction algorithm (§13.2.6), fragment parser (§13.4),
HTML5 serializer (§13.3), flat-arena DOM, and embedded CSS Selectors Level 3/4 matcher written
in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies,
compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `servo/html5ever`
- **Repository:** <https://github.com/servo/html5ever>
- **Commit studied:** `1d731576b0b72ebdfc7a9a29cbf0562a24673e60`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT (`LICENSE-APACHE`, `LICENSE-MIT`)
- **Original Copyright:**
  - Copyright (c) 2014-2017 The html5ever Project Developers (listed in `AUTHORS` of `servo/html5ever`, including Keegan McAllister, Simon Sapin, Patrick Walton, Manish Goregaokar, Josh Matthews, Adam Roben, and contributors)

Tokenizer state transitions, character reference decoding rules, the complete 2,231-entry WHATWG
named character reference table (`web_atoms/entities.rs`) and Windows-1252 C1 replacement table
(`web_atoms/lib.rs`), DOCTYPE quirks-mode prefix/match tables (`tree_builder/data.rs`), tag sets
(`tree_builder/tag_sets.rs`), adoption agency and foreign-content SVG/MathML adjustment tables
(`tree_builder/mod.rs`, `tree_builder/rules.rs`), HTML serialization escaping rules
(`serialize/mod.rs`), and regression/benchmark test inputs were studied from `servo/html5ever`
and re-implemented idiomatically in pure Blood with a flat-arena DOM and SIMD fast-scan loops.

## Standards Implemented

- **WHATWG HTML Living Standard** (<https://html.spec.whatwg.org/multipage/parsing.html>):
  - §13.2.3.5 Preprocessing the input stream
  - §13.2.5 Tokenization (including all 2,231 named entities and numeric character references)
  - §13.2.6 Tree construction (including active formatting elements, Adoption Agency Algorithm,
    table foster parenting, and SVG/MathML foreign content)
  - §13.3 Serializing HTML fragments
  - §13.4 Parsing HTML fragments
- **W3C CSS Selectors Level 3 / Level 4** (<https://www.w3.org/TR/selectors-4/>) — compound and
  complex selectors, attribute matchers, combinators, and structural/functional pseudo-classes.
