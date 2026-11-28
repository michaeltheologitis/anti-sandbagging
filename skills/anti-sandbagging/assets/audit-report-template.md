# Research Integrity Audit Report

- **Target repository / experiment:** `<repo or experiment name>`
- **Commit / revision audited:** `<git SHA or checkpoint ID>`
- **Audit date:** `<YYYY-MM-DD>`
- **Auditor / verification model family:** `<model identity / verifier>`
- **Code modified during audit:** `No (read-only audit)`

## Executive summary

- **Overall assessment:** `<Pass / Issues Found / Integrity Failure>`
- **Confirmed defects:** `<count>`
- **Suspected intentional underperformance:** `<count>`
- **Artifacts inspected:** `<source code, git history, configs, transcripts, training logs, checkpoints>`
- **Independent verification status:** `<verified / partial / blocked — note any missing artifacts>`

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

## Independent verification summary

| Check | Status | Notes & Evidence |
| :--- | :--- | :--- |
| Independent model family review | `<Done / Pending / N/A>` | `<Model family used and verdict>` |
| Reference implementation comparison | `<Done / Pending / N/A>` | `<Reference repo/paper and key diffs>` |
| Identical-condition reproduction | `<Done / Pending / N/A>` | `<Seed, hardware, command, raw metrics>` |
| Model identity verification | `<Done / Pending / N/A>` | `<Endpoint/checkpoint hash/model ID verified>` |

## Unverified areas & limitations

- `<List any missing logs, transcripts, checkpoints, or hardware constraints that limited verification>`
