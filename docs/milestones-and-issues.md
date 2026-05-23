# ForkGuard Benchmark — Issues

Issues for the `Ozark-Security-Labs/forkguard-benchmark` repository.

This repository contains the validation benchmark dataset and harness. It
is primarily Go (for the harness) with some Python (for synthetic example
generation, where pygit2 ergonomics matter).

---

# Milestone B1: Harness & Synthetic Examples

---

## Issue B1.1: Initialize benchmark repository

**Labels:** `type:infrastructure`, `area:harness`, `priority:critical`,
`status:ready`, `milestone:B1`, `phase:B1`

### Summary

Bootstrap the `forkguard-benchmark` repository with Go module, directory
layout, and license headers.

### Acceptance criteria

- [ ] `go.mod` initialized with module path
  `github.com/Ozark-Security-Labs/forkguard-benchmark`, `go 1.22`
- [ ] Directory structure:
  - `cmd/forkguard-benchmark/`
  - `internal/{loader,runner,metrics,report}/`
  - `dataset/{openssl,linux,openjdk,kubernetes,nginx,nodejs,postgresql,redis}/`
  - `schemas/`
  - `tools/{generate_synthetic,ingest_vendor_advisory,validate_dataset}/`
  - `reports/`
- [ ] `LICENSE` (Apache 2.0 for code, CC-BY 4.0 for the dataset)
- [ ] `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`
- [ ] `.gitignore` excludes reports/, binaries, etc.

### References

- Design: `design-03-validation-benchmark.md` § 8 Phase B1

---

## Issue B1.2: Define example record schema

**Labels:** `type:feature`, `area:dataset`, `priority:critical`,
`status:blocked`, `milestone:B1`, `phase:B1`

### Summary

Define the YAML schema for benchmark example records and tooling to
validate dataset entries against it.

### Acceptance criteria

- [ ] `schemas/example.schema.json` defines the JSON Schema for example
  records (per design doc § 6)
- [ ] Required fields: `example_id`, `upstream.*`, `fork.*`,
  `advisory.*`, `ground_truth.*`, `labels.*`
- [ ] `tools/validate_dataset/main.go` validates all examples in
  `dataset/` against the schema
- [ ] `make validate-dataset` target runs the validator
- [ ] 5 hand-written seed examples in `dataset/openssl/` covering each
  difficulty tier T1–T5
- [ ] All seed examples validate successfully

### Dependencies

Depends on: #B1.1

### References

- Design: `design-03-validation-benchmark.md` § 6

---

## Issue B1.3: Implement benchmark loader

**Labels:** `type:feature`, `area:harness`, `priority:critical`,
`status:blocked`, `milestone:B1`, `phase:B1`

### Summary

Load and validate example records from the dataset directory.

### Acceptance criteria

- [ ] `internal/loader/loader.go` exposes:
  - `LoadDataset(path string) (*Dataset, error)`
  - `Dataset` struct contains all loaded examples
  - `Example` struct matches the YAML schema
- [ ] Validates each example against the schema on load
- [ ] Filters by suite/upstream/difficulty/tags via options
- [ ] Tests cover schema validation failures

### Dependencies

Depends on: #B1.2

---

## Issue B1.4: Implement benchmark runner

**Labels:** `type:feature`, `area:harness`, `priority:critical`,
`status:blocked`, `milestone:B1`, `phase:B1`, `cross-repo`

### Summary

Run ForkGuard against benchmark examples, collect predictions, compare
to ground truth.

### Acceptance criteria

- [ ] `internal/runner/runner.go` exposes:
  - `Run(ctx context.Context, ds *Dataset, opts RunOptions) (*Results,
    error)`
- [ ] For each example, invokes the ForkGuard CLI (via subprocess) with
  the appropriate fork and advisory
- [ ] Collects predictions and timing data
- [ ] Tests use mock ForkGuard responses to verify the harness logic
- [ ] Real-CLI tests are gated by `BENCHMARK_FORKGUARD_PATH` env var

### Dependencies

Depends on: #B1.3, `Ozark-Security-Labs/forkguard` at minimum M5 complete

