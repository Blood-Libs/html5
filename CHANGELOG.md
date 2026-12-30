# Changelog

All notable changes to `html5` (Blood) are documented in this file.

## [0.1.0] - 2026-12-30

### Added

- **Pure Blood `v0.0.26` WHATWG HTML5 implementation** (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- **Character Reference Engine (`entities.blood`):**
  - Complete 2,231-entry official WHATWG HTML5 named character reference table packed into flat read-only byte tables (~35 KB) with first-letter buckets and zero-allocation prefix-narrowing binary search.
  - All 93 two-codepoint entities, all 106 legacy semicolon-less entities, longest-match backtracking (`&notit;` vs `&notin;`), and WHATWG §13.2.5.73 attribute `=`/alphanumeric suppression.
  - Decimal (`&#...;`) and hexadecimal (`&#x...;`, `&#X...;`) numeric character references with the full Windows-1252 C1 replacement table (`0x80..=0x9F`) and U+FFFD replacement for NUL, surrogates, and out-of-range values.
- **Fast-Scan WHATWG HTML5 Tokenizer (`tokenizer.blood`):**
  - Pull-based tokenizer covering `Data`, `RCDATA` (`<title>`, `<textarea>`), `RAWTEXT` (`<style>`, `<xmp>`, `<iframe>`, `<noembed>`, `<noframes>`, `<noscript>`), `ScriptData` (normal, escaped, and double-escaped `<!-- <script></script> -->` states), `PLAINTEXT`, tags, attributes (double-quoted, single-quoted, unquoted, boolean, duplicate suppression), comments (`<!-->`, `<!--->`, `--!>`), bogus comments, `DOCTYPE` (`PUBLIC`/`SYSTEM`, `force_quirks`), and foreign `<![CDATA[...]]>`.
  - SIMD-accelerated scanning (`std.bytes.find_byte`, `find_byte2`, `find_byte3`) with zero-builder fast-slice paths for plain text, CRLF-free inputs, and already-lowercase tag/attribute names.
- **Flat-Arena DOM (`dom.blood`):**
  - Compact 4-byte `NodeId` (`Copy`) handles indexing into `Document { nodes: Vec<Node>, attrs: Vec<Attr> }` with intrusive `parent`/`first_child`/`last_child`/`prev_sibling`/`next_sibling` links and zero-copy `O(1)` amortized text-node coalescing.
  - Ergonomic iterative (stack-safe) navigation and query API: `tag_name`, `namespace`, `attrs_of`, `get_attr`, `has_attr`, `has_class`, `children`, `element_children`, `descendants`, `text_content`, `get_element_by_id`, `get_elements_by_tag_name`, `get_elements_by_class_name`, `html_element`, `head`, `body`, `title`.
- **WHATWG HTML5 Tree Builder (`tree_builder.blood`, `tables.blood`):**
  - All core WHATWG insertion modes (`Initial`, `BeforeHtml`, `BeforeHead`, `InHead`, `InHeadNoscript`, `AfterHead`, `InBody`, `Text`, `InTable`, `InTableText`, `InCaption`, `InColumnGroup`, `InTableBody`, `InRow`, `InCell`, `InSelect`, `InSelectInTable`, `InTemplate`, `AfterBody`, `InFrameset`, `AfterFrameset`, `AfterAfterBody`, `AfterAfterFrameset`).
  - Full DOCTYPE quirks-mode detection (`NoQuirks`, `LimitedQuirks`, `Quirks`), implied end tags, void elements, leading newline stripping (`<pre>`, `<listing>`, `<textarea>`), Noah's Ark formatting limit, full Adoption Agency Algorithm, table foster parenting, SVG/MathML foreign content with tag/attribute case adjustments, and HTML fragment parsing (`parse_fragment`).
  - Built-in anti-DoS protections (`max_depth = 512`, configurable `max_nodes`).
- **WHATWG §13.3 HTML5 Serializer (`serialize.blood`):**
  - `to_html`, `outer_html`, `inner_html`, and `write_html` using SIMD escaping for text and attributes, unescaped raw-text parents, void-element handling, and iterative stack-safe traversal.
- **Embedded CSS Selector Engine (`selector.blood`):**
  - `SelectorList.parse`, `doc.select`, `doc.select_one`, `doc.select_from`, and `doc.matches` with right-to-left matching for type, `*`, `#id`, `.class`, all 7 attribute operators (`[a]`, `=`, `~=`, `|=`, `^=`, `$=`, `*=`, with `i`/`s` flags), combinators (` `, `>`, `+`, `~`), selector lists (`,`), and structural/functional pseudo-classes (`:first-child`, `:last-child`, `:only-child`, `:nth-child(an+b)`, `:nth-last-child(an+b)`, `:first-of-type`, `:last-of-type`, `:only-of-type`, `:empty`, `:root`, `:not(...)`, `:is(...)`, `:where(...)`).
- **Test Suite:** 44 unit, conformance, regression, and `std.Tape` property/fuzz tests passing 100% on the Blood BIR VM with `0` lint findings.
