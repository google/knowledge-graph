# knowledge-graph

`knowledge-graph` provides `g`, a structural AST query and diff CLI written in
Rust — a structural `jq` for code, configuration, and Markdown.

> **Status:** This repository currently holds the initial staging skeleton ahead
> of uploading the full Rust source code and documentation.

## Overview

`g` parses source files into a uniform node tree and lets developers and AI
coding agents inspect only the structure or symbols they need:

- **Multi-language parsing:** Supports Rust, Go, Python, Java, Kotlin, C++,
  TypeScript, Dart, SQL, Starlark/BUILD, Protocol Buffers, JSON, YAML, TOML,
  textproto, and Markdown.
- **Structural outlines (`g o`):** Render compact hierarchical outlines of
  files and configuration trees at configurable depth.
- **Targeted extraction (`g c`):** Query and extract specific types, functions,
  fields, config keys, headings, or line-anchored nodes with composable path,
  kind, and regex/substring filters.
- **Node-level diffs (`g o d` / `g c d`):** Diff VCS revisions (Git, Jujutsu,
  Mercurial) by structural AST nodes rather than raw line hunks.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contributor license agreement (CLA)
and pull request guidelines.

## License

Apache License 2.0; see [LICENSE](LICENSE).

## Disclaimer

This is not an officially supported Google product.

Eligibility for the [Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) is determined by the [Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules).
