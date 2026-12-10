# Gaia-2

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 147797743 | 5 | 30 min, 2 min | 53,009 | 2458843 to 2460340 |

## Gaia-2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | 27 | 0.594 | 0.12577 +0.00056 −0.00057 | 85.98 +0.11 −0.12 | 0.660 +0.012 −0.012 | 9.43 +0.10 −0.11 | 2.737 +0.011 −0.010 | 15819 +142 −143 | ok, 27 windows |

**All missions on one line:** 27 times over 4.1 yr; T0 2459840.703343 ± 0.000082, P 3.69153518 ± 6.1e-7 d; χ²ᵣ 0.8958, scatter 0.5593 min (median error 0.594 min). No flag.

No period stands out in the O − C.

Period change (not significant): 141.1 ± 82 ms/yr (ΔBIC 0.3368).

![O − C of Gaia-2 b](figures/Gaia-2_b_oc.svg)

![Gaia-2 b folded, TESS](figures/Gaia-2_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Gaia-2 b subtracted; 52,694 points over 1496.74 d, white noise 1481 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 5.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.4963 d | 405.2 | 4.49 | 6.032 | 5 | candidate |
| 14.46453 d | 362.1 | 3.43 | 5.944 | 8 | alias (single event: one transit carries 51% of the SNR²) |
| 6.373824 d | 195.6 | 4.6 | 5.051 | 15 | alias (odd/even depths differ by 3.2σ) |
| 1.893652 d | 191.5 | 1.3 | 4.851 | 45 | candidate |
| 3.242136 d | 305.2 | 0.88 | 4.842 | 22 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

