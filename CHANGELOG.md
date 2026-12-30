# Changelog

## 1.21.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.20.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.19.0 — work-in-progress checkpoint

### Bug Fix

- Fixed boundary expansion logic in `_recommend_from_pareto_knee` function (`backend/app/services/tuning_engine.py`). The original code incorrectly reset the narrowed hyperparameter search range to the full observed range when the Pareto knee point was at the boundary, instead of expanding outward from the boundary as intended. The fix removes this incorrect expansion and relies on ±20% range narrowing with clamping, which correctly expands the search range outward from the knee point when it is at the boundary of the observed range.

Partial code published for continued development. Known issues: STATUS.md.

## 1.18.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.17.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.16.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.15.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## [1.7.0] - 2026-10-18

## 1.6.0 — 2026-10-18

### Added
- **Run Annotation: Inline Tag & Note Editing**:
  - Implemented `PUT /api/v1/runs/{id}` endpoint with RBAC requiring analyst or admin role (`ROLE_ANALYST`), denying viewer role with 403 Forbidden.
  - Comprehensive audit logging recording `UPDATE_RUN` events with previous and updated annotations.
  - Interactive frontend controls in the run inspection modal allowing analyst and admin users to edit tags and freeform markdown notes inline.
  - Full end-to-end integration and workflow test coverage in backend pytest (`test_run_annotation_update`) and frontend vitest (`client_integration.test.ts`).

## 1.5.0 — 2026-10-14

### Added
- **Multi-Metric Composite Ranking & Variant Leaderboard**:
  - Composite scoring combining normalized Pareto objective scores (across multiple conflicting metrics) with cross-seed statistical significance (Welch's t-test p-values and Cohen's d effect sizes).
  - Configurable weighting between Pareto and significance components (default 50/50).
  - Sortable variant leaderboard ranking table with rank, composite score breakdown, Pareto frontier/knee indicators, metric values, sample sizes, p-values, and effect sizes.
  - Support for both raw runs and variant-aggregated modes (mean/median) matching Pareto chart controls.
  - Backend engine: `backend/app/services/leaderboard_engine.py` with deterministic algorithm.
  - API endpoint: `POST /api/v1/analysis/leaderboard` with `LeaderboardRequest`/`LeaderboardResponse` schemas.
  - Frontend: `Leaderboard` component integrated as new "Leaderboard" tab alongside Pareto, Cross-Seed, Sensitivity, and Artifacts.
  - Full test coverage: `backend/tests/test_experiment_workflows.py::test_leaderboard_composite_ranking_api`.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## [1.4.0] - 2026-10-08

## [1.3.0] - 2026-10-07

## [1.2.0] - 2026-10-07

## [1.1.0] - 2026-10-07

## Unreleased

- Support multi-seed variant-aggregated Pareto trade-off optimization (`aggregate_by_variant` flag with `mean` and `median` methods) in the Pareto analysis API (`POST /api/v1/analysis/pareto`), computing non-dominated frontiers over model variants rather than raw noisy runs.
- Add frontend toggle in Pareto chart controls to switch between individual runs and variant-aggregated trade-offs with sample size $N$ metadata and aggregation method badges.
- Add CSV export endpoint (`GET /api/v1/export/runs.csv`) for tabular metrics and hyperparameter export with optional variant filtering.
- Support generalized metric optimization direction detection across loss, latency, error, perplexity, memory, and cost metrics.
- Add experiment bundle import workflow in the frontend with file upload and JSON editor.
- Add run detail inspection modal in frontend accessible from run table rows and Pareto chart points.
- Fix hypothesis test outcome badge logic in `CrossSeedCard` to accurately differentiate significant gains, degradations, and inconclusive seed variance.
- Fix backend CI package imports by running pytest from the repository root.
- Fix the backend Docker build context and missing target package directory.
- Exclude local dependencies and runtime data from the Docker build context.
- Run real backend and frontend container health smoke checks in CI.

## [1.0.0] - 2026-10-07

All notable changes to the Experiment Comparison Hub will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-10-07

### Added
- **Multi-Objective Pareto Trade-Off Optimization**:
  - Non-dominated sorting algorithm to calculate the Pareto frontier across conflicting objectives (e.g., accuracy vs. latency, throughput vs. memory).
  - Normalized knee point compromise detection minimizing Euclidean distance to the ideal utopia vector.
  - Hypervolume indicator calculation (exact step-wise 2D skyline and Monte Carlo integration for higher dimensions).
  - Interactive SVG Pareto frontier chart with real-time hover inspection, skyline curves, and knee point highlights.

- **Cross-Seed Statistical Significance & Hypothesis Testing**:
  - Multi-seed metric aggregation including parametric (mean, standard deviation, standard error) and non-parametric statistics (median, IQR).
  - Dual 95% confidence intervals: Student's t-distribution for small sample sizes and percentile empirical bootstrap resampling.
  - Welch's two-sample t-test (two-tailed, unequal variance) and Mann-Whitney U rank-sum test against random seed variance.
  - Effect size quantification via Cohen's d (pooled standard deviation) and Cliff's delta non-parametric delta.
  - Statistical power notices alerting users when seed counts (N < 3–5) are underpowered.

- **Hyperparameter Sensitivity & Cryptographic Artifact Registry**:
  - Parameter importance ranking evaluated via Spearman rank correlation and Pearson correlation against target metrics.
  - SHA-256 cryptographic checksum calculation and integrity verification for model checkpoints and evaluation artifacts.
  - Pairwise run diff analyzer comparing configuration parameters and metric divergence side-by-side.

- **Opt-In Grounded Advisory Explanation**:
  - Domain advisory synthesis strictly grounded in calculated empirical evidence (Pareto knee points, Welch's t-test p-values, and effect sizes).
  - Deterministic offline fallback engine operating without external API credentials.
  - External adapter support for OpenAI-compatible endpoints, Anthropic Messages API, Gemini generateContent REST, and Ollama.
  - Redaction of sensitive credentials and bounded network timeouts.

- **Authentication & Security Infrastructure**:
  - OpenID Connect (OIDC) authorization-code flow with PKCE, state, and nonce validation via Keycloak.
  - Cryptographically signed HttpOnly SameSite session cookies with double-submit CSRF protection on mutation routes.
  - Role-Based Access Control (RBAC) enforcing `admin`, `analyst`, and `viewer` tiers across all endpoints.
  - Explicit local demo mode persona switching refused at startup in production environments.
  - Immutable audit trail recording mutations, actors, timestamps, and network origins.

- **Deployment & Developer Tooling**:
  - Multi-stage Dockerfiles with non-root runtime users for backend and frontend.
  - `compose.yaml` orchestrating backend, frontend, and Keycloak with persistent volumes and healthchecks.
  - Automated CI workflow validating backend pytest suites, frontend Vitest tests, typechecking, Vite production builds, and container builds.
