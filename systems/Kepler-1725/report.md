# Kepler-1725

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377908774 | 9 | 30 min, 10 min, 2 min | 88,815 | 2458683 to 2460559 |
| Kepler | kplr005020319 | 13 | 29 min, 59 s | 73,479 | 2454965 to 2456424 |

## Kepler-1725 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | 53 | 7.61 | 0.02353 +0.00031 −0.00027 | 88.26 +0.12 −0.12 | 0.772 +0.022 −0.023 | 25.44 +1.07 −0.96 | 3.372 +0.049 −0.046 | 554 +15 −13 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 53 times over 3.9 yr; T0 2455656.477086 ± 0.001230, P 16.71986231 ± 5.0e-5 d; χ²ᵣ 4.588, scatter 27.55 min (median error 7.61 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 9034 ± 8480 ms/yr (ΔBIC -1.241).

![O − C of Kepler-1725 b](figures/Kepler-1725_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1725 b folded, Kepler](figures/Kepler-1725_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1725 b subtracted; 88,372 points over 1875.84 d, white noise 4071 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 108. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.98806 d | 424500 | 0.665 | 189.3 | 1 | threshold (1 transit with data) |
| 87.65105 d | 406300 | 0.665 | 184.4 | 1 | threshold (1 transit with data) |
| 80.71839 d | 361100 | 0.665 | 173.6 | 1 | threshold (1 transit with data) |
| 93.15913 d | 282200 | 0.665 | 154.1 | 1 | threshold (1 transit with data) |
| 77.84874 d | 199400 | 0.666 | 129.2 | 2 | threshold (odd/even depths differ by 3.2σ; odd/even depths differ by 82.9σ (12494 and 282912 ppm): an eclipsing binary at 155.6975 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1725 b subtracted; 73,184 points over 1459.45 d, white noise 110.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.12. Listed: 85.74929 d (207.3 ppm, SNR 10.5, 12 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.74929 d | 207.3 | 5.52 | 10.5 | 12 | threshold (inconsistent depths: χ²/dof 12.0; odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (106 and 289 ppm): an eclipsing binary at 171.4986 d?) |
| 96.06636 d | 170.3 | 6.22 | 8.471 | 10 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 14.4) |
| 60.71557 d | 156.6 | 2.9 | 6.674 | 12 | alias (inconsistent depths: χ²/dof 16.5) |
| 78.10455 d | 136.4 | 4.43 | 6.663 | 12 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 7, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (191 and 64 ppm): an eclipsing binary at 156.2091 d?) |
| 98.89424 d | 124.1 | 4.02 | 6.063 | 12 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 17.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

