# Kepler-1710

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137316027 | 7 | 30 min, 2 min, 10 min | 81,623 | 2458683 to 2460367 |
| Kepler | kplr002444412 | 46 | 29 min, 59 s | 1,787,493 | 2454954 to 2456424 |

## Kepler-1710 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 6.28) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | 90 | 4.18 | 0.02752 +0.00045 −0.00048 | 88.85 +0.16 −0.14 | 0.556 +0.045 −0.059 | 27.78 +1.19 −1.01 | 3.540 +0.032 −0.035 | 757 +25 −26 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.28; 7.1 and above the same search at other phases are needed).

Kepler fit: 45 of 90 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 90 times over 4.0 yr; T0 2455779.529211 ± 0.001420, P 14.91097008 ± 5.5e-5 d; χ²ᵣ 22.36, scatter 19.74 min (median error 4.18 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 261.94 d, half-amplitude 25.26 ± 0.609 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.28e-37.

![O − C of Kepler-1710 b](figures/Kepler-1710_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1710 b folded, Kepler](figures/Kepler-1710_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1710 b subtracted; 81,258 points over 1684.07 d, white noise 3646 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.48718 d | 74480 | 1.38 | 56.26 | 1 | threshold (1 transit with data) |
| 61.65788 d | 74370 | 1.38 | 56.2 | 1 | alias (1 transit with data) |
| 95.28605 d | 62160 | 2.71 | 52.05 | 1 | alias (1 transit with data; odd/even depths differ by 22.5σ (5704 and 62057 ppm): an eclipsing binary at 190.5721 d?) |
| 83.48129 d | 18400 | 2.49 | 29.56 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 35.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.9σ; odd/even depths differ by 42.7σ (2524 and 63699 ppm): an eclipsing binary at 166.9626 d?) |
| 74.18412 d | 17360 | 2.49 | 29.56 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 36.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 42.3σ; odd/even depths differ by 42.9σ (3472 and 63608 ppm): an eclipsing binary at 148.3682 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1710 b subtracted; 1,782,022 points over 1470.43 d, white noise 498.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.6. Listed: 88.79953 d (200.4 ppm, SNR 11.97, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.79953 d | 200.4 | 2.61 | 11.97 | 13 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 39.2) |
| 99.88924 d | 123.3 | 5.17 | 11.14 | 13 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 33.8; odd/even depths differ by 7.7σ; odd/even depths differ by 7.5σ (38 and 203 ppm): an eclipsing binary at 199.7785 d?) |
| 62.29551 d | 93.85 | 5.66 | 10.95 | 20 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 21.8) |
| 44.40078 d | 97.88 | 3.3 | 9.814 | 28 | alias (inconsistent depths: χ²/dof 18.9; odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (177 and 32 ppm): an eclipsing binary at 88.8016 d?) |
| 31.96722 d | 88.02 | 2.68 | 9.368 | 40 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 16.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

