# Kepler-371

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137550286 | 8 | 30 min, 10 min, 2 min | 70,524 | 2458683 to 2460559 |
| Kepler | kplr003548044 | 17 | 29 min, 59 s | 162,448 | 2454965 to 2456391 |

## Kepler-371 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.82) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 18.9) | — | 0.01784 +0.00069 −0.00062 | 88.56 +0.08 −0.08 | 0.847 +0.017 −0.018 | 33.66 +1.34 −1.26 | 4.454 +0.129 −0.122 | 318 +25 −22 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455690.00020 ± 0.00371, P 34.7632556 ± 0.000313 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-371 b folded, Kepler](figures/Kepler-371_b_kepler_fold.svg)

## Kepler-371 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.92) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | folded (SNR 14.4) | — | 0.01468 +0.00050 −0.00046 | 89.31 +0.08 −0.06 | 0.637 +0.037 −0.046 | 52.64 +2.17 −1.87 | 7.799 +0.152 −0.176 | 216 +15 −13 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455676.24669 ± 0.00677, P 67.9682144 ± 0.00112 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-371 c folded, Kepler](figures/Kepler-371_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-371 b, Kepler-371 c subtracted; 70,150 points over 1875.84 d, white noise 8933 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.95753 d | 135700 | 1.84 | 37.06 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 10, -18.0σ; another planet's transit or a gap's edge?)) |
| 88.25945 d | 118200 | 1.85 | 35.2 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, -18.8σ; another planet's transit or a gap's edge?)) |
| 64.09368 d | 117100 | 1.85 | 34.81 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, -19.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.5σ; odd/even depths differ by 25.7σ (18980 and 193910 ppm): an eclipsing binary at 128.1874 d?) |
| 86.38896 d | 117800 | 1.2 | 26.45 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, -11.6σ; another planet's transit or a gap's edge?)) |
| 71.30272 d | 60900 | 1.84 | 25.73 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.5σ; odd/even depths differ by 34.7σ (10091 and 194271 ppm): an eclipsing binary at 142.6054 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-371 b, Kepler-371 c subtracted; 161,877 points over 1426.42 d, white noise 192.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.078734 d | 65.24 | 0.86 | 5.806 | 12 | alias |
| 27.61575 d | 93.66 | 1.75 | 5.579 | 44 | candidate |
| 12.4353 d | 80.07 | 1.09 | 5.425 | 21 | alias |
| 1.211821 d | 34.51 | 0.548 | 5.415 | 60 | candidate |
| 1.396983 d | 23.32 | 1.25 | 5.154 | 484 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

