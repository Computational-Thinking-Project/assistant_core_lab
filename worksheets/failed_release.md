# Lab 9 homework — simulate a failed release

Completed by **Trương Thành Đạt (`@Thanhdat3010`)** on branch `test/failed-release` ([PR #107](https://github.com/Computational-Thinking-Project/assistant_core_lab/pull/107)).

1. Created branch `test/failed-release` from `main`.
2. Intentionally added an unused `import os` (`ruff` `F401`) in `tests/test_config.py` in commit [`6cbcdda`](https://github.com/Computational-Thinking-Project/assistant_core_lab/commit/6cbcdda9655b399a0bc0864845d85a9802c4e072).
3. Opened [PR #107](https://github.com/Computational-Thinking-Project/assistant_core_lab/pull/107) and observed GitHub Actions and branch protection behavior, then pushed the fix in commit [`3e415c3`](https://github.com/Computational-Thinking-Project/assistant_core_lab/commit/3e415c319ea1340f87508be9d18d1ee6a848c00c).

| Question | Your answer |
|---|---|
| Which job failed? At which step? | Job `test` failed at Step 5: `Lint` (`ruff check .`). Subsequent steps (`Unit and integration tests`, `Red-team suite`, `Evaluation (offline stub model)`) were `skipped`. (CI run [`#47337096282`](https://github.com/Computational-Thinking-Project/assistant_core_lab/actions/runs/47337096282), job [`145055151785`](https://github.com/Computational-Thinking-Project/assistant_core_lab/actions/runs/47337096282/job/145055151785)) |
| Paste the key error line from the log | ``tests/test_config.py:5:8: F401 [*] `os` imported but unused`` (`Found 1 error.` / `##[error]Process completed with exit code 1.`) |
| Did the `docker` job run? Why / why not? | No — job `docker` ended with `completed / skipped` because `.github/workflows/ci.yml` defines `needs: test` on the `docker` job (`# only build images if the tests passed`), so GitHub Actions does not run `docker` when `test` fails. |
| Could this change be merged with branch protection on? | No — PR `#107` remained in `mergeable_state: blocked`. Classic branch protection on `main` (`enforcement_level: non_admins`) requires both `test` and `docker` status checks to pass (alongside the repository ruleset requiring 1 approving review), so the failed `test` check and skipped `docker` check blocked merging. |
| How did you fix it (commit link)? | Removed the unused `import os` from `tests/test_config.py` in commit [`3e415c3`](https://github.com/Computational-Thinking-Project/assistant_core_lab/commit/3e415c319ea1340f87508be9d18d1ee6a848c00c), after which GitHub Actions run [`#47337519289`](https://github.com/Computational-Thinking-Project/assistant_core_lab/actions/runs/47337519289) passed both `test` (`success`) and `docker` (`success`). |

## Screenshots

### Red run (before fix — `test` failed at `Lint`, `docker` skipped)

![Red CI run on PR #107](../docs/evidence/lab09/ci_red_run.png)

### Green run (after fix commit `3e415c3` — `test` and `docker` both passed)

![Green CI run on PR #107](../docs/evidence/lab09/ci_green_run.png)
