# Lab standards adopted

Current lab pin (2026-12-01): [`9867b869b3188e764b1ee78855e4e32e1760161e`](https://github.com/Ardynai/locus-evolution-lab/tree/9867b869b3188e764b1ee78855e4e32e1760161e).

The original checklist and its dated decisions follow.

Which locus-evolution-lab standards this repo follows, read at lab commit `e3d6f84` (`private/standards/`) on 2026-10-19. Each standard keeps the only copy of its rules; below is its adoption checklist, ticked with the path that satisfies it, or marked n/a with the reason.

## Planner Operating Doctrine — adopted

- [x] `docs/runbooks/pr-merge-gate.md` — CI green at the exact head; builder may merge its own green PR; planner corroborates.

## CI Doctrine — adopted (first CI)

- [x] `.github/workflows/ci.yml`: `tests` (compile + `pytest` over the stub-backend suite), `workflow-doctrine`, and the `ci-green` aggregator.
- [ ] Branch protection requires only **CI green** — founder action (free on a public repository).
- [x] `permissions: contents: read`; no `secrets.*` (public repository; nothing in CI needs one); no `pull_request_target`.
- [x] Both actions pinned to commit SHAs; `pytest` pinned to `9.1.1`; `scripts/ci/check-workflow-doctrine.mjs` enforces the pins.
- [x] End-state checks: n/a — no deploy or publish job.

## Cost Gate — not adopted

No hosted spend: public repository (free runners); cloud backends are the operator's own and never run in CI.

## Scanner Logs — n/a

No secret or PII scanner. `terminalia/safety.py` is a content-safety gate on generated worlds, not a scanner that reports findings.

## Data Deletion & Retention — not instanced here

Terminalia runs on the operator's machine. Video ingestion keeps the source hash and an uploader consent note (`world.video_provenance`); uploaded videos can show people. Instance the standard before any hosted or multi-user ingestion.

## Remote

The founder's local checkout had no `origin`; it now points at `Ardynai/worldgen-forge` (GitHub redirects `Ardynai/terminalia` there). The older `github-fallback` remote names the same repository.

## Re-pin 2026-12-01: e3d6f84 → `9867b86`

| Rule | Status | Old pin → new pin | Change class | Outcome | Evidence on product main |
| --- | --- | --- | --- | --- | --- |
| Planner (`private/standards/PLANNER-OPERATING-DOCTRINE.md`) | adopted | `e3d6f84` → `9867b86` | unchanged | Adopted, re-confirmed at 9867b86. Existing checklist scope and recorded exceptions retained. | [docs/governance/locus-adoption.md:7](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/governance/locus-adoption.md#L7); [docs/runbooks/pr-merge-gate.md:7](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/runbooks/pr-merge-gate.md#L7) |
| CI (`private/standards/CI-DOCTRINE.md`) | adopted | `e3d6f84` → `9867b86` | new obligation | Adopted, gap: binary-budget job not yet in the aggregator (CI Doctrine at 9867b86). | [docs/governance/locus-adoption.md:11](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/governance/locus-adoption.md#L11); absent: searched workflows and CI scripts for binary budget, binary-budget-exception, added binaries, binary size/count and maxBinary |
| Cost (`private/standards/COST-GATE.md`) | deferred | `e3d6f84` → `9867b86` | unchanged | Deferred, re-confirmed at 9867b86. Free public runners. Operator pays for cloud backends. The public runner and operator-funded optional backends remain the recorded model. | [docs/governance/locus-adoption.md:19](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/governance/locus-adoption.md#L19); [docs/runbooks/pr-merge-gate.md:17](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/runbooks/pr-merge-gate.md#L17); [README.md:65](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/README.md#L65) |
| Scanner (`private/standards/SCANNER-LOGS.md`) | deferred | `e3d6f84` → `9867b86` | unchanged | Deferred, re-confirmed at 9867b86. No findings-producing scanner. The ingestion pipeline applies a content-safety gate. A repo-owned findings-producing secret or PII scanner was not identified. | [docs/governance/locus-adoption.md:23](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/governance/locus-adoption.md#L23); [docs/how-it-works/video-ingestion.md:12](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/how-it-works/video-ingestion.md#L12) |
| Deletion (`private/standards/DATA-DELETION-RETENTION-POLICY.md`) | deferred | `e3d6f84` → `9867b86` | unchanged | Deferred, re-confirmed at 9867b86. On-device ingestion. Revisit before hosting or multi-user ingestion. The ingestion flow keeps a hash and consent note. A hosted or multi-user intake was not identified on main. | [docs/governance/locus-adoption.md:27](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/governance/locus-adoption.md#L27); [docs/how-it-works/video-ingestion.md:11](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/docs/how-it-works/video-ingestion.md#L11) |

## December 1 follow-up (Card Q3)

These decisions supersede the corresponding rows above. The lab pin is `9867b86`.

| Rule | Decision | Evidence at product main |
| --- | --- | --- |
| Cost Gate | Adopted (Josh, 2026-12-01), gap: spend ceiling not yet recorded as data per the Cost Gate | The operator can select a metered RunPod serverless backend for generation. Searched tracked files for approved.json, hardMaxMonthly, provider ceilings and spend or budget limits. [README.md:34](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/README.md#L34), [README.md:69](https://github.com/Ardynai/worldgen-forge/blob/eccf11b89479afb186f892f5f38cba0b5c2c8596/README.md#L69) |
