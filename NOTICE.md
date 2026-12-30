# Third-Party Notices and Attribution

This package (`hcl`) is an independent, clean-room implementation of an HCL2
(HashiCorp Configuration Language) lexer, parser, AST, expression/template
evaluator, and canonical formatter written in pure Blood (`v0.0.26`).

## Upstream Reference Studied

- **Project:** `hcl-rs` (`hcl-primitives`, `hcl-edit`, `hcl-rs`, `specsuite`, `testdata`)
- **Repository:** <https://github.com/martinohmann/hcl-rs>
- **Commit studied:** `820d4eb` (`820d4eb742601e55b7936d9eefa517f37a2c3395`, tags `hcl-rs-v0.20.4`, `hcl-edit-v0.10.3`)
- **Original License:** Dual-licensed under MIT License OR Apache License 2.0
- **Original Author:** Martin Ohmann and contributors

The grammar edge cases, operator precedence table, indented heredoc (`<<-`)
dedentation rules, template strip-marker (`~`) behavior, splat traversal
semantics, formatter escaping rules, and regression test cases were studied
from `martinohmann/hcl-rs` and re-implemented idiomatically in pure Blood
(`caps: []`, `0 unsafe`, zero external dependencies, `std.SecureMap` for
HashDoS resistance).

## Specification Reference

- **Specification:** HashiCorp Configuration Language (HCL) 2 Native Syntax Specification (`hclsyntax/spec.md`)
- **Repository:** <https://github.com/hashicorp/hcl>
- **License:** Mozilla Public License 2.0 (specification studied for behavioral conformance; no code copied)
