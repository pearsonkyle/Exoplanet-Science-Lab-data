# Kepler-157

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003745690 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-157 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 771 | folded (SNR 36) | — | 0.01150 +0.00034 −0.00034 | 87.58 +1.51 −1.56 | 0.240 +0.142 −0.147 | 5.67 +0.19 −0.19 | 2.285 +0.071 −0.054 | 132 +8 −8 | ok, 331 windows |

Kepler: too shallow to time transit by transit; all 829 transits folded at one period: T0 2455695.11814 ± 0.00189, P 1.7323464 ± 0.00000779 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-157 b folded, Kepler](figures/Kepler-157_b_kepler_fold.svg)

## Kepler-157 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 99 | folded (SNR 46.4) | — | 0.01893 +0.00038 −0.00039 | 89.28 +0.40 −0.34 | 0.282 +0.120 −0.153 | 22.46 +0.70 −0.94 | 4.495 +0.083 −0.062 | 358 +15 −15 | ok, 97 windows |

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455695.24737 ± 0.00382, P 13.5405627 ± 0.000123 d, 377 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-157 c folded, Kepler](figures/Kepler-157_c_kepler_fold.svg)

## Kepler-157 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 189 | folded (SNR 19.8) | — | 0.01508 +0.00085 −0.00085 | 86.63 +0.21 −0.23 | 0.847 +0.024 −0.028 | 14.38 +0.60 −0.59 | 2.092 +0.130 −0.091 | 227 +26 −25 | ok, 53 windows |

Kepler: too shallow to time transit by transit; all 206 transits folded at one period: T0 2455697.30418 ± 0.00183, P 7.0256880 ± 0.0000306 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-157 d folded, Kepler](figures/Kepler-157_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-157 b, Kepler-157 c, Kepler-157 d subtracted; 64,613 points over 1459.45 d, white noise 212.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.1968 d | 197.6 | 3.07 | 7.806 | 15 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 4, 10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (109 and 313 ppm): an eclipsing binary at 188.3936 d?) |
| 97.95732 d | 221.8 | 2.42 | 7.739 | 13 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, 10.5σ; another planet's transit or a gap's edge?)) |
| 76.9251 d | 185.2 | 2.73 | 7.575 | 17 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 5, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (279 and 101 ppm): an eclipsing binary at 153.8502 d?) |
| 90.64678 d | 187.5 | 3.63 | 7.509 | 12 | residue (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 4, 10.1σ; another planet's transit or a gap's edge?)) |
| 91.79431 d | 214.4 | 2.36 | 7.414 | 14 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, 10.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

