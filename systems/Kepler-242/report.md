# Kepler-242

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120899945 | 2 | 2 min | 30,818 | 2460480 to 2460533 |
| Kepler | kplr006428700 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-242 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 162 | folded (SNR 51.2) | — | 0.02721 +0.00055 −0.00043 | 89.62 +0.27 −0.32 | 0.146 +0.122 −0.104 | 22.01 +0.55 −0.50 | 2.881 +0.057 −0.070 | 740 +30 −23 | ok, 157 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 177 transits folded at one period: T0 2455691.82308 ± 0.00238, P 8.2039624 ± 0.0000463 d, 849 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-242 b folded, Kepler](figures/Kepler-242_b_kepler_fold.svg)

## Kepler-242 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 93 | folded (SNR 23.2) | — | 0.02149 +0.00074 −0.00065 | 89.45 +0.33 −0.24 | 0.318 +0.127 −0.190 | 33.07 +1.17 −1.15 | 3.227 +0.132 −0.107 | 462 +32 −27 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455701.24013 ± 0.00263, P 14.4964405 ± 0.0000905 d, 474 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-242 c folded, Kepler](figures/Kepler-242_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-242 b, Kepler-242 c subtracted; 30,619 points over 53.2488 d, white noise 26820 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.05111 d | 27520 | 1.9 | 9.229 | 3 | unstable (single event: one transit carries 67% of the SNR²) |
| 26.54961 d | 33620 | 2.37 | 8.347 | 1 |  (1 transit with data; odd/even depths differ by 3.2σ (-338 and 33623 ppm): an eclipsing binary at 53.0992 d?) |
| 17.61648 d | 24550 | 1.55 | 7.405 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (13455 and 38596 ppm): an eclipsing binary at 35.2330 d?) |
| 20.47092 d | 20360 | 2.15 | 7.236 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (9021 and 34972 ppm): an eclipsing binary at 40.9418 d?) |
| 12.99238 d | 17860 | 1.18 | 6.496 | 4 | candidate (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-242 b, Kepler-242 c subtracted; 64,541 points over 1459.45 d, white noise 399.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.61977 d | 332.6 | 2.41 | 6.921 | 21 | candidate (one transit deviates (epoch 7, 3.9σ; another planet's transit or a gap's edge?)) |
| 64.33338 d | 228.2 | 4.94 | 6.517 | 18 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 20, 7.5σ; another planet's transit or a gap's edge?)) |
| 0.7802236 d | 51.73 | 0.953 | 6.192 | 0 |  (0 transits with data) |
| 6.432553 d | 133.8 | 0.959 | 5.652 | 0 |  (0 transits with data) |
| 1.560468 d | 54.42 | 1.43 | 5.61 | 753 | alias (one transit deviates (epoch 824, 6.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
