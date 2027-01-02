# `libzed::parsing` — Linear-Time ReDoS-Immune Regex Engine (AST, Thompson NFA & Compiled DFA)

`libzed::parsing` (`src/parsing/`) is a pure-Zed, linear-time regular expression engine with
**zero ambient capabilities (`PortCaps = []`)**. It compiles patterns into a flat AST (`RegexAst`),
a Thompson NFA (`RegexNfa`), and a byte-equivalence-compressed dual-table DFA (`RegexDfa`) with
strict compile-time budgets and zero backtracking.

Key design invariants:
- **Guaranteed linear-time `O(n)` matching (ReDoS-immune):** Strictly immune to catastrophic
  backtracking patterns such as `(a+)+b`, `(a|aa)+b`, and `a?^k a^k`. Compiled DFA matchers
  (`dfa_is_match_full`, `dfa_is_match`) run in `O(text.byte_len)` with **`0 B` heap allocation**
  in the inner loop.
- **Automatic Thompson lockstep NFA fallback:** When subset construction exceeds the DFA state
  cap (`DFA_CFG[#max_dfa_states] = 512`, returning `#dfaStateLimit`), high-level helpers
  (`regex_is_match_full`, `regex_is_match`, `regex_find`) seamlessly fall back to lockstep
  Thompson NFA simulation (`O(S * n)`).
- **Fail-closed syntax and complexity budgets (`RX_CFG`):** Enforces `#max_pat_len = 4096`,
  `#max_depth = 64`, `#max_repeat = 64`, `#max_states = 1024`, and `#max_classes = 128`, returning
  explicit `#syntaxError` or `#tooComplex` atoms instead of panicking or blowing up memory.
- **Supported syntax:** Literals, escapes (`\d`, `\w`, `\s`, `\D`, `\W`, `\S`, `\n`, `\t`, `\r`,
  metacharacter escapes), `.` wildcard, 256-bit character classes (`[abc]`, `[a-z]`, `[^...]`),
  grouping `(...)`, alternation `|`, quantifiers `*`, `+`, `?`, and bounded `{m}`, `{m,}`, `{m,n}`.

---

## 1. Quick Start — One-Shot Matching & Leftmost-Longest Search

For one-off checks, call `regex_is_match_full`, `regex_is_match`, or `regex_find` directly from
`src.parsing.regex_dfa_match`.

```zed
PortCaps = [];

import src.parsing.regex_dfa_match.{
    regex_find,
    regex_is_match,
    regex_is_match_full,
};

example_regex_oneshot() -> (bool, bool, int, int) {
    full_ok = match regex_is_match_full("[a-z]+-[0-9]{2,4}", "release-2026") {
        #syntaxError -> false,
        #tooComplex -> false,
        ok -> ok,
    };
    sub_ok = match regex_is_match("(cat|dog)s?", "two dogs ran") {
        #syntaxError -> false,
        #tooComplex -> false,
        ok -> ok,
    };
    (lo, hi) = match regex_find("[0-9]+", "order #4815 shipped") {
        #noMatch -> (-1, -1),
        #syntaxError -> (-1, -1),
        #tooComplex -> (-1, -1),
        span -> span,
    };
    (full_ok, sub_ok, lo, hi)
}
```

---

## 2. Pre-Compiled `RegexDfa` & Thompson `RegexNfa` Fallback

When matching the same pattern across many inputs, compile once with `regex_compile_dfa` (falling
back to `regex_compile_nfa` on `#dfaStateLimit`) to amortize compilation and run zero-allocation
`dfa_is_match` / `dfa_find` scans.

```zed
PortCaps = [];

import src.parsing.regex_ast_nfa.{regex_compile_nfa};
import src.parsing.regex_dfa_match.{
    dfa_find,
    dfa_is_match,
    dfa_is_match_full,
    nfa_is_match,
    regex_compile_dfa,
};

example_compiled_dfa(line: Utf8String) -> (bool, int) {
    pat = "ERR\\[[A-Z0-9_]+\\]: .+";
    match regex_compile_dfa(pat) {
        #syntaxError -> (false, -1),
        #tooComplex -> (false, -1),
        #dfaStateLimit -> match regex_compile_nfa(pat) {
            #syntaxError -> (false, -1),
            #tooComplex -> (false, -1),
            nfa -> (nfa_is_match(nfa, line), 0),
        },
        dfa -> {
            matched = dfa_is_match(dfa, line);
            _ = dfa_is_match_full(dfa, line);
            pos = match dfa_find(dfa, line) {
                #noMatch -> -1,
                (start, _) -> start,
            };
            (matched, pos)
        },
    }
}
```

---

## 3. Public API Reference

