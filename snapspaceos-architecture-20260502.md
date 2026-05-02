# SnapSpaceOS Architecture

Publication Date: 2026-05-02

## Three-Layer Pipeline

1. JQS Jury: Multi-perspective evaluation. Minimum 5-juror quorum, dynamic personality rotation, domain-expert expansion (5+2). STRICT and ANALYZE modes.

2. Kernel Gate: Execution boundaries, rate limits, budget, permissions, replay protection (idem_key), freeze/recovery.

3. Trace Integrity: SHA-256 hash-linked append-only log. Fork detection. Independent verification.

## Key Claims

- Local-first: entire pipeline on $35 hardware, zero internet required
- Dynamic juror pool: personalities rotate after N executions
- Multi-vertical: validated across financial trading, terminal access, bioethics, health monitoring, general governance
- Performance: p95 59ms at 200 VU on 2-core commodity hardware
