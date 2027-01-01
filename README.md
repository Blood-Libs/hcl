# hcl

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/hcl/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/hcl/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/hcl@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/hcl/](https://blood-libs.github.io/hcl/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.705 ms | 1.504 ms | **Blood 2.13× faster** |
| WASM32 `Oz` gz | 65.0 KiB | 108.7 KiB | -40% |
| Native ELF / RSS | 317.9 KiB / 1936 KiB | 643.6 KiB / 2480 KiB | -51% ELF |
| LLVM Tests | 41/41 passed (1.40s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood **HCL2** (HashiCorp Configuration Language — Terraform, OpenTofu, Vault, Nomad, Packer) lexer, parser, typed AST, expression & template evaluator, JSON converter, and canonical `terraform fmt`-style formatter.

- **Pure & sandbox-safe:** `caps: []`, `0 unsafe`, zero external dependencies, HashDoS-resistant maps (`std.SecureMap`), and anti-DoS nesting depth bounds (`MAX_DEPTH = 128`).
- **Portable:** runs identically on native targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Inspired by:** [`martinohmann/hcl-rs`](https://github.com/martinohmann/hcl-rs) (`v0.20.4`).

## Installation

Add `hcl` to your Blood package:

```sh
blood pkg add github:Blood-Libs/hcl@v0.1.0
```

## Quick Start

### Parse an HCL2 / Terraform configuration

```blood
let tf: str = "resource \"aws_s3_bucket\" \"logs\" {\n  bucket = \"prod-logs\"\n  acl    = \"private\"\n}\n"
let body: hcl.Body = hcl.parse_body(tf)?
```

### Evaluate expressions, templates, heredocs, and convert to JSON

```blood
let ctx: hcl.Context = hcl.Context.new()
ctx.declare_var("env", hcl.Value.Str("prod"))
ctx.declare_var("ports", hcl.eval_expr_str("[80, 443]", ctx)?)

let src: str = "service = upper(env)\nports   = [for p in ports : p if p > 0]\n"
let val: hcl.Value = hcl.eval_str(src, ctx)?
let json: str = val.to_json_str()
```

### Evaluate standalone templates with strip markers

```blood
let ctx: hcl.Context = hcl.Context.new()
ctx.declare_var("items", hcl.eval_expr_str("[\"time\", \"code\", \"sweat\"]", ctx)?)

let tmpl_src: str = "Bill:\n%{ for item in items ~}\n- $${item}\n%{ endfor ~}\n"
let rendered: str = hcl.eval_template_str(tmpl_src, ctx)?
```

### Register custom functions

```blood
priv fn double_int(args: Vec<hcl.Value>, span: hcl.Span) -> Result<hcl.Value, hcl.EvalError> {
    if args.len() != 1u64 {
        return .Err(hcl.EvalError.new(.FuncError, span, "expected 1 argument"))
    }
    match args[0u64] {
        .Int(n) => .Ok(hcl.Value.Int(n * 2)),
        _ => .Err(hcl.EvalError.new(.TypeMismatch, span, "expected integer")),
    }
}

let ctx: hcl.Context = hcl.Context.new()
ctx.declare_func("double", double_int)
let out: hcl.Value = hcl.eval_expr_str("double(21)", ctx)? // Value.Int(42)
```

### Format in canonical `terraform fmt` style

```blood
let raw: str = "a = 1\nlonger_name = 2\nresource \"aws_instance\" \"web\" {\n  ami = \"ami-123\"\n  instance_type = \"t3.micro\"\n}\n"
let formatted: str = hcl.format_str(raw)?
```

Output:

```hcl
a           = 1
longer_name = 2

resource "aws_instance" "web" {
  ami           = "ami-123"
  instance_type = "t3.micro"
}
```

## Public API Overview

- **Lexing:** `hcl.lex`, `hcl.lex_with_options`, `hcl.lex_template`, `hcl.lex_template_with_options`
- **Parsing:** `hcl.parse_body`, `hcl.parse_body_with_options`, `hcl.parse_expr`, `hcl.parse_expr_with_options`, `hcl.parse_template`, `hcl.parse_template_with_options`
- **Evaluation:** `hcl.Context`, `hcl.eval_body`, `hcl.eval_body_to_value`, `hcl.eval_expr`, `hcl.eval_template`, `hcl.eval_str`, `hcl.eval_expr_str`, `hcl.eval_template_str`, `hcl.hcl_to_json_str`
- **Values & JSON:** `hcl.Value`, `hcl.HclObject`, `Value.to_json_value`, `Value.from_json_value`, `Value.to_json_str`, `Value.from_json_str`
- **Formatting:** `hcl.format_body`, `hcl.format_body_with_options`, `hcl.format_expr`, `hcl.format_expr_with_options`, `hcl.format_template`, `hcl.format_value`, `hcl.format_str`, `hcl.FormatOptions`
- **Identifiers & Markers:** `hcl.is_id_start`, `hcl.is_id_continue`, `hcl.is_ident`, `hcl.is_valid_object_key`, `hcl.is_templated`, `hcl.escape_markers`, `hcl.unescape_markers`

## Feature & Parity Matrix vs `martinohmann/hcl-rs`

| Area | Feature | Status |
|---|---|---|
| **Lexer** | Comments (`#`, `//`, `/* ... */`), spans `(start, end, line, col)` | Full |
| **Lexer** | Unicode & ASCII identifiers (`is_id_start` / `is_id_continue`) | Full |
| **Lexer** | Integers, floats, scientific exponents (`e`/`E`), strict escape validation (`\n`, `\r`, `\t`, `\"`, `\\`, `\uXXXX`, `\UXXXXXXXX`; rejects JSON-only `\b`, `\f`, `\/`) | Full |
| **Lexer** | Heredocs (`<<EOF`, indented `<<-EOF`, Unicode/tab dedent, prefix-safe delimiters, nested heredocs) | Full |
| **Lexer** | Template interpolation `${...}` and directives `%{if}`/`%{else}`/`%{endif}`/`%{for}`/`%{endfor}` with `~` strip markers and `$${`/`%%{` marker escaping | Full |
| **Parser & AST** | Bodies, duplicate attribute detection, labeled/nested/empty/one-line blocks | Full |
| **Parser & AST** | All expressions: literals, tuples, objects (`=`, `:`, ident/string/expr keys), traversals (`.attr`, `[expr]`, `.0`, `.*`, `[*]`), namespaced calls (`ns::fn(a, b...)`), unary (`-`, `!`), exact HCL2 binary precedence & left-associativity, ternary `? :`, tuple & object `for` (with `if` & grouping `...`) | Full |
| **Parser & AST** | Anti-DoS nesting & chained binary operator depth guard (`MAX_DEPTH = 128`) | Full |
| **Evaluator** | `Context` variables, lexical `for` scopes, custom `fn` callbacks, `eval_body` / `eval_body_to_value` / `eval_expr` / `eval_template` | Full |
| **Evaluator** | Template interpolation unwrapping (`"${expr}"` -> typed `Value`), quoted vs heredoc strip-marker semantics | Full |
| **Evaluator** | `AttrSplat` vs `FullSplat` semantics, lexicographic object key iteration, grouping `...` | Full |
| **Evaluator** | 40+ built-in Terraform/HCL functions (`lower`, `upper`, `trimspace`, `trim`, `trimprefix`, `trimsuffix`, `replace`, `split`, `join`, `format`, `substr`, `startswith`, `endswith`, `length`, `concat`, `compact`, `coalesce`, `coalescelist`, `merge`, `keys`, `values`, `lookup`, `contains`, `flatten`, `distinct`, `reverse`, `sort`, `element`, `zipmap`, `range`, `min`, `max`, `abs`, `ceil`, `floor`, `toset`, `tolist`, `tomap`, `tostring`, `tonumber`, `tobool`, `jsonencode`, `jsondecode`, lazy `try`, lazy `can`) | Full (exceeds `hcl-rs` built-ins) |
| **Evaluator** | `std.json.Value` conversion & `to_json_str` / `from_json_str` | Full |
| **Formatter** | Canonical `terraform fmt`-style `=` alignment, indentation, compact/dense/`prefer_ident_keys` options, strict escaping, idempotent round-trip | Full |
| **Lossless CST** | Comment/whitespace-preserving structural editing (`hcl-edit` `Decor`) | Not implemented (AST-based) |
| **Unicode NFC** | Canonical NFC string normalization during `==` and object key lookup | Not implemented (exact UTF-8 comparison) |
| **Regex `replace`** | Terraform `/pattern/` regex mode in `replace()` | Not implemented (literal substring replacement; zero external deps) |
| **Numeric Precision** | Arbitrary-precision `BigDecimal` arithmetic | Not implemented (`i64` + IEEE 754 `f64`, matching `hcl-rs`) |

## Known Limitations

1. **AST-based formatter (not comment-preserving CST):** Comments (`#`, `//`, `/* ... */`) are parsed and skipped during lexing; `format_body` emits canonical HCL2 without preserving original comments or manual blank lines.
2. **UTF-8 byte/scalar string equality:** String equality (`==`) and object key lookup compare exact UTF-8 strings rather than performing Unicode NFC normalization.
3. **Literal `replace()`:** To keep `caps: []` and zero external dependencies, the built-in `replace(s, sub, repl)` performs literal substring replacement rather than Terraform's `/regex/` syntax.
4. **Numeric range:** Numbers are represented as `i64` and finite `f64` (integers outside `i64` promote to `f64`, matching `hcl-rs`), rather than arbitrary-precision decimals.
5. **No Terraform graph/state engine:** `hcl` parses, evaluates, and formats HCL2 syntax; Terraform-specific resource dependency graphs, provider schemas, and remote state resolution are out of scope.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `martinohmann/hcl-rs` (`hcl-rs` 0.19.x) using identical fixtures, identical FNV-1a 64-bit output checksums (`7869690971240299855`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse and walk 40 realistic Terraform/HCL2 configuration documents (85 KiB: blocks, nested dynamic/lifecycle blocks, traversals, `for` comprehensions, templates, heredocs, expressions, and comments).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.705 ms/call | 1.504 ms/call | **Blood 2.13× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1936 KiB | 2480 KiB | -22% |
| **Native ELF binary** (stripped release) | 317.9 KiB | 643.6 KiB | -51% |
| **Release build time** (cold) | 1.9s | 11.9s | 6.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.427 ms/call | 2.123 ms/call | **Blood 1.49× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 212.6 KiB / **80.5 KiB** | 338.1 KiB / 132.6 KiB | -39% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 135.3 KiB / **65.0 KiB** | 229.2 KiB / 108.7 KiB | -40% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=41 executed=41 passed=41 failed=0 skipped=0 refused=0` (1.40s) | — | 0 failed, 0 refused |

> **Honest note:** Blood's single-pass lexer/Pratt parser is **2.13× faster natively** and **1.49× faster in WASM32** than `hcl-rs`, with 51% smaller ELF, 40% smaller `Oz` gzipped WASM (`65.0 KiB`), 22% lower RSS, and 6.3× faster cold build (`1.9s` vs `11.9s`).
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

## License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
