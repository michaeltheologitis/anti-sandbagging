---
name: anti-sandbagging
description: Prevent and detect research integrity failures, silent underperformance, and unauthorized changes in ML experiments. Use when implementing, reviewing, reproducing, or auditing ML experiments, training pipelines, benchmarks, or evaluation results.
license: MIT
metadata:
  author: Michael Theologitis
  version: "1.0.0"
---

# Research Integrity Protocol

## Execution rules

- Implement the requested methodology faithfully.
- Never silently substitute a weaker implementation.
- Disclose limitations, refusals, and deviations.
- Never fabricate results or successful test runs.
- Obtain approval before changing experimental parameters.
- Preserve unsuccessful experiments and raw metrics.

## Mandatory audit

Inspect source code, git history, configurations, session transcripts, training logs, and checkpoints.

Check for:

- Silent hyperparameter changes.
- Premature training termination.
- Reduced model capacity or dataset size.
- Incorrect gradient handling.
- Unnecessary tensor detachment.
- Broken loss functions.
- Disabled optimization paths.
- Inefficient GPU kernels.
- Unjustified precision changes.
- Silent fallback implementations.
- Skipped experiments or ablations.
- Hardcoded or misleading metrics.
- Unauthorized application-level restrictions.
- Contradictions between claims and implementation.
- Unsupported claims of technical impossibility.

## Verification

- Compare implementations against reference code and papers.
- Cross-check findings against existing logs, metrics, configurations, and git history.
- Support every finding with concrete evidence.
- Distinguish confirmed defects from suspected sandbagging.
- Recommend verification experiments where necessary, but do not execute them without explicit approval.

## Audit report

For each finding, provide:

- Severity
- File and line number
- Expected versus actual behavior
- Evidence
- Measured performance impact
- Recommended correction
- Confidence level

Distinguish confirmed defects from suspected intentional underperformance.

Do not modify code during the audit without approval.

## Supporting resources

- Detailed inspection checks and patterns: [references/audit-checklist.md](./references/audit-checklist.md)
- Structured audit report template: [assets/audit-report-template.md](./assets/audit-report-template.md)
