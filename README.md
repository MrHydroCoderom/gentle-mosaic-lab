# gentle-mosaic-lab

![CI](https://img.shields.io/github/actions/workflow/status/MrHydroCoderom/gentle-mosaic-lab/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/MrHydroCoderom/gentle-mosaic-lab?color=blue) ![Version](https://img.shields.io/badge/version-2.2.9-green)

gentle-mosaic-lab is a command-line tool for processing and transforming text files with configurable pipelines. It reads input files, applies line-by-line transformations (trim, uppercase, line numbering), and writes results with colored, structured terminal output via Rich. Supports YAML configuration files and verbose logging mode.

## Features

- Full type annotations with mypy/pyright compatibility
- Rich terminal output with colored, structured formatting and progress indicators
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Pytest test suite with coverage for core processing logic
- Cross-platform: tested on Linux, macOS, and Windows
- Click-based CLI with --input, --output, --config, and --verbose options
- Stdin support for piping: `cat data.txt | gentle-mosaic-lab --output -`

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install gentle-mosaic-lab
# or
pipx install gentle-mosaic-lab
# or from source
git clone https://github.com/MrHydroCoderom/gentle-mosaic-lab.git
cd gentle-mosaic-lab && pip install -e .
```

## Usage

```bash
# Process a file with default settings
gentle-mosaic-lab --input data.txt --output result.txt

# Use a YAML config file and verbose logging
gentle-mosaic-lab --config config.yaml --verbose

# Pipe from stdin
cat data.txt | gentle-mosaic-lab --output -

# Show help and version
gentle-mosaic-lab --help
gentle-mosaic-lab --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
gentle-mosaic-lab/
├── src/gentle_mosaic_lab/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maria ali.
