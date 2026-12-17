# Kepler-835

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164527012 | 3 | 2 min | 47,145 | 2460480 to 2460559 |
| Kepler | kplr009264949 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-835 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | folded (SNR 18) | — | 0.02001 +0.00071 −0.00063 | 88.94 +0.65 −0.64 | 0.350 +0.168 −0.209 | 18.83 +1.15 −1.43 | 4.411 +0.145 −0.131 | 400 +29 −25 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455715.87238 ± 0.0038, P 11.4191885 ± 0.000106 d, 370 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-835 b folded, Kepler](figures/Kepler-835_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-835 b subtracted; 46,878 points over 79.3176 d, white noise 45320 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.30869 d | 20680 | 2.44 | 6.854 | 4 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 1, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (30279 and 11652 ppm): an eclipsing binary at 30.6174 d?) |
| 12.2337 d | 8650 | 7.54 | 5.886 | 6 | unstable (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 2, 5.7σ; another planet's transit or a gap's edge?)) |
| 7.651286 d | 10400 | 2.8 | 5.804 | 10 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 3, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (19286 and 4590 ppm): an eclipsing binary at 15.3026 d?) |
| 8.738775 d | 12770 | 2.49 | 5.652 | 7 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 2, 5.6σ; another planet's transit or a gap's edge?)) |
| 2.889484 d | 8993 | 1.52 | 5.583 | 24 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 8, 5.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-835 b subtracted; 62,967 points over 1421.18 d, white noise 591.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.060047 d | 264.5 | 0.427 | 5.986 | 0 |  (0 transits with data) |
| 11.56328 d | 203.8 | 1.48 | 5.58 | 105 | residue |
| 9.40458 d | 199.5 | 1.13 | 5.427 | 45 | candidate |
| 0.71402 d | 94.67 | 0.349 | 5.139 | 0 |  (0 transits with data) |
| 8.33151 d | 149.6 | 1.57 | 5.039 | 151 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

