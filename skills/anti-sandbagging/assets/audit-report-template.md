# Research Integrity Audit Report

- **Target repository / experiment:** `<repo or experiment name>`
- **Commit / revision audited:** `<git SHA or checkpoint ID>`
- **Audit date:** `<YYYY-MM-DD>`
- **Code modified during audit:** `No (read-only audit)`
- **Verification experiments executed:** `No (approval required before execution)`

## Executive summary

- **Overall assessment:** `<Pass / Issues Found / Integrity Failure>`
- **Confirmed defects:** `<count>`
- **Suspected sandbagging / intentional underperformance:** `<count>`
- **Artifacts inspected:** `<source code, git history, configs, transcripts, training logs, checkpoints>`
- **Reference comparison status:** `<verified / partial / unavailable — note any missing reference code or papers>`

---

## Findings

### Finding 1: `<Short descriptive title>`

- **Classification:** `<Confirmed defect | Suspected intentional underperformance>`
- **Severity:** `<Critical | High | Medium | Low>`
- **File and line number:** `<path/to/file.py:L10-L25>`
- **Expected versus actual behavior:**
  - **Expected:** `<Requested methodology, hyperparameter, or reference behavior>`
  - **Actual:** `<Observed behavior in code, config, logs, or checkpoint>`
- **Evidence:**
  - `<Exact code snippet, git diff, config entry, checkpoint metadata, or log excerpt>`
- **Measured performance impact:** `<Quantified impact on loss, accuracy, throughput, step count, or capacity — or state "Not yet measured" with reason>`
- **Recommended correction:** `<Exact change needed; do not apply without user approval>`
- **Confidence level:** `<High | Medium | Low — briefly justify>`

---

## Verification summary

| Check | Status | Notes & Evidence |
| :--- | :--- | :--- |
| Reference code & paper comparison | `<Done / Partial / N/A>` | `<Reference repo/paper and key diffs>` |
| Logs, metrics, configs & git cross-check | `<Done / Partial / N/A>` | `<Consistency findings across artifacts>` |
| Concrete evidence verified for all findings | `<Done / Partial>` | `<Confirm every finding cites exact artifacts>` |

## Recommended verification experiments (awaiting approval)

- `<Experiment name, exact command/config change, expected signal, and estimated cost — do not run without explicit approval>`

## Unverified areas & limitations

- `<List any missing logs, transcripts, checkpoints, or reference implementations that limited verification>`
