# Kepler-1458

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258349285 | 7 | 2 min | 123,929 | 2459391 to 2460533 |
| Kepler | kplr005768816 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1458 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 20 | 15.8 | 0.02709 +0.00081 −0.00080 | 89.67 +0.13 −0.10 | 0.393 +0.097 −0.150 | 67.98 +2.71 −2.84 | 5.124 +0.131 −0.134 | 734 +44 −42 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.8 yr; T0 2455809.424375 ± 0.007310, P 47.98827079 ± 8.5e-4 d; χ²ᵣ 10.61, scatter 102.8 min (median error 15.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 13340 ± 143000 ms/yr (ΔBIC 2.903).

![O − C of Kepler-1458 b](figures/Kepler-1458_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1458 b folded, Kepler](figures/Kepler-1458_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1458 b subtracted; 123,416 points over 1142.48 d, white noise 10490 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.24769 d | 4927 | 3.04 | 6.437 | 3 | alias |
| 22.27982 d | 4685 | 1.22 | 6.137 | 8 | candidate |
| 12.60315 d | 1679 | 4.75 | 5.997 | 13 | candidate |
| 32.92909 d | 4161 | 2.58 | 5.714 | 4 | alias |
| 10.65415 d | 2305 | 2.23 | 5.706 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1458 b subtracted; 49,958 points over 1426.41 d, white noise 252.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.91417 d | 249.9 | 7.23 | 10.74 | 12 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 44.5; odd/even depths differ by 8.6σ; odd/even depths differ by 8.5σ (9 and 418 ppm): an eclipsing binary at 185.8283 d?) |
| 44.12499 d | 180.2 | 5.2 | 9.629 | 26 | unstable (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 13.5; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (105 and 249 ppm): an eclipsing binary at 88.2500 d?) |
| 61.94364 d | 206.5 | 6.88 | 9.578 | 14 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 26.6; odd/even depths differ by 6.6σ; odd/even depths differ by 6.5σ (50 and 333 ppm): an eclipsing binary at 123.8873 d?) |
| 63.59928 d | 243.4 | 4.49 | 9.538 | 17 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 24.9; odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (423 and 98 ppm): an eclipsing binary at 127.1986 d?) |
| 52.6329 d | 201.5 | 4.7 | 9.41 | 22 | unstable (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 24.6; odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (58 and 350 ppm): an eclipsing binary at 105.2658 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

