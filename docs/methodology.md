# ForkGuard Validation Benchmark

**Purpose:** Define and operationalize what "correct" means for ForkGuard's
fork vulnerability analysis. The benchmark is the contract between the product
claim (<5% false positives) and the engineering work that delivers it.

This document is both a design spec and an executable plan. Sections 1–4
define the framework; sections 5–7 define the labeled dataset; section 8 is
the agent-executable scaffolding.

---

## 1. What the benchmark measures

The benchmark scores ForkGuard's ability to assign one of the following
statuses to a `(fork_repo @ fork_sha, advisory_id)` pair:

| Status | Meaning |
|---|---|
| `VULNERABLE` | Vulnerable code is present and unpatched in the fork |
| `PATCHED_UPSTREAM` | Fork's ancestry includes the upstream fix commit |
| `PATCHED_EQUIVALENT` | Fork has an equivalent fix (cherry-pick, backport, custom patch detected) |
| `NOT_PRESENT` | Vulnerable code was never introduced in the fork's lineage |
| `REQUIRES_REVIEW` | System cannot determine status with confidence; flagged for human |
| `UNKNOWN` | Insufficient data (no fix commit known, no code-level signature) |

Each prediction is graded against the ground-truth label. The benchmark
reports:

- **Per-status precision and recall**
- **Confusion matrix** (predicted × actual)
- **False positive rate** (predicted VULNERABLE when ground truth is patched/not-present)
- **False negative rate** (predicted patched/not-present when ground truth is VULNERABLE)
- **Calibration**: when ForkGuard reports 90% confidence, is it right 90% of the time?

### 1.1 Why FP and FN are not symmetric

