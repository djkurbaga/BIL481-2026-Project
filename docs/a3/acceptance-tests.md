# Acceptance Tests and Criteria

**Project:** Green Software Metrics Framework (GSMF)\
**Course:** BIL 481 Software Engineering, Fall 2026\
**Group:** Intellectual Property\
**Version:** 1.3\
**Date:** 28-11-2026

## List of Contributors

| Name | GitHub | School Number |
|---|---|---|
| Reşat Efe Koca | @djkurbaga | 231301010 |
| Bülent Çakır | @BulentCakirr | 231301064 |
| Murat Yılmaz | @yilmazmurat06 | 241101063 |
| Furkan Yaman | @furkany22 | 221301015 |

## Change Record

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | 27-11-2026 | Reşat Efe Koca | Initial skeleton |
| 1.1 | 27-11-2026 | Reşat Efe Koca | Align section headings with the Assignment 3 handout; add Task Matrix |
| 1.2 | 27-11-2026 | Murat Yılmaz | Define UC1 and UC2 acceptance criteria, procedures and traceability |
| 1.3 | 28-11-2026 | Furkan Yaman | Add UC3, UC4 and non-functional acceptance checks. Align the evidence and section ownership with the combined document. |

## Task Matrix

**A** = accountable author, **R** = reviewer, **C** = contributed input.

| Section | Reşat | Bülent | Murat | Furkan |
|---|---|---|---|---|
| 1.1–1.2 UC1 and UC2 acceptance criteria | R | | **A** | |
| 1.3 UC3 acceptance criteria | R, C | | | **A** |
| 1.4 UC4 acceptance criteria | R | C | | **A** |
| 1.5 Non-functional criteria | R | | | **A** |
| 2.1–2.2 AT-1 and AT-2 | R | | **A** | |
| 2.3 AT-3 | R, C | | | **A** |
| 2.4 AT-4 | R | C | | **A** |
| 2.5 Non-functional acceptance checks | R | | | **A** |
| 3 Test–Criteria Mapping (UC1 and UC2) | R | | **A** | |
| 3 Test–Criteria Mapping (UC3, UC4 and non-functional checks) | R | | | **A** |

## Contribution Table

| Member | Sections / contribution |
|---|---|
| Reşat Efe Koca (@djkurbaga) | Initial skeleton, document review, UC3 input and demo evidence |
| Bülent Çakır (@BulentCakirr) | UC4 input and evidence from the [Test Results Report](test-results-report.md) |
| Murat Yılmaz (@yilmazmurat06) | §§1.1–1.2, §§2.1–2.2 and the UC1/UC2 rows in §3 (AI-assisted) |
| Furkan Yaman (@furkany22) | §§1.3–1.5, §§2.3–2.5 and the UC3/UC4/non-functional rows in §3 |

## Table of Contents

