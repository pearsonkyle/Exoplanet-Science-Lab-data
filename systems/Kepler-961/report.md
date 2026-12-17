# Kepler-961

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351803452 | 3 | 2 min | 46,903 | 2460313 to 2460533 |
| Kepler | kplr007870032 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-961 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | 70 | 10.3 | 0.02648 +0.00048 −0.00056 | 89.43 +0.30 −0.20 | 0.326 +0.099 −0.166 | 32.85 +1.21 −1.20 | 3.816 +0.066 −0.061 | 701 +25 −29 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 70 times over 4.0 yr; T0 2455646.739540 ± 0.001590, P 16.87730946 ± 6.1e-5 d; χ²ᵣ 4.089, scatter 29.71 min (median error 10.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1304 ± 10300 ms/yr (ΔBIC 4.182).

![O − C of Kepler-961 b](figures/Kepler-961_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-961 b folded, Kepler](figures/Kepler-961_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-961 b subtracted; 46,595 points over 220.277 d, white noise 9568 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.114245 d | 2782 | 0.303 | 5.948 | 58 | candidate |
| 15.51326 d | 5181 | 1.03 | 5.915 | 5 | unstable |
| 10.5841 d | 5224 | 0.713 | 5.504 | 6 | alias |
| 1.732681 d | 2193 | 0.613 | 5.272 | 37 | candidate |
| 1.824744 d | 2253 | 0.559 | 5.236 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-961 b subtracted; 64,551 points over 1459.45 d, white noise 210.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.54238 d | 126.2 | 12.3 | 11.12 | 19 | threshold (inconsistent depths: χ²/dof 31.5; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (167 and 93 ppm): an eclipsing binary at 137.0848 d?) |
| 96.98525 d | 319.7 | 3.29 | 10.98 | 12 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 25.0; odd/even depths differ by 7.9σ; odd/even depths differ by 7.8σ (563 and 113 ppm): an eclipsing binary at 193.9705 d?) |
| 67.57544 d | 206.2 | 4.5 | 10.29 | 18 | residue (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 22.1; odd/even transits offset by 146.4 min (10.7σ): an eccentric eclipsing binary at 135.1509 d?) |
| 64.65596 d | 281.9 | 2.31 | 9.878 | 18 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 18.0; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (127 and 429 ppm): an eclipsing binary at 129.3119 d?) |
| 59.69012 d | 163.3 | 4.99 | 9.839 | 24 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 16.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