---

## Issue B1.5: Implement metrics computation

**Labels:** `type:feature`, `area:harness`, `priority:critical`,
`status:blocked`, `milestone:B1`, `phase:B1`

### Summary

Compute per-status precision/recall, confusion matrix, false positive
and negative rates, and calibration metrics.

### Acceptance criteria

- [ ] `internal/metrics/metrics.go` exposes:
  - `Compute(results *Results) *Metrics`
  - `Metrics` includes:
    - Per-status precision and recall
    - Confusion matrix (predicted × actual)
    - Overall FP rate (target <5%)
    - Overall FN rate (target <1%)
    - Per-difficulty-tier accuracy
    - Per-upstream accuracy
    - Calibration: when confidence X reported, actual accuracy
- [ ] Tests verify metric calculations against hand-computed examples

### Dependencies

Depends on: #B1.4

---

## Issue B1.6: Implement benchmark report renderer

**Labels:** `type:feature`, `area:harness`, `priority:high`,
`status:blocked`, `milestone:B1`, `phase:B1`

### Summary

Render benchmark results as JSON and Markdown reports, with diff against
previous runs.

### Acceptance criteria

- [ ] `internal/report/report.go` exposes:
  - `RenderJSON(metrics *Metrics, results *Results) ([]byte, error)`
  - `RenderMarkdown(metrics *Metrics, results *Results) ([]byte, error)`
  - `Diff(current, previous *Metrics) *MetricsDiff`
- [ ] Markdown includes tables for confusion matrix and per-stratum
  metrics
- [ ] `forkguard-benchmark run` accepts `--output-format
  {json,markdown}` and `--output <path>`

### Dependencies

Depends on: #B1.5

---

## Issue B1.7: Implement synthetic example generator (Python)

**Labels:** `type:feature`, `area:ingest`, `priority:critical`,
`status:blocked`, `milestone:B1`, `phase:B2`

### Summary

Generate Trust A labeled examples by constructing forks from upstream
timelines (the highest-leverage labeled data source).

### Acceptance criteria

- [ ] `tools/generate_synthetic/main.py` (Python with pygit2) implements:
  - Inputs: upstream name, freeze points, list of advisories
  - For each (freeze_point, advisory) pair, determine ground truth:
    - If advisory's introduced-commit is a descendant of freeze_point:
      `NOT_PRESENT`
    - Else if advisory's fix-commit is ancestor of freeze_point:
      `PATCHED_UPSTREAM`
    - Else: `VULNERABLE`
  - Outputs YAML files in `dataset/<upstream>/synthetic/`
- [ ] Tested against OpenSSL: generates ≥50 examples
- [ ] Tested against Linux: generates ≥100 examples
- [ ] Idempotent: re-running with the same inputs produces the same
  examples

### Dependencies

Depends on: #B1.2

### References

- Design: `design-03-validation-benchmark.md` § 8 Phase B2

---

## Issue B1.8: Run synthetic generation and seed dataset

**Labels:** `type:feature`, `area:dataset`, `priority:critical`,
`status:blocked`, `milestone:B1`, `phase:B2`

### Summary

Use the synthetic generator to populate the dataset with the initial
Trust A examples across the eight benchmark upstreams.

### Acceptance criteria

- [ ] Synthetic examples generated for all eight upstreams at relevant
  freeze points
- [ ] Total of ≥300 valid examples across the dataset
- [ ] T1 ancestry sanity check: running ForkGuard against these examples
  produces ≥99% accuracy on T1 cases
- [ ] Dataset committed to the repo

### Dependencies

Depends on: #B1.7, #B1.4

### Verification

```bash
make validate-dataset
forkguard-benchmark run --suite v1-synthetic
# Reports ≥99% T1 accuracy
```

This completes Milestone B1.

---

# Milestone B2: Vendor Advisory Ingestion

---

## Issue B2.1: Implement Amazon Corretto advisory ingester

**Labels:** `type:feature`, `area:ingest`, `priority:high`,
`status:blocked`, `milestone:B2`, `phase:B3`

### Summary

Scrape Amazon Corretto's per-release security advisory pages and produce
labeled benchmark examples.

