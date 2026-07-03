# Grace & Mercy Lutheran Ministries — AI Estate Sizing (Project 4, Normal Tier)

This repository contains the Normal-tier deliverables for Project 4: sizing
the storage and VRAM footprint of Grace & Mercy Lutheran Ministries' planned
AI workloads (local LLM, RAG vector store, supporting datasets).

## Contents

- **`SIZING.txt`** — the complete estate plan: model weight sizing (13B and
  70B candidates), vector database sizing, dataset estimates, total estate
  size, and a full storage tiering table. All arithmetic is shown.
- **`data_classification.yaml`** — governance/tiering policy, adapted from
  the course starter template, covering every asset named in SIZING.txt with
  a sensitivity label and retention window.
- **`evidence/`** — real command output used to ground the plan:
  - `estate_sizer_output.txt` — output of `code/estate_sizer.py`, used to
    cross-check the hand-computed sizing math.
  - `storage_audit_output.txt` — output of `code/storage_audit.sh`, used to
    ground the tiering table's hot (SSD) vs. cold (rotational) claims in
    real `df`/`lsblk` evidence.
- **`code/`** — the unmodified course starter scripts used to produce the
  evidence above (`estate_sizer.py`, `storage_audit.sh`, `pgvector_setup.sql`).

## Method

Per the assignment instructions, every number in `SIZING.txt` was computed by
hand first (formula shown inline), then cross-checked against
`code/estate_sizer.py`'s output. Where the two agree, the script output is
noted inline as `[checked: ...]`. The tiering table's real-evidence
requirement is satisfied by an actual run of `code/storage_audit.sh` in the
administrator's working environment (output in `evidence/storage_audit_output.txt`).

## Scope

This submission covers the **Normal tier** (100 pts) only: model weight
sizing, vector DB sizing, dataset estimates, total estate size, tiering
table, and `data_classification.yaml`. Medium-tier (KV-cache trade study,
live pgvector proof, Matryoshka analysis) and Hard-tier (steward's policy
memo) content is out of scope for this submission.
