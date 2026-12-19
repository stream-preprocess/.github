# Stream Preprocess

A collection of composable PHP stream preprocessing packages.

PHP allows only one stream wrapper per protocol (`file://`) at a time. Tools such as AOP frameworks, mutation testers, instrumentation libraries, and `final`-stripping utilities often need to intercept PHP file reads, which causes them to overwrite each other when each registers its own wrapper. Stream Preprocess provides a shared `file://` read-preprocessing pipeline so multiple tools can compose their transformations in deterministic priority order without modifying files on disk.

## Packages

| Package | Description |
| --- | --- |
| [stream-preprocess/pipeline](https://github.com/stream-preprocess/pipeline) | Core `file://` stream wrapper, preprocessing stages (`before`, `middleware`, `transform`), path patterns, and priority ordering (`Macro`, `Normal`, `Instrument`, `Final`). Requires PHP 8.3+ with no external dependencies. |
| [stream-preprocess/php-parser-bridge](https://github.com/stream-preprocess/php-parser-bridge) | Shared, lazily parsed PHP AST integration for the pipeline, backed by `nikic/php-parser` 5 (experimental shared AST protocol). |
| [stream-preprocess/unfinal](https://github.com/stream-preprocess/unfinal) | Pipeline transformer that removes `final` modifiers from PHP classes, methods, and constants using either a shared AST or PHP's tokenizer. |

## Monorepo & Documentation

All packages are developed in the [stream-preprocess/stream-preprocess](https://github.com/stream-preprocess/stream-preprocess) monorepo and distributed as individual repositories.

- [Architecture](https://github.com/stream-preprocess/stream-preprocess/blob/master/docs/architecture.md) — package relationships, composition model, and ecosystem direction
- [Contributing](https://github.com/stream-preprocess/stream-preprocess/blob/master/CONTRIBUTING.md) — development setup and checks
