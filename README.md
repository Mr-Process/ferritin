<div align="center">

<img src="docs/banner.svg" alt="ferritin — A key-value store, a SQL table, one binary." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-38bdf8?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-38bdf8?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-38bdf8?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-38bdf8?style=flat-square)](https://novaterraventures.digital/ferritin/)

**A key-value store, a SQL table, one binary.**

Site: https://novaterraventures.digital/ferritin/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Opens a kv database, writes a key, reads it back, or runs a small bsqlite table demo with `sql`.

![ferritin running in a terminal](docs/screenshot.png)

## What it does

- `blood_data [DIR]` opens a kv database in DIR, puts `hello` -> `world`, reads it back, and closes.
- `blood_data sql DIR` creates a `notes` table, inserts `alpha` and `beta`, and selects them back in id order.
- Both paths run through the host's `provide` and write the value to stdout.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build -o blood_data_bin
```

## Usage

```sh
$ ./blood_data
world

$ ./blood_data sql /tmp/blood-data-sql-demo
1:alpha;2:beta;
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0`

## Originality

Only Blood demo that puts both the kv and bsqlite packages behind one command.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/ferritin/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
