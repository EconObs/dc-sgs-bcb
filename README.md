[EN](./README.md) | [PT](./README.pt.md)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

# EconObs SGS BCB

**Minimal BCB SGS Data Collector**

A local-first Python collector for retrieving and preserving economic time series published by the Brazilian Central Bank (BCB).

Part of **EconObs — Financial Intelligence & Economic Observation**, an independent research initiative focused on automated economic data collection and reproducible observation.

## Features

- Retrieves historical economic time series from the BCB.
- Uses the official BCB SGS API.
- Supports collection by SGS series identifier.
- Preserves original API responses as JSON snapshots.
- Generates timestamped collection files.
- Includes automated tests using Python's standard `unittest` framework.
- Requires no third-party Python dependencies.

## Requirements

- Python 3.9+
- Internet connectivity (for data collection)
- No third-party Python dependencies

## Usage

Collect an SGS series:

```bash
PYTHONPATH=src python3 -m econobs_sgs.collector \
    --series-id 433 \
    --start 2026-12-01 \
    --end 2026-12-18
```

The `--series-id` argument identifies the economic indicator in the BCB SGS database.

The default series identifier is `26637`.

Dates must use the `YYYY-MM-DD` format.

### Command-line arguments

| Argument      | Required | Description                              |
| ------------- | -------- | ---------------------------------------- |
| `--series-id` | No       | SGS series identifier (default: `26637`) |
| `--start`     | Yes      | Initial date (`YYYY-MM-DD`)              |
| `--end`       | Yes      | Final date (`YYYY-MM-DD`)                |

## Testing

The project includes an automated test suite based on Python's built-in `unittest` framework.

Tests run locally without making HTTP requests to the BCB API or requiring internet connectivity.

### Run all tests

From the project root:

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

The `-v` option enables verbose output, displaying individual test cases and their results.

### Run tests without verbose output

```bash
PYTHONPATH=src python3 -m unittest discover -s tests
```

### Run a specific test module

```bash
PYTHONPATH=src python3 -m unittest tests.test_collector -v
```

### Test coverage

The current suite verifies:

- URL construction and query parameter formatting.
- Series identifier and date validation.
- Snapshot filename generation.
- Raw data persistence and overwrite protection.
- HTTP request configuration and response handling.
- HTTP errors and communication failures.
- Preservation of invalid and empty responses.
- Collection pipeline orchestration.

The tests use `unittest.mock` to isolate external operations and temporary directories to avoid modifying the project's actual data storage.

## Output

Raw JSON snapshots are stored in:

```text
data/raw/
```

Each collection generates an individual file identified by the SGS series code, requested period, and UTC collection timestamp.

Existing snapshots are not overwritten.

## Data Source

[BCB SGS API — Official Data Service](https://api.bcb.gov.br/dados/serie/)

## \:microscope: Research

See [RESEARCH.md](RESEARCH.md) for the research background, methodology, architecture, data contract, and development roadmap.

## \:balance_scale: License

Code: Apache 2.0
Documentation: CC BY 4.0

\<br />

---

**EconObs — Financial Intelligence & Economic Observation**

\<div align="center">   \<a href="[https://github.com/EconObs](https://github.com/EconObs)">\<img alt="Static Badge" src="[https://img.shields.io/badge/-GitHub?style=social&logo=github&logoSize=auto&label=EconObs&link=https%3A%2F%2Fgithub.com%2FEconObs](https://img.shields.io/badge/-GitHub?style=social\&logo=github\&logoSize=auto\&label=EconObs\&link=https%3A%2F%2Fgithub.com%2FEconObs)">\</a>   \<a href="[https://gitlab.com/EconObs](https://gitlab.com/EconObs)">\<img alt="Static Badge" src="[https://img.shields.io/badge/-GitLab?style=social&logo=gitlab&logoSize=auto&label=EconObs&link=https%3A%2F%2Fgitlab.com%2FEconObs](https://img.shields.io/badge/-GitLab?style=social\&logo=gitlab\&logoSize=auto\&label=EconObs\&link=https%3A%2F%2Fgitlab.com%2FEconObs)">\</a> \</div>

