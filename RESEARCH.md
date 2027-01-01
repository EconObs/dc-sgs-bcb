# Research — EconObs SGS BCB

## 1. Background

EconObs SGS BCB is an experimental research project within **EconObs — Financial Intelligence & Economic Observation**.

The project investigates the engineering of automated systems for collecting, preserving, and processing economic and financial indicators from public data sources.

Economic time series are fundamental instruments for macroeconomic observation. Their systematic collection provides a practical foundation for studying data acquisition, historical consistency, source traceability, and reproducible observation.

The Brazilian Central Bank (BCB) provides historical economic and financial series through its Sistema Gerenciador de Séries Temporais (SGS), making it a suitable source for an initial local research implementation.

## 2. Research Objective

The primary objective is to establish a minimal and reproducible process for collecting economic time series data from the BCB SGS API.

The initial research question is:

**How can publicly available economic time series be collected and preserved in a transparent, traceable, and reproducible manner using a minimal software architecture?**

The project initially focuses on:

- Automated data acquisition.
- Preservation of original source responses.
- Identification of collection events.
- Separation between raw data and processed data.
- Foundations for subsequent data validation and standardization.

## 3. Scope of the Initial MVP

The first implementation deliberately limits its responsibilities to two operations:

1. Retrieving economic time series from the BCB SGS API.
2. Persisting the original HTTP response as a local JSON snapshot.

Series are identified by their numerical SGS codes.

The initial implementation does not perform normalization, deduplication, aggregation, or analytical processing.

This restriction is intentional: the first objective is to establish a reliable acquisition and preservation mechanism before introducing additional processing complexity.

## 4. Data Source

**Provider:** Banco Central do Brasil (BCB)

**Service:** Sistema Gerenciador de Séries Temporais (SGS)

**API:** BCB SGS API

**Endpoint pattern:**

`/dados/serie/bcdata.sgs.{series_code}/dados`

Official API endpoint:

https://api.bcb.gov.br/dados/serie/

The endpoint accepts a numerical series identifier and a date interval, returning the corresponding historical observations in JSON format.

Relevant fields include:

| Field | Description |
|---|---|
| `data` | Observation date |
| `valor` | Observed series value |

The complete API response is preserved as received, including the original observation records.

## 5. Collection Methodology

The collection process follows four distinct steps.

### 5.1 Request construction

The collector builds the API request using:

- SGS series identifier.
- Initial date.
- Final date.
- JSON response format.

### 5.2 Data acquisition

An HTTP GET request retrieves the response from the BCB SGS service.

The implementation uses Python's standard library and a configurable request timeout.

### 5.3 Snapshot identification

Each collection receives a filename containing:

- SGS series identifier.
- Requested date interval.
- Collection timestamp in UTC.

This allows multiple collection events for the same historical period to coexist without overwriting previous snapshots.

### 5.4 Raw persistence

The response is written directly to the local filesystem as a JSON snapshot.

The collector preserves the original response bytes rather than parsing and serializing the payload again.

This approach avoids unnecessary modifications to the source representation.

## 6. Architecture

The initial implementation follows a deliberately minimal architecture.

```text
                 BCB SGS API
                      |
                      v
                  build_url()
                      |
                      v
                  fetch_raw()
                      |
                      v
                build_filename()
                      |
                      v
                  save_raw()
                      |
                      v
                  data/raw/
                   JSON files
```

The implementation separates deterministic operations from external side effects.

| Function | Responsibility | Pure |
|---|---|---|
| `build_url()` | Construct API URL | Yes |
| `fetch_raw()` | Retrieve HTTP response | No |
| `build_filename()` | Generate snapshot filename | Yes |
| `save_raw()` | Persist response bytes | No |
| `collect()` | Coordinate collection | No |

This separation facilitates independent testing and future extension.

### 6.1 Project Structure

```text
econobs-sgs-bcb/
├── src/
│   └── econobs_sgs/
│       ├── __init__.py
│       └── collector.py
├── data/
│   └── raw/
├── README.md
├── README.pt.md
├── RESEARCH.md
├── RESEARCH.pt.md
├── requirements.txt
└── .gitignore
```

## 7. Raw Data Preservation

The raw layer is the first stage of the proposed data architecture.

Its primary responsibility is to preserve source information before any transformation takes place.

Initial storage:

```text
data/
└── raw/
    ├── sgs_433_*.json
    ├── sgs_26637_*.json
    └── ...
```

Snapshots are treated as immutable collection artifacts.

The collector uses exclusive file creation to prevent accidental overwriting.

Future versions may introduce additional metadata, integrity hashes, and collection manifests.

## 8. Shared Data Contract

The broader EconObs ecosystem requires standardized interfaces between independent projects.

The proposed shared artifact is:

`econobs-indicators-schema`

Each SGS series represents an individual economic indicator identified by its BCB series code.

A future standardized indicator identifier may follow the pattern:

`macro_sgs_{series_code}`

The future Silver layer is expected to expose a standardized dataset containing:

- `data`
- `valor`
- `series_code`
- `source_snapshot`
- `ingested_at`

The contract will define field types, required attributes, observation date semantics, numerical representation, and versioning rules.

The EconObs collector will be responsible for acquiring and preserving source observations. Downstream projects will consume standardized indicators without modifying the original dataset.

The contract is a planned integration and is not implemented in the initial MVP.

## 9. Technical Constraints and Limitations

The initial implementation has the following limitations:

- No automatic scheduling.
- No retry or backoff mechanism.
- No automatic date-range chunking.
- No data normalization.
- No deduplication.
- No integrity validation.
- No database integration.
- No Bronze or Silver layers.
- No automated cross-source correlation.

Historical queries must be treated carefully until response completeness and collection boundaries are validated.

The observation date and numerical value semantics returned by the BCB must also be verified before defining standardized representations in the Silver layer.

## 10. Development Roadmap

| Version | Research and Engineering Objective |
|---|---|
| 0.1 | Raw API collection and JSON persistence |
| 0.2 | Bronze layer and structural validation |
| 0.3 | Silver layer and shared data contract |
| 0.4 | Integrity, consistency, and reproducibility tests |
| 0.5 | Exploratory notebooks and indicator analysis |
| 0.6 | Additional macro-financial data sources |

Each stage should introduce new capabilities without compromising the preservation of previously collected raw data.

## 11. Research Principles

The project follows these principles:

- **Reproducibility:** Collection procedures should be documented and repeatable.
- **Traceability:** Processed indicators should remain traceable to their original source snapshots.
- **Transparency:** Data transformations and assumptions should be explicit.
- **Minimalism:** Architectural complexity should be introduced only when justified.
- **Resilience:** Collection systems should account for external API changes and availability issues as the project matures.
- **Interoperability:** Standardized indicators should be consumable by independent research and software projects.

## 12. Expected Outcome

The initial expected outcome is a small, functional, and reproducible data collector.

Beyond the software itself, the project establishes the foundations for studying automated economic observation pipelines and the relationship between raw source evidence, standardized indicators, and analytical outputs.

---

**EconObs — Financial Intelligence & Economic Observation**

Independent research in automated data collection, financial indicators, and reproducible economic observation.