A false positive (claiming a fork is vulnerable when it isn't) wastes engineering
time and erodes trust. A false negative (claiming a fork is patched when it
isn't) is a security incident waiting to happen.

The product target is **<5% FP and <1% FN** on the v1 benchmark. The asymmetry
is deliberate: `REQUIRES_REVIEW` exists specifically so the system can defer
to humans on ambiguous cases rather than gamble. Falling back to
`REQUIRES_REVIEW` is not a false negative — it's a correct expression of
uncertainty.

---

## 2. Stratification

A flat accuracy number is misleading because finding statuses are not equally
distributed in the wild — most advisories applied to most forks are
`PATCHED_UPSTREAM`. To prevent the metric from being gamed by "always guess
patched," every reported number is stratified by ground-truth status.

The benchmark dataset is built to have **approximately balanced status
representation** rather than realistic distribution:

| Status | Target share of dataset |
|---|---|
| `VULNERABLE` | 25% |
| `PATCHED_UPSTREAM` | 25% |
| `PATCHED_EQUIVALENT` | 20% |
| `NOT_PRESENT` | 20% |
| `REQUIRES_REVIEW` ground truth | 10% — these are genuinely ambiguous and serve as a check that the system correctly identifies its own uncertainty |

---

## 3. Difficulty tiers

Examples are tagged with difficulty so we can track which capabilities are
maturing.

- **T1 — Trivial ancestry.** The fix commit exists, the fork either has it as
  ancestor or doesn't, no equivalence games. Tests the core Phase 4 ancestry
  engine.
- **T2 — Clean cherry-pick.** The fork has the fix as a cherry-pick with
  identical patch-id. Tests Phase 5 patch-id equivalence.
- **T3 — Adapted backport.** The fork has the fix backported with hunk
  adaptations (different surrounding code, file paths). Patch-id will not
  match exactly. Tests commit-message heuristics, structural similarity,
  and Semgrep-based applicability checks.
- **T4 — Code not present.** Fork branched before the vulnerable code was
  introduced, or refactored it away. Tests Level 1 applicability (lineage)
  and Level 2 applicability (Semgrep code-shape).
- **T5 — Custom fix.** Fork patched the vulnerability with a fix that is
  semantically equivalent but structurally unlike the upstream fix. Ground
  truth requires human attestation.
- **T6 — Adversarial.** Designed to mislead: fixes-that-look-like-reverts,
  commits with misleading messages, partial fixes, etc.

Per-tier accuracy is reported separately. The progression of the product is
"T1 first, T2 next, T3 with Semgrep rules, T4 with applicability analysis,
T5 with attestation flow, T6 last."

---

## 4. Ground-truth sources, by trust level

| Trust | Source | Notes |
|---|---|---|
| **A** | Vendor security advisory explicitly listing per-version/per-fork status | E.g. Amazon Corretto's "Issues fixed in this release", PostgreSQL's per-version security pages. Use as-is. |
| **A** | Constructed from upstream timeline | Freeze a fork at upstream commit `X`. Any advisory with `fixed` commit chronologically after `X` is `VULNERABLE`. Any advisory with `introduced` commit after `X` is `NOT_PRESENT`. Any advisory with `fixed` commit before `X` is `PATCHED_UPSTREAM`. Cheap to generate at scale. |
| **B** | Distro/vendor patch series in public source trees | E.g. Red Hat dist-git, Debian patches, Ubuntu security updates. Patch series + advisory references give high-confidence labels but require parsing. |
| **C** | Hand-labeled by ForkGuard security engineer | Required for T3, T5, T6. Each label includes evidence and reviewer ID. |
| **D** | Adjudicated by panel | Two reviewers + tiebreaker. Reserved for disputed labels. |

Every example carries a `provenance` field documenting which trust level its
label came from. The benchmark reports headline numbers using only A+B trust,
with C+D numbers reported separately so we can see whether self-labeling bias
is creeping in.

---

## 5. Upstream selection

Eight upstreams chosen to span language, scale, fork pattern, and ground-truth
availability.

### 5.1 OpenSSL

- **Why:** Heavily forked at vendor scale, long LTS history, frequent CVEs, well-documented security policy.
- **Forks in dataset:** Synthetic forks at multiple freeze points across `OpenSSL_1_1_1`, `openssl-3.0`, `openssl-3.1` branches.
- **Ground truth:** OpenSSL's per-version advisory matrix (Trust A), plus synthetic forks via construction (Trust A).
- **Target: 100 examples** across all difficulty tiers.

### 5.2 Linux kernel

- **Why:** Largest realistic upstream, mature LTS backport practice, vast advisory volume.
- **Forks in dataset:** Synthetic forks frozen at LTS branch points (`6.1.y`, `6.6.y`, `6.12.y`). Optionally Android Common Kernel as a real vendor fork.
- **Ground truth:** Each Linux CVE has a `cve.org` entry listing affected/fixed versions; Greg KH's stable-queue lists backports per LTS branch (Trust A).
- **Target: 100 examples,** weighted toward T3 (LTS backports are the canonical adapted-backport case).

### 5.3 OpenJDK

- **Why:** Multiple major vendor forks with known backport policies, JVM coverage.
- **Forks in dataset:** Amazon Corretto, Eclipse Temurin (Adoptium), Azul Zulu — all public. Use their published commit trees.
- **Ground truth:** Each vendor publishes per-release CVE coverage (Trust A). Excellent for cross-vendor comparison of the same CVE.
- **Target: 80 examples.**

### 5.4 Kubernetes

- **Why:** Well-documented release branches, heavy enterprise forking pattern, Go ecosystem.
- **Forks in dataset:** Synthetic forks at `release-1.28`, `release-1.30`, `release-1.32`. Optionally OpenShift's Kubernetes fork.
- **Ground truth:** Kubernetes security advisories list fixed-in versions and PR numbers (Trust A/B).
- **Target: 80 examples.**

### 5.5 nginx

- **Why:** Adversarial cases: multiple commercial forks (OpenResty, Tengine) with substantial divergence from upstream. Heavily exercises patch-id equivalence and Semgrep-based applicability.
- **Forks in dataset:** OpenResty, Tengine, plus synthetic forks at nginx stable branch points.
- **Ground truth:** OpenResty publishes a CVE coverage matrix; nginx publishes per-version advisories. Hand-labeling required for Tengine where coverage is less explicit (Trust C).
- **Target: 80 examples.**

### 5.6 Node.js

- **Why:** JavaScript ecosystem coverage, active per-major-version backport policy.
- **Forks in dataset:** Synthetic forks at `v18.x`, `v20.x`, `v22.x` (Node's LTS branches).
- **Ground truth:** Node.js security releases explicitly enumerate affected versions (Trust A).
- **Target: 70 examples.**

### 5.7 PostgreSQL

- **Why:** Extremely conservative backport practice — most CVEs are fixed across all supported major versions. Per-version status is explicitly published. Tests the system on a project where almost everything is patched everywhere.
- **Forks in dataset:** Synthetic forks at `REL_13_STABLE`, `REL_15_STABLE`, `REL_17_STABLE`.
- **Ground truth:** PostgreSQL security pages explicitly list per-major-version status (Trust A).
- **Target: 60 examples.**

### 5.8 Redis

- **Why:** Small enough that hand-labeling can cover most of the advisory history, useful for completeness testing.
- **Forks in dataset:** Synthetic forks across 6.x, 7.x branches. Optionally the Valkey fork (post-license-change), which is a fascinating real-world divergence case.
- **Ground truth:** Redis security advisories + Valkey's own advisory tracking (Trust A/B).
- **Target: 50 examples.**

**Total target: ~620 labeled examples in the v1 benchmark.**

---

## 6. Example record schema

Each example in the benchmark is a YAML record. The benchmark dataset lives
in `tests/benchmark/dataset/` as one file per example.

```yaml
example_id: openssl-cve-2023-0286-corretto-21.0.1
upstream:
  name: github.com/openssl/openssl
  fix_commit_sha: "8014b067093d34c0e9b3548b9a6bfb16d6f33e8f"
  introduced_commit_sha: "abc123..."   # if known
fork:
  name: github.com/amazon-corretto/corretto-21
  head_sha: "def456..."
  branch: refs/heads/release-21.0.1
advisory:
  source: OSV
  source_id: CVE-2023-0286
ground_truth:
  status: PATCHED_EQUIVALENT
  confidence: 1.0
  provenance: trust_a_vendor_advisory
  source_url: https://aws.amazon.com/corretto/security/...
  reviewer: null   # null for Trust A; populated for Trust C/D
labels:
  difficulty: T3
  tags: [jvm, vendor-fork, backport]
notes: |
  Corretto backported the upstream fix with adjustments for their patched
  TLS stack. Patch-id will not match; commit message references CVE.
```

The `ground_truth.confidence` field allows the benchmark itself to express
uncertainty — Trust C examples may be labeled with <1.0 confidence, and the
metrics weight examples accordingly.

---

## 7. Running the benchmark

A single command:

```bash
forkguard benchmark run --suite v1 --output reports/benchmark-{date}.json
```

Produces:

- Per-status precision/recall table
- Per-difficulty-tier accuracy
- Per-upstream accuracy
- Confusion matrix
- Calibration plot (predicted confidence vs actual accuracy)
- Diff against previous run (regression detection)
- List of every example where prediction != ground truth, with full evidence

Runs in CI on every PR to the core engine. PRs that regress on FP rate or FN
rate by more than a configurable threshold are blocked.

---

## 8. Agent-executable plan to build the benchmark

This section is structured like the main implementation plan: phases with
verification gates. An autonomous coding agent should execute these
sequentially after the main PoC (phases 1–10 of the implementation plan) is
complete.

### Phase B1 — Schema and harness

**Goal:** The benchmark dataset format, loader, and runner exist and can
operate on a tiny seed dataset.

**Tasks:**
1. Create `tests/benchmark/` directory structure:
   ```
   tests/benchmark/
   ├── dataset/
   │   ├── openssl/
   │   ├── linux/
   │   ├── openjdk/
   │   ├── kubernetes/
   │   ├── nginx/
   │   ├── nodejs/
   │   ├── postgresql/
   │   └── redis/
   ├── schemas/
   │   └── example.schema.json
   ├── tools/
   │   ├── generate_synthetic.py     # Trust A: construct examples from upstream timeline
   │   ├── ingest_vendor_advisory.py # Trust A/B: pull from vendor advisory pages
   │   └── validate_dataset.py        # schema + dedupe + sanity checks
   └── reports/
   ```
2. Implement `src/forkguard/benchmark/` module:
   - `loader.py` — load and validate example records
   - `runner.py` — run ForkGuard against each example, collect predictions
   - `metrics.py` — compute precision, recall, calibration
   - `report.py` — render JSON + Markdown reports
3. Add CLI subcommand: `forkguard benchmark run --suite <name>`.
4. Seed with 5 hand-written examples covering each difficulty tier T1–T6,
   for OpenSSL only. These are smoke-test fixtures, not real labels.

**Verification gate:**
```bash
forkguard benchmark run --suite v1-seed
# Outputs a report. With only 5 examples, metrics will be noisy, but
# the pipeline must complete end-to-end.
```

### Phase B2 — Synthetic example generator

**Goal:** Bulk-generate Trust A labeled examples by constructing forks from
upstream timelines. This is the highest leverage source of labels.

**Tasks:**
1. Implement `tools/generate_synthetic.py`:
   - Inputs: upstream name, list of "freeze points" (upstream SHAs or tags),
     list of advisories (from your ingestion pipeline).
   - For each freeze point, for each advisory:
     - If advisory's introduced-commit is descendant of freeze point: `NOT_PRESENT`
     - Else if advisory's fix-commit is ancestor of freeze point: `PATCHED_UPSTREAM`
     - Else: `VULNERABLE`
   - Output: YAML files in `tests/benchmark/dataset/<upstream>/synthetic/`.
2. Run for OpenSSL with freeze points at the tip of each branch (`OpenSSL_1_1_1w`, `openssl-3.0.13`, etc.). Should produce ~50-100 examples.
3. Run for Linux at the tip of each LTS (`v6.1.83`, `v6.6.24`, `v6.12.x`). Should produce another ~100.
4. Run for PostgreSQL, Node.js, Kubernetes, Redis at their stable-branch tips.

**Verification gate:**
```bash
tools/generate_synthetic.py --upstream openssl --output tests/benchmark/dataset/openssl/synthetic
tools/validate_dataset.py tests/benchmark/dataset/
# Must produce: at least 300 valid examples across upstreams, all Trust A.

forkguard benchmark run --suite v1-synthetic
# Headline metric: T1 ancestry accuracy must be ≥99%. If it isn't,
# the core ancestry engine has a bug, not the benchmark.
```

### Phase B3 — Vendor advisory ingestion

**Goal:** Pull Trust A labels from vendor publication pages for real-world
forks.

**Tasks:**
1. Implement scrapers/ingesters for each vendor source:
   - Amazon Corretto: scrape their per-release security pages
   - Eclipse Temurin: parse their published CVE matrix
   - Azul Zulu: their security advisories
   - PostgreSQL: structured per-version status
   - OpenResty: their CVE coverage page
2. Each ingester produces YAML records pointing at the vendor's actual public commits.
3. Add a `freshness` field to each example tracking when the vendor data was last validated. Re-ingest quarterly.

**Verification gate:**
```bash
tools/ingest_vendor_advisory.py --source corretto --output tests/benchmark/dataset/openjdk/corretto
# Must produce: at least 30 valid examples per vendor source.
```

### Phase B4 — Hand-labeling pipeline for T3, T5, T6

**Goal:** A workflow for ForkGuard engineers to add high-difficulty labeled
examples without losing rigor.

**Tasks:**
1. Web-based labeling tool (optional v1, can be CLI-only):
   - Surfaces a (fork, advisory) candidate
   - Shows the fix commit diff, the fork's history near the relevant files
   - Asks the labeler for status + evidence + difficulty tier
   - Records reviewer ID, timestamp, justification
2. For T5 (custom fixes) and T6 (adversarial), require two reviewers + adjudication.
3. Seed by hand-labeling 20 known cherry-pick/backport cases from nginx and OpenJDK forks.

**Verification gate:**
- At least 50 Trust C examples in the dataset, evenly split T3/T5/T6.
- Inter-reviewer agreement (Cohen's kappa) ≥ 0.7 on a 20-example pilot.

### Phase B5 — Adversarial corpus

**Goal:** Examples specifically designed to break ForkGuard's heuristics.
These ensure we don't ship a system that's accurate on average but
catastrophically wrong on edge cases.

**Tasks:**
1. Curate adversarial cases:
   - Cherry-pick with whitespace and comment changes → tests patch-id normalization
   - Cherry-pick split into two commits → tests multi-commit equivalence
   - Refactor that *coincidentally* removes vulnerable code without fixing intent
   - Custom fix that addresses CVE via a different mechanism than upstream
   - "Fix" commit that is actually a revert
   - Backport that fixes the CVE but introduces a different bug
2. Add at least 30 adversarial examples across upstreams.

**Verification gate:**
- 30+ T6 examples in dataset.
- ForkGuard's T6 accuracy is reported separately and not allowed to regress
  silently.

### Phase B6 — CI integration and regression gating

**Goal:** Benchmark runs automatically on every PR to the core engine, and
regressions block merge.

**Tasks:**
1. GitHub Actions workflow: `benchmark.yml`
   - Triggers on PRs touching `src/forkguard/{ancestry,ingest,scan,report}/`
   - Runs `forkguard benchmark run --suite v1`
   - Diffs against the baseline stored in `tests/benchmark/baseline.json`
2. Regression rules:
   - FP rate increase >0.5 percentage points: block
   - FN rate increase >0.2 percentage points: block
   - Any T1 regression: block (these should never regress)
   - T3/T5/T6 regressions: warning, not block (these are noisier)
3. Updating the baseline requires an explicit `--update-baseline` commit
   reviewed by two maintainers.

**Verification gate:**
```bash
# Simulate a regression by introducing a deliberate bug in the ancestry engine
git checkout -b test-regression
# (introduce bug)
# Push PR
# CI must fail with a clear "FP rate regressed from X% to Y%" message.
```

### Phase B7 — Public benchmark publication

**Goal:** The benchmark is publishable as a research artifact and as
marketing collateral.

**Tasks:**
1. Strip any customer-specific data; ensure all upstreams referenced are
   public.
2. Publish dataset + harness as a separate open-source repo
   (`forkguard/benchmark`).
3. Write a methodology paper / blog post documenting:
   - Status taxonomy and rationale
   - Trust hierarchy for labels
   - Per-status metrics, with rationale for asymmetric FP/FN treatment
   - Initial results
4. Submit to relevant venues (USENIX, supply-chain security workshops). The
   benchmark itself can be a published contribution independent of the
   commercial product.

**Verification gate (and final completion criterion):**
- Benchmark repo is public and reproducible by an external party.
- Documentation is sufficient for a third party to add new examples.
- At least one external party has run the benchmark against a different tool
  (Snyk, Black Duck, Grype) and the results are recorded in
  `comparisons/`.

---

## 9. Operating principles

A few principles to enforce in benchmark development:

**The benchmark is a contract, not a target.** Goodhart applies: optimizing
*against* the benchmark eventually breaks the underlying signal. Periodically
add new examples drawn from real-world forks and advisories we haven't seen
before. Reserve 20% of new examples as a held-out validation set the team
isn't allowed to look at directly.

**Labels can be wrong.** When ForkGuard predicts contrary to a Trust A label,
the first hypothesis is "ForkGuard is wrong." The second hypothesis is "the
vendor advisory is wrong." Sometimes the second is true — vendors do make
mistakes. Disagreements with Trust A are documented and re-reviewed; if the
label is wrong, fix it and credit the disagreement as a bug we caught.

**Public reproducibility is the highest trust signal.** Anything we publish
about ForkGuard's accuracy is backed by a published benchmark someone else
can run. This protects against the credibility cliff that hits every security
vendor that ships unfalsifiable numbers.