### High-Level & Compiled DFA / NFA Matchers (`src/parsing/regex_dfa_match.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `RegexDfa` | `struct { byte_to_ec, num_ec, full_trans, full_acc, full_states, search_trans, search_acc, search_states }` — dual anchored + unanchored compiled DFA with byte equivalence-class compression |
| `DFA_CFG` | Configuration map (`#max_dfa_states -> 512`, `#ht_cap -> 1024`, `#byte_count -> 256`, etc.) |
| `regex_compile_dfa(pattern)` | `-> RegexDfa \| #syntaxError \| #tooComplex \| #dfaStateLimit` |
| `dfa_is_match_full(dfa, text)` | `-> bool` — anchored full-string match in `O(n)`, `0 B` heap allocation |
| `dfa_is_match(dfa, text)` | `-> bool` — unanchored substring match in `O(n)`, `0 B` heap allocation |
| `dfa_find(dfa, text)` | `-> (int, int) \| #noMatch` — leftmost-longest byte span `(start, end)` |
| `nfa_is_match_full(nfa, text)` / `nfa_is_match(nfa, text)` | `-> bool` — lockstep Thompson NFA full-string / substring matchers |
| `nfa_find(nfa, text)` | `-> (int, int) \| #noMatch` — linear-time `O(S * n)` lockstep Thompson NFA leftmost-longest search |
| `regex_is_match_full(pattern, text)` / `regex_is_match(pattern, text)` | `-> bool \| #syntaxError \| #tooComplex` — compile + linear-time match with automatic NFA fallback |
| `regex_find(pattern, text)` | `-> (int, int) \| #noMatch \| #syntaxError \| #tooComplex` — compile + leftmost-longest search |

### Recursive-Descent AST & Thompson NFA Compiler (`src/parsing/regex_ast_nfa.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `RegexAst` | `struct { kinds, a0, a1, val, class_words, root }` — flat AST arena with 256-bit character classes |
| `RegexNfa` | `struct { kinds, out1, out2, arg, class_words, start, accept }` — flat Thompson NFA state machine |
| `RX_CFG` / `RX_AST` / `RX_NFA` | Budget limits (`#max_pat_len`, `#max_depth`, `#max_repeat`, `#max_states`, `#max_classes`), AST tags, and NFA state tags |
| `regex_parse_ast(pattern)` | `-> RegexAst \| #syntaxError \| #tooComplex` |
| `regex_compile_nfa(pattern)` | `-> RegexNfa \| #syntaxError \| #tooComplex` |
| `nfa_class_matches(class_words, cid, b)` | `-> bool` — tests byte `b` (`0..=255`) membership in character class `cid` |

### 256-Bit Character-Class & NFA Bitset Helpers (`src/parsing/regex_char_class.zed`)

| Function / Constant | Purpose |
|---|---|
| `RX_CH` / `RX_CLS_C` | ASCII character byte constants and 8 x 32-bit class geometry (`#clsWords -> 8`, `#wordBits -> 32`) |
| `cls_empty()`, `cls_set(bits, b)`, `cls_set_range(bits, lo, hi)`, `cls_invert(bits)`, `cls_or(a, b)`, `cls_matches(class_words, cid, b)` | 256-bit character-class bitset construction and membership testing |
| `is_shorthand(c)`, `esc_char(c)`, `cls_shorthand(code)`, `parse_class_item(pat, p)` | Escape & shorthand (`\d`/`\D`/`\w`/`\W`/`\s`/`\S`) decoding |
| `rx_fill_i`, `rx_bs_has`, `rx_bs_set`, `rx_bs_empty`, `rx_bs_eq_flat`, `rx_extract_bs` | Flat NFA state-set bitset operations for subset construction |

---

## 4. Submodule & Contents Map (`src/parsing/`)

| File | Role & Contents |
|---|---|
| `src/parsing/regex_char_class.zed` | 256-bit character-class bitset helpers, escape tables, and flat NFA bitset operations |
| `src/parsing/regex_ast_nfa.zed` | Recursive-descent regex parser (`RegexAst`) and Thompson NFA compiler (`RegexNfa`) with fail-closed budgets |
| `src/parsing/regex_dfa_match.zed` | Byte-equivalence-class subset construction (`RegexDfa`), `0 B` DFA matchers, Thompson NFA fallback, and top-level `regex_*` API |
| `src/parsing/regex_test.zed` | Unit tests, ReDoS linear-time immunity & NFA parity checks, and syntax/budget negative controls |
| `src/parsing/tests/regex_coverage_tests.zed` | Strict branch & edge-case coverage suite across char classes, repeats, `#dfaStateLimit` fallback, and epsilon cycles |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check both regex test suites
zedc check src/parsing/regex_test.zed
zedc check src/parsing/tests/regex_coverage_tests.zed

# Run both regex test suites
zedc test src/parsing/regex_test.zed
zedc test src/parsing/tests/regex_coverage_tests.zed
```
