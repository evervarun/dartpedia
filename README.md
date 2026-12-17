# Dartpedia

A Dart workspace for querying Wikipedia from the command line.

## Packages

- **`cli`** — Command-line application entrypoint (`bin/cli.dart`) with `help`, `search`, and `get-article` commands, plus file error logging.
- **`command_runner`** — Reusable CLI command-runner framework.
- **`wikipedia`** — Wikipedia API client and data models (`Article`, `SearchResults`, `Summary`).

## Getting Started

From the repository root:

```sh
dart pub get
```

## Usage

Run commands from the `cli/` directory:

```sh
cd cli
dart run bin/cli.dart help
dart run bin/cli.dart search <query>
dart run bin/cli.dart get-article <title>
```

## Running Tests

Run tests for a package (for example, `wikipedia`):

```sh
cd wikipedia
dart test
```