1. [Acceptance Criteria](#1-acceptance-criteria)
   1. [UC1 — Configure Benchmark (FR-1)](#11-uc1--configure-benchmark-fr-1)
   2. [UC2 — Manage Isolated Stack Lifecycle (FR-3)](#12-uc2--manage-isolated-stack-lifecycle-fr-3)
   3. [UC3 — Compute Efficiency Metrics (FR-8)](#13-uc3--compute-efficiency-metrics-fr-8)
   4. [UC4 — Persist and Export Results (FR-11)](#14-uc4--persist-and-export-results-fr-11)
   5. [Non-Functional Criteria](#15-non-functional-criteria)
2. [Acceptance Tests](#2-acceptance-tests)
   1. [AT-1 — UC1 Configure Benchmark (FR-1)](#21-at-1--uc1-configure-benchmark-fr-1)
   2. [AT-2 — UC2 Manage Isolated Stack Lifecycle (FR-3)](#22-at-2--uc2-manage-isolated-stack-lifecycle-fr-3)
   3. [AT-3 — UC3 Compute Efficiency Metrics (FR-8)](#23-at-3--uc3-compute-efficiency-metrics-fr-8)
   4. [AT-4 — UC4 Persist and Export Results (FR-11)](#24-at-4--uc4-persist-and-export-results-fr-11)
   5. [Non-Functional Acceptance Checks](#25-non-functional-acceptance-checks)
3. [Test–Criteria Mapping](#3-testcriteria-mapping)

<div style="page-break-after: always;"></div>

## 1 Acceptance Criteria

### 1.1 UC1 — Configure Benchmark (FR-1)

| Criterion | Expected behavior |
|---|---|
| AC-1.1 | A valid YAML file loads the selected targets, workload size, concurrency, repetition count and cooldown. A relative Compose path resolves from the YAML file's directory. |
| AC-1.2 | Missing required fields, unsupported targets, nonpositive or noninteger workload size, concurrency or repetition count, and negative or nonfinite cooldown cause a `ConfigError` that identifies the input problem. The validation step ends before any Compose startup. |

### 1.2 UC2 — Manage Isolated Stack Lifecycle (FR-3)

| Criterion | Expected behavior |
|---|---|
| AC-2.1 | After `docker compose up -d` succeeds, the target containers must be running and any configured container health checks must report healthy. The configured HTTP endpoint must return a 2xx response before the health deadline expires. The FastAPI demo sets `health_timeout_s: 60` in [examples/benchmark.yaml](../../examples/benchmark.yaml). The workload gate opens only after both checks pass. |
| AC-2.2 | On normal exit or after a startup, health check or workload failure, the stack manager attempts shutdown. It reports `stopped` only after `docker compose ps --all --quiet` returns no container IDs. |
| AC-2.3 | A failed startup, health check or shutdown is reported as an `ExecutionFailure`. The same manager blocks a subsequent target until shutdown of the previous target is confirmed. |

### 1.3 UC3 — Compute Efficiency Metrics (FR-8)

**AC-3.1 — Energy per task is calculated correctly.**\
For each repetition eligible under AC-3.3, calculate energy per task using the following formula.

$$
E_{\text{task}} = \frac{E_{\text{net}}}{N_{\text{tasks}}}
$$

The output unit shall be joules per user task (`J/task`).

**AC-3.2 — Energy-Delay Product is calculated correctly.**\
For each repetition eligible under AC-3.3, calculate EDP using the following formula.

$$
EDP = E_{\text{net}} \times T
$$

The output unit shall be joule-seconds (`J·s`).

**AC-3.3 — Invalid and failed records are skipped.**\
Metrics shall not be calculated when the record is not `VALID`, required values are missing or non-finite, net energy is negative, completed tasks are zero or negative, or duration is not positive. A skip reason shall be available.

**AC-3.4 — Invalid arithmetic inputs are rejected.**\
The low-level calculation functions shall raise `ValueError` for zero task count or non-positive duration instead of dividing by zero or returning a misleading result.

**AC-3.5 — Source records remain unchanged.**\
Metric calculation shall create a separate metrics result and shall not modify the input repetition record.

### 1.4 UC4 — Persist and Export Results (FR-11)

**AC-4.1 — Run metadata and targets are persisted.**\
The store shall save the run configuration, testbed settings, and configured target/version information in SQLite.

**AC-4.2 — Every repetition status is preserved.**\
Valid, invalid, and failed repetitions shall be stored with their status. Invalid and failed records shall include a non-empty reason.

**AC-4.3 — Referential integrity and uniqueness are enforced.**\
A repetition shall be rejected if its run does not exist or its target is not configured for that run. A duplicate `(run_id, target, repetition_index)` key shall be rejected without replacing the original record.

**AC-4.4 — Metrics are stored separately and validated.**\
Metrics shall be stored separately from raw repetitions and accepted only for a stored valid repetition whose net energy, duration, and task count match the source record.

**AC-4.5 — Stored values are immutable.**\
The storage layer and SQLite triggers shall prevent updates and deletions of stored run, target, repetition, and metrics records. A failed write shall not leave a partial metrics write.

**AC-4.6 — Raw CSV export includes every repetition.**\
Raw export shall include valid, invalid, and failed records, preserving their statuses and reasons. Exporting shall not modify stored values.

**AC-4.7 — Aggregate CSV export uses stored metrics.**\
Aggregate export shall produce per-target valid/invalid/failed counts and descriptive statistics (mean, median, sample standard deviation, minimum, and maximum) from stored metrics. If a target has no metrics, its metric summary fields shall remain blank.

**AC-4.8 — Export handles destination and error cases.**\
The exporter shall create a missing destination directory when appropriate, use the default raw export filename when a directory is supplied, and report unknown runs or unwritable destinations as storage errors.

### 1.5 Non-Functional Criteria

**NFR-AC-1 — Reproducible local setup.**\
The documented setup shall allow a user to install the declared Python dependencies and run the project’s documented demo entry point from a clean project checkout. The demo shall report each acceptance-test step as PASS, FAIL, or SKIPPED and return a non-zero exit code if a step fails.

**NFR-AC-2 — CLI help is available.**\
The implemented command-line entry points shall provide a `--help` option that displays usage information and supported arguments. Invoking help shall exit with code 0.

- `python -m gsmf.metrics --help`
- `python scripts/demo.py --help`

**NFR-AC-3 — No paid dependency is required.**\
The local demo shall use the declared project and FastAPI dependencies and local tools without requiring a paid package or hosted service.

These checks cover the Assignment 3 demo and its available CLI entry points. Full benchmark reproducibility, the complete CLI and the remaining product NFRs require separate verification.

## 2 Acceptance Tests

### 2.1 AT-1 — UC1 Configure Benchmark (FR-1)

**Preconditions.** Run from the repository root with Python 3.11+ and the dependencies installed. AT-1 itself has no Docker prerequisite. See the [deployment procedure](deployment-plan.md#21-step-by-step-procedure).

1. Run `python scripts/demo.py --out results/a3-acceptance` and inspect the UC1 block. For [the valid YAML](../../examples/benchmark.yaml), expect target `fastapi`, workload size `10`, concurrency `1`, repetitions `1` and cooldown `0.0` seconds.
   The complete demo also runs the other use cases. To run UC1 by itself, use `python -c "from scripts.demo import uc1_configure; print(uc1_configure())"`.
2. In the UC1 output, confirm that [the invalid YAML](../../examples/invalid-benchmark.yaml) raises `ConfigError` naming `targets[0].kind` and `bubble` before any stack-start step. Confirm that UC1 reports `PASS`.
3. Run `python -m pytest -q tests/test_config.py`. Confirm that all 106 configuration cases pass, including supported targets, path resolution, required fields and numeric validation.

**Pass condition.** Both YAML outcomes match and the configuration suite passes. Use the UC1 status to evaluate AT-1 independently of the other demo steps. Capture the demo and test outputs with the revision and interpreter version.

### 2.2 AT-2 — UC2 Manage Isolated Stack Lifecycle (FR-3)

**Preconditions.** Install the dependencies and make Docker Engine and Docker Compose available. Use a test environment with host port `8000` free. Follow the [deployment procedure](deployment-plan.md#21-step-by-step-procedure).

1. Run `python scripts/demo.py --require-docker --out results/a3-acceptance`. Record the Compose project name printed by UC2. Confirm the FastAPI Compose image builds and the lifecycle reaches `healthy`, `running` and `stopped` in that order. The example config sets a 60-second health deadline and probes `http://127.0.0.1:8000/health`. The `running` status marks the workload gate in the demo.
2. From the repository root, run `docker compose --project-name PROJECT -f apps/fastapi-baseline/docker-compose.yml ps --all --quiet`, substituting the project name from the run for `PROJECT`. Require a successful command with empty output and a UC2 `PASS` in the demo summary.
3. Run `python -m pytest -q tests/test_lifecycle.py tests/test_health_deadline.py`. Confirm that all 48 lifecycle and seven HTTP deadline cases pass. For AC-2.3, [`test_shutdown_failure_blocks_next_target`](../../tests/test_lifecycle.py#L179) verifies that a second start issues no Compose command when shutdown is unconfirmed. [`test_next_target_only_after_shutdown`](../../tests/test_lifecycle.py#L114) verifies that a new target can start after confirmed shutdown. The lifecycle tests inject Compose responses. The deadline tests exercise the HTTP probe against a local server.

**Pass condition.** The real FastAPI lifecycle and shutdown check succeed and the automated lifecycle and deadline tests pass. Docker unavailability fails UC2 in the required-Docker invocation. A default run that reports UC2 `SKIPPED` leaves AT-2 unexecuted. Capture both sets of output with the revision and environment. Real-stack evidence covers the FastAPI happy path. The failure cases use controlled test inputs.

### 2.3 AT-3 — UC3 Compute Efficiency Metrics (FR-8)

**Preconditions.** Install the project dependencies and run from the repository root with [the sample CSV](../../examples/sample_measurements.csv) available.

1. Run `python -m gsmf.metrics examples/sample_measurements.csv`. Check that six of nine repetitions produce metrics and that the other three have skip reasons. One skipped repetition is failed and two are invalid.
2. Check the units `J/task` and `J·s` and independently calculate the values for FastAPI repetition 1. The expected values are `418.00 J / 1000 tasks = 0.4180 J/task` and `418.00 J × 18.10 s = 7,565.8 J·s`.
3. Run `python -m pytest -q tests/test_metrics.py`. Require all 22 cases to pass. They cover the formulas, skipped records, arithmetic guards, units, CSV loading, CLI behavior and source-record immutability.

**Recorded demo result.** **PASS.** The archived output shows the expected counts and FastAPI values. The CSV contains illustrative energy values. [UC3 demo output](logs/demo-output.txt#L23-L40)

### 2.4 AT-4 — UC4 Persist and Export Results (FR-11)

**Preconditions.** Install the project dependencies, run from the repository root and use a fresh, writable output directory.

1. Run `python scripts/demo.py --out results/a3-at4`. Require UC4 `PASS` in the demo summary. In the UC4 output, check that the store records three FastAPI repetitions (two valid and one failed with a reason) and two metrics. Verify that a duplicate insert and a direct SQL `UPDATE` are rejected.
2. Open `raw_demo-run.csv` and `aggregates_demo-run.csv` in the output directory. Require three raw data rows and one aggregate FastAPI row with `repetitions_total=3`, `valid_count=2`, `invalid_count=0`, `failed_count=1` and `metrics_count=2`.
3. Run `python -m pytest -q tests/test_storage.py`. Require all 51 cases to pass. They cover run metadata, valid/invalid/failed statuses, duplicate and orphan records, metric validation and atomicity, database triggers including SQL `DELETE`, CSV outputs and preservation of stored values after export. See [status round-trip](../../tests/test_storage.py#L231), [immutability triggers](../../tests/test_storage.py#L327), [atomic metrics write](../../tests/test_storage.py#L362) and [export immutability](../../tests/test_storage.py#L512).

**Recorded demo result.** **PASS.** The archived output and CSVs contain the expected FastAPI results. Testbed settings are demo placeholders. Invalid-record persistence and the broader storage error paths are verified by pytest. [UC4 demo output](logs/demo-output.txt#L42-L60) · [Raw CSV](logs/uc4-export/raw_demo-run.csv) · [Aggregate CSV](logs/uc4-export/aggregates_demo-run.csv)

### 2.5 Non-Functional Acceptance Checks

**NFR-AT-1 — Demo entry point.**

1. In a clean checkout, follow the [deployment procedure](deployment-plan.md#21-step-by-step-procedure) and install the dependencies with `python -m pip install -r requirements.txt`.
2. With Docker Engine and Compose available and port `8000` free, run `python scripts/demo.py --require-docker --out results/a3-nfr` using a fresh output path. Expect four `PASS` results and exit code 0.
3. Run `python -m pytest -q tests/test_demo.py -k unavailable_docker_affects_exit_status`. The controlled cases verify UC2 `SKIPPED` with exit code 0 in default mode and UC2 `FAIL` with exit code 1 in required-Docker mode.

**NFR-AT-2 — CLI help.**

1. Run `python -m gsmf.metrics --help`. Expect exit code 0 and usage for the `csv_path` argument.
2. Run `python scripts/demo.py --help`. Expect exit code 0 and usage for the `--out` and `--require-docker` options.

**NFR-AT-3 — Dependency review.**

1. Review [requirements.txt](../../requirements.txt), its [FastAPI dependencies](../../apps/fastapi-baseline/requirements.txt) include and the local Docker Engine and Compose setup in the [Deployment Plan](deployment-plan.md).
2. Confirm that the documented local demo workflow requires no paid package or hosted service.

## 3 Test–Criteria Mapping

| Requirement | Criteria | Acceptance test / check | Evidence |
|---|---|---|---|
| FR-1 / UC1 | AC-1.1, AC-1.2 | [AT-1](#21-at-1--uc1-configure-benchmark-fr-1) | [UC1 demo output](logs/demo-output.txt#L4-L10), [configuration tests](../../tests/test_config.py) and [archived pytest results](logs/pytest-output.txt). |
| FR-3 / UC2 | AC-2.1, AC-2.2, AC-2.3 | [AT-2](#22-at-2--uc2-manage-isolated-stack-lifecycle-fr-3) | The [recorded follow-up FastAPI run](test-results-report.md#24-follow-up-verification) covers AC-2.1 and normal shutdown under AC-2.2. [Lifecycle](../../tests/test_lifecycle.py) and [HTTP deadline](../../tests/test_health_deadline.py) tests cover controlled failure paths. [`test_shutdown_failure_blocks_next_target`](../../tests/test_lifecycle.py#L179) verifies the second-start rule in AC-2.3. |
| FR-8 / UC3 | AC-3.1–AC-3.5 | [AT-3](#23-at-3--uc3-compute-efficiency-metrics-fr-8) | [UC3 demo output](logs/demo-output.txt#L23-L40), [metrics tests](../../tests/test_metrics.py), [manual calculation check](../../tests/test_metrics.py#L59) and [source immutability check](../../tests/test_metrics.py#L82). |
| FR-11 / UC4 | AC-4.1–AC-4.8 | [AT-4](#24-at-4--uc4-persist-and-export-results-fr-11) | [UC4 demo output](logs/demo-output.txt#L42-L60), [raw CSV](logs/uc4-export/raw_demo-run.csv), [aggregate CSV](logs/uc4-export/aggregates_demo-run.csv) and [storage tests](../../tests/test_storage.py). |
| [NFR-4](../requirements.md#4-non-functional-requirements) (local demo setup) | NFR-AC-1 | [NFR-AT-1](#25-non-functional-acceptance-checks) | [Deployment procedure](deployment-plan.md#21-step-by-step-procedure), [real demo result](test-results-report.md#24-follow-up-verification) and [exit-status check](../../tests/test_demo.py#L12). |
| [NFR-6](../requirements.md#4-non-functional-requirements) (implemented commands) | NFR-AC-2 | [NFR-AT-2](#25-non-functional-acceptance-checks) | Help output for `python -m gsmf.metrics --help` and `python scripts/demo.py --help`. |
| [NFR-8](../requirements.md#4-non-functional-requirements) (local demo dependencies) | NFR-AC-3 | [NFR-AT-3](#25-non-functional-acceptance-checks) | [Project requirements](../../requirements.txt), [FastAPI dependencies](../../apps/fastapi-baseline/requirements.txt) and [Deployment Plan](deployment-plan.md). |

### Recorded Results

Both recorded real FastAPI demos reported **4 passed, 0 failed, 0 skipped**. The [archived Windows run](test-results-report.md#11-passfail-per-acceptance-test) used Python 3.14.2 at `a437796` and the default Compose project. The [macOS follow-up](test-results-report.md#24-follow-up-verification) used `--require-docker` at `b561730` with a generated Compose project. The independent listing for that project succeeded and returned no container IDs.

Pytest counts include parameterized cases. The [Windows archive](logs/pytest-junit.xml) records 307 passed on Python 3.14.2. The [macOS follow-up](test-results-report.md#24-follow-up-verification) records 311 passed on each of Python 3.11.15 and 3.14.5.

| Pytest module | Windows archive (`a437796`) | macOS follow-up (`b561730`) |
|---|---:|---:|
| `tests/test_config.py` | 106 | 106 |
| `tests/test_lifecycle.py` | 47 | 48 |
| `tests/test_health_deadline.py` | 7 | 7 |
| `tests/test_metrics.py` | 22 | 22 |
| `tests/test_storage.py` | 51 | 51 |
| `tests/test_demo.py` | — | 3 |
| **Entire suite, including other modules** | **307** | **311** |
