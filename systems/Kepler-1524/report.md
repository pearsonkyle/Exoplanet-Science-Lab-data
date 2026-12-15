# Kepler-1524

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138477646 | 6 | 2 min | 111,258 | 2459391 to 2460559 |
| Kepler | kplr004472818 | 15 | 29 min, 59 s | 86,215 | 2454954 to 2456424 |

## Kepler-1524 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 15 | 13.9 | 0.02762 +0.00047 −0.00048 | 89.91 +0.06 −0.09 | 0.104 +0.107 −0.073 | 66.93 +1.60 −1.70 | 8.250 +0.165 −0.173 | 763 +26 −26 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 3.3 yr; T0 2455725.302813 ± 0.022600, P 70.97167484 ± 4.0e-3 d; χ²ᵣ 83.71, scatter 133.6 min (median error 13.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 47470 ± 770000 ms/yr (ΔBIC 2.39).

![O − C of Kepler-1524 b](figures/Kepler-1524_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1524 b folded, Kepler](figures/Kepler-1524_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1524 b subtracted; 110,919 points over 1168.55 d, white noise 4738 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Listed: 81.7181 d (3890 ppm, SNR 12.28, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.85886 d | 3766 | 8.84 | 12.37 | 2 | unstable (single event: one transit carries 54% of the SNR²) |
| 81.7181 d | 3890 | 8.06 | 12.28 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 87.43377 d | 3780 | 3.78 | 9.547 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 40.85955 d | 2596 | 6.69 | 9.393 | 3 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, -5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 6.8σ (4118 and 402 ppm): an eclipsing binary at 81.7191 d?) |
| 35.01592 d | 1619 | 7.43 | 9.122 | 5 | alias (inconsistent depths: χ²/dof 16.4) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1524 b subtracted; 85,736 points over 1470.43 d, white noise 99.66 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.42934 d | 659.9 | 2.87 | 12.25 | 5 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 6, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 10.0σ (72 and 1214 ppm): an eclipsing binary at 184.8587 d?) |
| 62.21133 d | 316.4 | 6.93 | 11.88 | 14 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 43.5; odd/even depths differ by 3.9σ; odd/even depths differ by 3.6σ (236 and 428 ppm): an eclipsing binary at 124.4227 d?) |
| 59.55419 d | 269.2 | 8.36 | 11.3 | 17 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 33.3; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (189 and 344 ppm): an eclipsing binary at 119.1084 d?) |
| 77.76731 d | 324.7 | 6.31 | 11.21 | 13 | unstable (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 49.8; odd/even depths differ by 13.8σ; odd/even depths differ by 13.6σ (-20 and 768 ppm): an eclipsing binary at 155.5346 d?) |
| 57.41106 d | 231.9 | 8.12 | 10.55 | 19 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 31.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