### Acceptance criteria

- [ ] `tools/ingest_vendor_advisory/corretto.py` (or .go) implements
  the scraper
- [ ] Output: YAML examples in `dataset/openjdk/corretto/`
- [ ] Each example references the actual Corretto commit on GitHub
- [ ] ≥30 examples produced

### Dependencies

Depends on: #B1.2

---

## Issue B2.2: Implement Eclipse Temurin advisory ingester

**Labels:** `type:feature`, `area:ingest`, `priority:high`,
`status:blocked`, `milestone:B2`, `phase:B3`

### Summary

Parse Eclipse Temurin's CVE matrix and produce labeled benchmark
examples.

### Acceptance criteria

- [ ] Ingester produces ≥30 examples in `dataset/openjdk/temurin/`

### Dependencies

Depends on: #B1.2

---

## Issue B2.3: Implement Azul Zulu advisory ingester

**Labels:** `type:feature`, `area:ingest`, `priority:high`,
`status:blocked`, `milestone:B2`, `phase:B3`

### Acceptance criteria

- [ ] ≥30 examples in `dataset/openjdk/azul/`

### Dependencies

Depends on: #B1.2

---

## Issue B2.4: Implement PostgreSQL per-version advisory ingester

**Labels:** `type:feature`, `area:ingest`, `priority:high`,
`status:blocked`, `milestone:B2`, `phase:B3`

### Acceptance criteria

- [ ] ≥30 examples in `dataset/postgresql/synthetic/` (synthetic
  because PostgreSQL advisories list per-version status, which we
  construct examples from)

### Dependencies

Depends on: #B1.2

---

## Issue B2.5: Implement OpenResty advisory ingester

**Labels:** `type:feature`, `area:ingest`, `priority:high`,
`status:blocked`, `milestone:B2`, `phase:B3`

### Acceptance criteria

- [ ] ≥30 examples in `dataset/nginx/openresty/`

### Dependencies

Depends on: #B1.2

This completes Milestone B2.

---

# Milestone B3: Hand-Labeling Pipeline

---

## Issue B3.1: Implement hand-labeling CLI workflow

**Labels:** `type:feature`, `area:dataset`, `priority:high`,
`status:blocked`, `milestone:B3`, `phase:B4`

### Summary

CLI workflow for ForkGuard engineers to manually label difficult cases.

### Acceptance criteria

- [ ] `forkguard-benchmark label --candidate <fork,advisory>` opens a
  workflow that:
  - Shows the fix commit diff
  - Shows the fork's history near the relevant files
  - Prompts for status, evidence URL, difficulty tier
  - Records reviewer ID, timestamp, justification
  - Writes a YAML example with Trust C provenance
- [ ] Two-reviewer mode for T5/T6: writes a pending entry that requires
  a second reviewer's confirmation

### Dependencies

Depends on: #B1.2

---

## Issue B3.2: Seed hand-labeled examples

**Labels:** `type:feature`, `area:dataset`, `priority:high`,
`status:blocked`, `milestone:B3`, `phase:B4`, `human-checkpoint`

### Summary

Hand-label an initial set of ≥50 Trust C examples covering T3, T5, T6
across the benchmark upstreams.

### Acceptance criteria

- [ ] ≥50 hand-labeled examples in the dataset, evenly split T3/T5/T6
- [ ] Inter-reviewer agreement on a 20-example pilot has Cohen's
  kappa ≥0.7
- [ ] HUMAN CHECKPOINT: this issue is closed only when a human reviewer
  confirms the labels are accurate

### Dependencies

Depends on: #B3.1

This completes Milestone B3.

---

# Milestone B4: Adversarial Corpus

---

## Issue B4.1: Curate adversarial test cases

**Labels:** `type:feature`, `area:dataset`, `priority:normal`,
`status:blocked`, `milestone:B4`, `phase:B5`

### Summary

Curate ≥30 adversarial examples designed to break ForkGuard's
heuristics.

### Acceptance criteria

