# Kepler-268

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137348987 | 7 | 30 min, 10 min, 2 min | 51,515 | 2458683 to 2460533 |
| Kepler | kplr002854914 | 17 | 29 min, 59 s | 156,682 | 2454965 to 2456424 |

## Kepler-268 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 47 | folded (SNR 36.6) | — | 0.02002 +0.00037 −0.00031 | 88.69 +0.11 −0.11 | 0.712 +0.030 −0.033 | 31.15 +1.36 −1.27 | 4.643 +0.069 −0.064 | 401 +15 −12 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455682.98123 ± 0.00397, P 25.9340528 ± 0.000244 d, 356 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-268 b folded, Kepler](figures/Kepler-268_b_kepler_fold.svg)

## Kepler-268 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 7.12) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | 16 | 14.2 | 0.02223 +0.00047 −0.00045 | 89.38 +0.05 −0.05 | 0.742 +0.028 −0.036 | 68.08 +2.82 −2.67 | 6.568 +0.186 −0.131 | 494 +21 −20 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.9 yr; T0 2455826.144412 ± 0.002480, P 83.44590143 ± 4.8e-4 d; χ²ᵣ 1.441, scatter 16.36 min (median error 14.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10410 ± 70600 ms/yr (ΔBIC 2.741).

![O − C of Kepler-268 c](figures/Kepler-268_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-268 c folded, Kepler](figures/Kepler-268_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-268 b, Kepler-268 c subtracted; 51,253 points over 1849.77 d, white noise 11640 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 22.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.21649 d | 200100 | 3.62 | 48.36 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 29.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.1σ; odd/even depths differ by 40.1σ (46553 and 378286 ppm): an eclipsing binary at 126.4330 d?) |
| 86.92267 d | 200100 | 3.62 | 48.32 | 2 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 29.4σ; another planet's transit or a gap's edge?)) |
| 99.00735 d | 191500 | 3.62 | 46.56 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 30.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.1σ; odd/even depths differ by 47.8σ (27409 and 378300 ppm): an eclipsing binary at 198.0147 d?) |
| 49.50368 d | 191500 | 3.62 | 46.56 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 30.1σ; another planet's transit or a gap's edge?)) |
| 58.01278 d | 190300 | 3.62 | 46.12 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 30.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-268 b, Kepler-268 c subtracted; 156,298 points over 1459.45 d, white noise 186 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.47244 d | 149.1 | 2.57 | 6.611 | 16 | unstable |
| 1.281564 d | 38.72 | 0.479 | 5.796 | 50 | candidate |
| 3.95859 d | 47.58 | 0.962 | 5.777 | 17 | alias |
| 7.840581 d | 72.66 | 0.795 | 5.692 | 8 | alias |
| 18.42474 d | 61.67 | 2.54 | 5.67 | 69 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

