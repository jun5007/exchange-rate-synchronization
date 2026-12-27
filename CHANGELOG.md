# Changelog

## [Unreleased]

### Added
- Pooled comparison against zero and historical-mean predictions, a month-level bootstrap interval, and an optional seed argument.
- Results of the public script on the retained original input, including the finding that the synchronization feature shows no measurable benefit.

### Changed
- The analysis script now stops with an instruction instead of installing packages by itself.

## [0.2.0] - 2026-12-16

### Added
- Reorganized the bilingual project README around the original team research, individual contributions, public implementation scope, and reproducibility limits.
- Added portfolio summary, contribution record, research story, and reproducibility documentation.
- Added a lightweight GitHub Actions R syntax check.
- Added citation metadata for the associated conference paper.

### Clarified
- The public R script is a separate portfolio implementation and does not reproduce the complete original pipeline.
- Original input data and team-internal materials remain excluded.
- Historical model performance is not claimed as independently revalidated.
