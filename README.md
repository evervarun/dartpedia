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

Run the example from the `command_runner/` directory:

```sh
cd command_runner
dart run example/command_runner_example.dart
dart test
```

Run tests from the `wikipedia/` directory:

```sh
cd wikipedia
dart test
```
