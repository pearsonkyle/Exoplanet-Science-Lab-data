# Kepler-532

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264507945 | 10 | 30 min, 2 min, 3 min | 141,817 | 2458683 to 2460584 |
| Kepler | kplr011100383 | 16 | 29 min, 59 s | 172,326 | 2454954 to 2456424 |

## Kepler-532 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 4.97) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | 76 | 6.42 | 0.03037 +0.00040 −0.00042 | 88.64 +0.10 −0.09 | 0.687 +0.026 −0.031 | 28.84 +1.02 −0.88 | 2.629 +0.038 −0.037 | 922 +25 −25 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.97; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 76 times over 4.0 yr; T0 2455637.106455 ± 0.000610, P 12.92490213 ± 2.0e-5 d; χ²ᵣ 1.743, scatter 12.74 min (median error 6.42 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2523 ± 3290 ms/yr (ΔBIC 3.306).

![O − C of Kepler-532 b](figures/Kepler-532_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-532 b folded, Kepler](figures/Kepler-532_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-532 b subtracted; 141,242 points over 1900.97 d, white noise 7069 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.27168 d | 6136 | 1.02 | 6.274 | 3 | candidate |
| 93.41164 d | 4900 | 2.54 | 5.978 | 2 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (4058 and 15008 ppm): an eclipsing binary at 186.8233 d?) |
| 68.28983 d | 2750 | 3.01 | 5.659 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 21.36492 d | 1761 | 1.77 | 4.879 | 12 | candidate |
| 13.28228 d | 1665 | 1.24 | 4.715 | 17 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-532 b subtracted; 171,836 points over 1470.42 d, white noise 167.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.24542 d | 225.6 | 5.72 | 14.52 | 16 | threshold (inconsistent depths: χ²/dof 74.2) |
| 76.44797 d | 271.8 | 4.63 | 13.61 | 13 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 57.0) |
| 40.3518 d | 170.8 | 4.75 | 12.33 | 24 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 48.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (230 and 144 ppm): an eclipsing binary at 80.7036 d?; odd/even transits offset by -105.1 min (4.9σ): an eccentric eclipsing binary at 80.7036 d?) |
| 69.83672 d | 254.9 | 2.9 | 11.61 | 16 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 50.8; secondary eclipse at phase 0.500, 66% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 27.55304 d | 106 | 7.14 | 11.43 | 35 | alias (inconsistent depths: χ²/dof 34.6; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (163 and 52 ppm): an eclipsing binary at 55.1061 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

