# Kepler-995

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120315006 | 3 | 2 min | 50,713 | 2460313 to 2460533 |
| Kepler | kplr004035640 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-995 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | 39 | 14.3 | 0.03156 +0.00060 −0.00057 | 89.84 +0.12 −0.15 | 0.133 +0.121 −0.097 | 47.23 +1.02 −1.15 | 4.650 +0.096 −0.083 | 996 +38 −35 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 39 times over 3.9 yr; T0 2455652.350426 ± 0.004360, P 28.26732320 ± 3.2e-4 d; χ²ᵣ 9.227, scatter 51.08 min (median error 14.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -38700 ± 53000 ms/yr (ΔBIC -1.248).

![O − C of Kepler-995 b](figures/Kepler-995_b_oc.svg)

**Velocities:** no velocities.

![Kepler-995 b folded, Kepler](figures/Kepler-995_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-995 b subtracted; 50,402 points over 220.278 d, white noise 17840 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.26517 d | 12820 | 3.38 | 8.237 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 25.39351 d | 9270 | 2.68 | 7.82 | 4 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 8, 3.9σ; another planet's transit or a gap's edge?)) |
| 20.63217 d | 9422 | 3.33 | 7.374 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 10, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (2786 and 12876 ppm): an eclipsing binary at 41.2643 d?) |
| 12.69708 d | 7015 | 2.62 | 7.16 | 6 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 17, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (9291 and 2529 ppm): an eclipsing binary at 25.3942 d?) |
| 13.58279 d | 9123 | 3.15 | 7.153 | 4 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 16, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-995 b subtracted; 64,546 points over 1459.45 d, white noise 381 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.51324 d | 141 | 2.97 | 6.74 | 72 | candidate (one transit deviates (epoch 50, 5.6σ; another planet's transit or a gap's edge?)) |
| 17.5078 d | 118.5 | 3.32 | 6.208 | 76 | candidate (one transit deviates (epoch 52, 5.9σ; another planet's transit or a gap's edge?)) |
| 11.89279 d | 176.3 | 0.958 | 6.07 | 0 |  (0 transits with data) |
| 4.526524 d | 73.13 | 2.02 | 5.889 | 296 | candidate (inconsistent depths: χ²/dof 1.4) |
| 9.042295 d | 109.2 | 1.75 | 5.765 | 146 | candidate (inconsistent depths: χ²/dof 2.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

