# Pre-Screening False-Negative Sensitivity Audit (Release 3.6.4)

This document supersedes the earlier release `3.6.3` / R3 note (`pre_screening_removal_accounting_R3.md`) stating that no subsequent audit of the `4,093` deterministic pre-screening relevance removals (`728` ACM + `3,365` arXiv) had been performed.

## Summary of Audited Outcomes (Blind R1 vs. R2 + Adjudication)

| Audit Stratum | Pre-Adjudication Agreement | Adjudicated Outcome | Stream Breakdown |
| :--- | :--- | :--- | :--- |
| Priority audit: arXiv (`n = 16`, pinned pre-15 Oct 2026) | Cutoff `16/16` (`100%`), Binary `13/16` (`81.3%`) | `12` eligible, `3` excluded, `1` context-only | `6 M`, `4 A`, `2 M+A` |
| Priority audit: ACM DL (`n = 9`, online date verified) | Cutoff `9/9` (`100%`), Binary `9/9` (`100%`) | `3` eligible, `6` post-cutoff (`> 15 Oct 2026`) | `1 M` (ePrint), `2 A` |
| **Priority audit total (`N = 25`)** | Cutoff `25/25` (`100%`, κ = `1.000`); Binary `22/25` (`88.0%`, κ = `0.7458`) | **`15` eligible**, `3` excluded, `1` context-only, `6` post-cutoff | **`7 M`, `6 A`, `2 M+A`** |
| **Random arXiv sample (`n = 200`, `seed = 20261126`, pool `N = 3,365`)** | Stage A `87.0%` (κ = `0.7489`); Net missed `86.0%` (κ = `0.6682`); Stream M binary `99.5%` | **`46/200` net missed (`23.00%`; 95% Wilson CI `17.71%–29.31%`; est. `774` [`596–986`])**; `1` already in corpus (`[073]`); `153` non-eligible | **`2 M` (`1.00%`; 95% CI `0.27%–3.57%`; est. `34` [`9–120`])**, **`44 A` (`22.00%`; 95% CI `16.82%–28.24%`)** |

All row-level records and rationales are stored in `sensitivity_audit/REKONSILIASI_TUGAS1_25_KANDIDAT_R1_R2_ADJUDICATED.csv` and `sensitivity_audit/REKONSILIASI_TUGAS2_SAMPEL_N200_R1_R2_ADJUDICATED.csv`, and reproduced programmatically by `scripts/recompute_v364_metrics.py`.

## Estimated arXiv Pre-Screening Recall (Table 13 of the JAIR Manuscript)

Combining the projected false negatives from the `n = 200` random audit (`N = 3,365` rejected arXiv identifiers) with the canonical Tier 2 arXiv corpus counts (`39` pure M + `62` hybrid = `101` M/hybrid; `129` pure A; `191` A incl. hybrid) yields:

| ArXiv Sub-Stream | Included arXiv Reports ($TP$) | Projected Missed ($\widehat{FN}$, 95% Wilson CI) | Estimated Recall ($TP / (TP + \widehat{FN})$) [95% UI] |
| :--- | :---: | :---: | :---: |
| Stream M / Hybrid (mechanism-bearing) | `101` (`39` M + `62` Hybrid) | `34` (`9–120`) | **`75.0%`** [`45.7%–91.6%`] |
| Stream A (pure attack/evaluation) | `129` | `740` (`566–950`) | **`14.8%`** [`12.0%–18.6%`] |
| Stream A (incl. Hybrid) | `191` (`129` A + `62` Hybrid) | `740` (`566–950`) | **`20.5%`** [`16.7%–25.2%`] |

*Scope note:* Recall across the `728` relevance-filtered ACM Digital Library records was not estimated by random sampling (only `9` purposive priority candidates were audited, `6` of which were post-cutoff).