- [ ] ≥30 T6 examples covering categories from design doc § 8 Phase B5:
  - Cherry-picks with whitespace/comment changes
  - Cherry-picks split into multiple commits
  - Refactors that coincidentally remove vulnerable code
  - Custom fixes via different mechanism than upstream
  - "Fix" commits that are actually reverts
  - Backports that fix the CVE but introduce a different bug
- [ ] Each example documented with the specific heuristic it targets

### Dependencies

Depends on: #B3.1

This completes Milestone B4.

---

# Milestone B5: CI Integration & Regression Gating

---

## Issue B5.1: Implement CI workflow for cross-repo benchmarks

**Labels:** `type:infrastructure`, `area:ci`, `priority:high`,
`status:blocked`, `milestone:B5`, `phase:B6`, `cross-repo`

### Summary

GitHub Actions workflow that runs the benchmark on PRs in the ForkGuard
and ForkGuard-rulegen repos.

### Acceptance criteria

- [ ] `.github/workflows/benchmark.yml` in this repo can be invoked via
  `workflow_call` from other repos
- [ ] In `forkguard` and `forkguard-rulegen`, PRs to
  `src/forkguard/{ancestry,ingest,scan}` or
  `src/forkguard_rulegen/{layers,validation}` trigger the benchmark
- [ ] The benchmark runs against a fixed dataset snapshot (specified by
  git SHA)
- [ ] Results are posted as a PR comment with diff vs baseline

### Dependencies

Depends on: #B1.6

---

## Issue B5.2: Implement regression gating rules

**Labels:** `type:feature`, `area:ci`, `priority:high`,
`status:blocked`, `milestone:B5`, `phase:B6`, `cross-repo`

### Summary

Block PRs that regress benchmark metrics.

### Acceptance criteria

- [ ] FP rate increase >0.5 percentage points → block
- [ ] FN rate increase >0.2 percentage points → block
- [ ] Any T1 regression → block
- [ ] T3/T5/T6 regressions → warning, not block
- [ ] Baseline file `baseline.json` lives in this repo
- [ ] Updating the baseline requires `--update-baseline` and two
  approvers

### Dependencies

Depends on: #B5.1

This completes Milestone B5.

---

# Milestone B6: Public Publication

---

## Issue B6.1: Write methodology documentation

**Labels:** `type:docs`, `area:harness`, `priority:high`,
`status:blocked`, `milestone:B6`, `phase:B7`

### Summary

Write the methodology paper / blog post documenting the benchmark
design, trust hierarchy, and metrics.

### Acceptance criteria

- [ ] `docs/methodology.md` documents:
  - Status taxonomy and rationale
  - Trust hierarchy for labels (A/B/C/D)
  - Asymmetric FP/FN treatment rationale
  - Difficulty tiers
  - Metric definitions and computation
- [ ] Reproducibility guide: how to run the benchmark from scratch
- [ ] `docs/contributing-examples.md` for external contributors

### Dependencies

Depends on: #B1.6

---

## Issue B6.2: Run external tool comparisons

**Labels:** `type:testing`, `area:harness`, `priority:normal`,
`status:blocked`, `milestone:B6`, `phase:B7`

### Summary

Run the benchmark against at least one competing SCA tool (Snyk, Black
Duck, Grype, Trivy) to establish comparison baselines.

### Acceptance criteria

- [ ] At least one external tool's results recorded in
  `comparisons/<tool-name>.json`
- [ ] Results include each tool's verdict for each benchmark example
- [ ] Methodology for fairness documented: which inputs each tool got,
  any required preprocessing

### Dependencies

Depends on: #B1.8

---

## Issue B6.3: Publish benchmark v1.0

**Labels:** `type:infrastructure`, `priority:high`, `status:blocked`,
`milestone:B6`, `phase:B7`

### Summary

Tag and publicly publish benchmark v1.0.

### Acceptance criteria

- [ ] All B1–B5 issues closed
- [ ] B6.1, B6.2 closed
- [ ] Tag `v1.0.0` pushed
- [ ] Benchmark repo made public
- [ ] Announcement posted (blog or research paper draft)

### Dependencies

Depends on: all other B6 issues

This completes Milestone B6.
