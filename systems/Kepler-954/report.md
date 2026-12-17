# Kepler-954

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27645404 | 9 | 30 min, 2 min, 3 min | 122,955 | 2458683 to 2460367 |
| Kepler | kplr010676014 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-954 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.75) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | 55 | 11.1 | 0.02643 +0.00030 −0.00029 | 89.87 +0.09 −0.13 | 0.072 +0.071 −0.049 | 31.71 +0.49 −0.49 | 4.131 +0.057 −0.059 | 698 +16 −15 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.75; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 55 times over 3.9 yr; T0 2455694.407047 ± 0.003970, P 16.78181361 ± 1.6e-4 d; χ²ᵣ 22.96, scatter 61.38 min (median error 11.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 8094 ± 27000 ms/yr (ΔBIC 1.94).

![O − C of Kepler-954 b](figures/Kepler-954_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 56 times over 13.14 yr (Kepler 55, TESS 1): dP/dt -1103 ± 7800 ms/yr (ΔBIC 4.005). No flag.

![All published times of Kepler-954 b](figures/Kepler-954_b_baseline.svg)

![Kepler-954 b folded, Kepler](figures/Kepler-954_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-954 b subtracted; 121,425 points over 1684.07 d, white noise 6225 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.66663 d | 38360 | 4.91 | 77.89 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, 73.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 93.3σ; odd/even depths differ by 96.0σ (95911 and 3005 ppm): an eclipsing binary at 137.3333 d?; odd/even transits offset by 137.1 min (4.4σ): an eccentric eclipsing binary at 137.3333 d?) |
| 89.28083 d | 39490 | 4.52 | 77.84 | 4 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 2815.6) |
| 78.10989 d | 36630 | 4.91 | 77.03 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 4445.2; odd/even depths differ by 35.7σ; odd/even depths differ by 35.6σ (7761 and 46633 ppm): an eclipsing binary at 156.2198 d?) |
| 91.13466 d | 33760 | 4.52 | 72.37 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 4640.7) |
| 74.39916 d | 30110 | 4.91 | 70.09 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 4966.4; odd/even depths differ by 62.7σ; odd/even depths differ by 61.9σ (53826 and 241 ppm): an eclipsing binary at 148.7983 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-954 b subtracted; 51,473 points over 1459.45 d, white noise 107.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.89164 d | 303.9 | 7.64 | 17.88 | 13 | residue (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 31.4; odd/even depths differ by 3.8σ) |
| 82.1968 d | 297.8 | 6.69 | 16.97 | 14 | residue (inconsistent depths: χ²/dof 59.6) |
| 73.71886 d | 296 | 3.99 | 14.72 | 16 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 62.9; odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (375 and 224 ppm): an eclipsing binary at 147.4377 d?) |
| 90.85811 d | 398.5 | 2.52 | 14.06 | 11 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 75.8; odd/even depths differ by 8.9σ; odd/even depths differ by 9.0σ (129 and 632 ppm): an eclipsing binary at 181.7162 d?) |
| 16.78155 d | 115.8 | 5.74 | 13.66 | 65 | residue (inconsistent depths: χ²/dof 33.5; odd/even depths differ by 3.0σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

