# Kepler-635

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394174221 | 9 | 30 min, 10 min, 2 min | 87,537 | 2458683 to 2460559 |
| Kepler | kplr005613330 | 17 | 29 min, 59 s | 86,931 | 2454954 to 2456424 |

## Kepler-635 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | 46 | 18.1 | 0.01646 +0.00037 −0.00031 | 89.02 +0.52 −0.38 | 0.322 +0.106 −0.164 | 18.87 +0.73 −0.80 | 9.153 +0.141 −0.149 | 271 +12 −10 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 46 times over 4.0 yr; T0 2455742.863557 ± 0.002350, P 23.44984678 ± 1.4e-4 d; χ²ᵣ 1.931, scatter 24.03 min (median error 18.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 29820 ± 21400 ms/yr (ΔBIC 0.0618).

![O − C of Kepler-635 b](figures/Kepler-635_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-635 b folded, Kepler](figures/Kepler-635_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-635 b subtracted; 87,065 points over 1875.84 d, white noise 4133 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.26799 d | 198400 | 0.427 | 90.73 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 66.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 91.2σ; odd/even depths differ by 94.9σ (10395 and 416119 ppm): an eclipsing binary at 150.5360 d?; odd/even transits offset by 9.4 min (3.5σ): an eccentric eclipsing binary at 150.5360 d?) |
| 73.97499 d | 176700 | 0.427 | 85.44 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 73.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 96.6σ; odd/even depths differ by 100.5σ (6515 and 416113 ppm): an eclipsing binary at 147.9500 d?) |
| 89.13104 d | 109300 | 0.837 | 66.54 | 1 | residue (1 transit with data) |
| 66.18469 d | 99030 | 0.427 | 64.48 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 98.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 111.9σ; odd/even depths differ by 111.7σ (6780 and 416102 ppm): an eclipsing binary at 132.3694 d?) |
| 53.76825 d | 94050 | 0.598 | 63.03 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 55.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 76.4σ; odd/even depths differ by 45.5σ (7786 and 143662 ppm): an eclipsing binary at 107.5365 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-635 b subtracted; 86,670 points over 1470.42 d, white noise 122.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.20899 d | 30.29 | 5.4 | 7.631 | 121 | threshold |
| 20.41757 d | 40.97 | 4.77 | 6.88 | 64 | alias |
| 7.27003 d | 38.22 | 1.43 | 5.992 | 144 | alias |
| 9.166904 d | 45.82 | 1.12 | 5.686 | 40 | alias |
| 1.130489 d | 11.9 | 1.75 | 5.242 | 1092 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

