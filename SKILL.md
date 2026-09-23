---
name: ruby
description: Applies general Ruby guidance outside framework-specific specialist skills. Use when reading, writing, or reviewing Ruby code that needs baseline language, object-model, error-handling, packaging, or tooling guidance.
---

# Ruby

Use this skill for baseline Ruby guidance that sits below framework-specific specialist skills.
It covers Ruby version expectations, object and file organization, idiomatic language usage, error handling, packaging, and validation.

Load only the references that matter for the task:

1. Read `references/toolchain.md` for Ruby version, Bundler, and packaging expectations.
2. Read `references/organization.md` for file layout, object boundaries, and dependency structure.
3. Read `references/language.md` for idiomatic Ruby APIs, blocks, collections, and method design.
4. Read `references/errors-and-concurrency.md` for exceptions, cleanup, and concurrency boundaries.
5. Read `references/tooling-and-validation.md` for dependencies, linting, formatting, and test expectations.
6. Read `references/sources.md` when Ruby technical decisions depend on external references, stdlib behavior, packaging rules, or current release support.
7. If framework-specific behavior is central to the task, treat the relevant specialist skill or project guidance as the source of truth and use this skill only for residual baseline Ruby questions.
8. If source selection, policy guidance, or general engineering tradeoffs are central to the task, pair this skill with `baseline:standards`.

## References

- `references/toolchain.md` - Ruby version, Bundler, and packaging expectations.
- `references/organization.md` - file layout, object boundaries, and dependency structure.
- `references/language.md` - idiomatic Ruby language and API guidance.
- `references/errors-and-concurrency.md` - exceptions, cleanup, and concurrency boundaries.
- `references/tooling-and-validation.md` - dependency management, linting, formatting, and tests.
- `references/sources.md` - primary Ruby, Bundler, and RubyGems sources.
