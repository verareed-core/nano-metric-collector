# nano-metric-collector

> Lightweight Python CLI utility (37857f) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/verareed-core/nano-metric-collector.git
cd nano-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "charlie, prism, ledger"
metric-collector --verbose
```

## Highlights

- Build `0.2.9` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 verareed-core.
