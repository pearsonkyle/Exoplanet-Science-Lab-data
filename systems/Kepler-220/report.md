# Kepler-220

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159759306 | 9 | 30 min, 2 min | 126,580 | 2458683 to 2460559 |
| Kepler | kplr009950612 | 22 | 29 min, 59 s | 525,330 | 2454965 to 2456415 |

## Kepler-220 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 257 | folded (SNR 31.9) | — | 0.01304 +0.00042 −0.00039 | 86.95 +0.21 −0.21 | 0.753 +0.027 −0.032 | 14.12 +0.48 −0.48 | 1.522 +0.065 −0.045 | 170 +11 −10 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 280 transits folded at one period: T0 2455690.59447 ± 0.00137, P 4.1598189 ± 0.0000137 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-220 b folded, Kepler](figures/Kepler-220_b_kepler_fold.svg)

## Kepler-220 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | 110 | 4.2 | 0.02615 +0.00045 −0.00043 | 87.85 +0.09 −0.09 | 0.880 +0.009 −0.011 | 23.44 +0.76 −0.70 | 1.556 +0.021 −0.025 | 684 +24 −22 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 110 times over 4.0 yr; T0 2455645.442564 ± 0.000253, P 9.03418478 ± 5.9e-6 d; χ²ᵣ 1.118, scatter 4.548 min (median error 4.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1458 ± 973 ms/yr (ΔBIC 2.191).

![O − C of Kepler-220 c](figures/Kepler-220_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-220 c folded, Kepler](figures/Kepler-220_c_kepler_fold.svg)

## Kepler-220 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 20.5) | — | 0.01108 +0.00037 −0.00032 | 89.70 +0.18 −0.15 | 0.269 +0.119 −0.159 | 50.75 +1.48 −1.72 | 4.113 +0.088 −0.092 | 123 +8 −7 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 45 transits folded at one period: T0 2455682.97954 ± 0.00356, P 28.1221027 ± 0.000239 d, 126 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-220 d folded, Kepler](figures/Kepler-220_d_kepler_fold.svg)

## Kepler-220 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 21 | 10.2 | 0.01763 +0.00031 −0.00029 | 89.91 +0.06 −0.09 | 0.105 +0.101 −0.068 | 67.32 +1.15 −1.23 | 5.251 +0.084 −0.081 | 311 +11 −10 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.4 yr; T0 2455734.009576 ± 0.002730, P 45.90294732 ± 3.4e-4 d; χ²ᵣ 3.275, scatter 28.32 min (median error 10.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 25050 ± 63700 ms/yr (ΔBIC 2.538).

![O − C of Kepler-220 e](figures/Kepler-220_e_oc.svg)

**Velocities:** no useful velocities.

![Kepler-220 e folded, Kepler](figures/Kepler-220_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-220 b, Kepler-220 c, Kepler-220 d, Kepler-220 e subtracted; 126,052 points over 1875.84 d, white noise 4172 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.99241 d | 5281 | 1.31 | 8.538 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 85.889 d | 5054 | 0.799 | 8.171 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 87.60066 d | 5009 | 0.867 | 7.747 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 63.59221 d | 5011 | 1.11 | 7.745 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 34.05857 d | 3098 | 2 | 7.545 | 3 | alias (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-220 b, Kepler-220 c, Kepler-220 d, Kepler-220 e subtracted; 523,393 points over 1450.04 d, white noise 101.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.84. Listed: 92.97889 d (369.8 ppm, SNR 13.08, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.97889 d | 369.8 | 0.746 | 13.08 | 5 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 98.4) |
| 76.91958 d | 308.3 | 0.806 | 10.6 | 6 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 59.7; odd/even depths differ by 6.3σ) |
| 46.49772 d | 163.5 | 1.11 | 10.06 | 11 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 31.9; odd/even depths differ by 5.0σ; odd/even depths differ by 3.7σ (222 and 102 ppm): an eclipsing binary at 92.9954 d?) |
| 89.16864 d | 144.1 | 2.8 | 10.03 | 11 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 30.9) |
| 72.19996 d | 106.9 | 3.3 | 9.896 | 16 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 21.9; odd/even depths differ by 4.4σ; odd/even depths differ by 4.0σ (74 and 160 ppm): an eclipsing binary at 144.3999 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

