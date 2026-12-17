# Kepler-370

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137411225 | 2 | 2 min | 36,348 | 2460507 to 2460559 |
| Kepler | kplr005706595 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-370 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.61) | — | — | — | — | — | — | — | not run |
| Kepler | 293 | folded (SNR 14.9) | — | 0.01247 +0.00043 −0.00042 | 88.85 +0.79 −0.80 | 0.233 +0.152 −0.158 | 11.47 +0.46 −0.47 | 2.979 +0.129 −0.120 | 156 +11 −10 | ok, 288 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 316 transits folded at one period: T0 2455696.23599 ± 0.00244, P 4.5794558 ± 0.0000265 d, 155 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-370 b folded, Kepler](figures/Kepler-370_b_kepler_fold.svg)

## Kepler-370 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 17.6) | — | 0.01992 +0.00064 −0.00066 | 88.60 +0.13 −0.14 | 0.736 +0.035 −0.040 | 30.00 +1.48 −1.48 | 3.422 +0.107 −0.102 | 397 +26 −26 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455695.53999 ± 0.00289, P 19.0231474 ± 0.000131 d, 342 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-370 c folded, Kepler](figures/Kepler-370_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-370 b, Kepler-370 c subtracted; 36,186 points over 52.6537 d, white noise 33110 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.09445 d | 23590 | 2.04 | 8.296 | 3 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 17.28672 d | 24250 | 1.83 | 8.085 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 15.70013 d | 32980 | 0.875 | 7.655 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (14369 and 42191 ppm): an eclipsing binary at 31.4003 d?) |
| 12.20242 d | 17860 | 1.44 | 6.899 | 5 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 1, 5.3σ; another planet's transit or a gap's edge?)) |
| 4.134638 d | 14320 | 0.664 | 5.831 | 12 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 3, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-370 b, Kepler-370 c subtracted; 64,572 points over 1459.45 d, white noise 385.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8836142 d | 109.7 | 0.185 | 6.19 | 0 |  (0 transits with data) |
| 7.854433 d | 121.2 | 1.18 | 5.768 | 70 | candidate |
| 3.700488 d | 95.91 | 0.815 | 5.58 | 0 |  (0 transits with data) |
| 2.36687 d | 88.19 | 0.611 | 5.516 | 0 |  (0 transits with data) |
| 0.9047019 d | 64.2 | 0.4 | 5.262 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

