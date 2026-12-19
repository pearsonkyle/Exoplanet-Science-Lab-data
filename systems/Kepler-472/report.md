# Kepler-472

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184554925 | 8 | 30 min, 2 min | 128,912 | 2458683 to 2460559 |
| Kepler | kplr004180280 | 31 | 29 min, 59 s | 1,128,171 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 11.92 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-472 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 4.33) | — | — | — | — | — | — | — | not run |
| Kepler | 239 | 237 | 3.24 | — | — | — | — | — | — | no posterior, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.33; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 184 windows (the model integrates over the longer exposure).

Kepler fit: 79 of 237 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 237 times over 4.0 yr; T0 2455646.820062 ± 0.000139, P 4.17625378 ± 1.5e-6 d; χ²ᵣ 1.059, scatter 4.09 min (median error 3.24 min). No flag.

No period stands out in the O − C.

Period change (not significant): -271.7 ± 262 ms/yr (ΔBIC 4.332).

![O − C of Kepler-472 b](figures/Kepler-472_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-472 b subtracted; 128,391 points over 1875.84 d, white noise 11710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.48787 d | 38500 | 0.856 | 14.01 | 1 |  (1 transit with data) |
| 68.06739 d | 13860 | 10 | 12.72 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.0σ (7116 and 28059 ppm): an eclipsing binary at 136.1348 d?) |
| 87.41918 d | 21130 | 1.71 | 11.5 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.5σ; odd/even depths differ by 12.5σ (11123 and 74449 ppm): an eclipsing binary at 174.8384 d?) |
| 83.44559 d | 18310 | 1.71 | 11.25 | 3 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (8607 and 21149 ppm): an eclipsing binary at 166.8912 d?) |
| 63.34871 d | 20870 | 0.659 | 9.842 | 2 | candidate (one transit deviates (epoch 17, -3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-472 b subtracted; 1,125,034 points over 1459.45 d, white noise 927.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.43831 d | 133 | 7.07 | 9.34 | 13 | residue (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 28.3; odd/even depths differ by 8.4σ; odd/even depths differ by 7.5σ (244 and 29 ppm): an eclipsing binary at 164.8766 d?) |
| 72.55653 d | 160.2 | 5.33 | 9.008 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 8, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.6σ (100 and 229 ppm): an eclipsing binary at 145.1131 d?) |
| 65.95328 d | 125.9 | 6.04 | 8.978 | 16 | residue (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 24.4) |
| 64.17287 d | 143.3 | 4.71 | 8.585 | 15 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 9, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (191 and 82 ppm): an eclipsing binary at 128.3457 d?) |
| 47.26158 d | 121.7 | 4.52 | 8.486 | 22 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 13.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-472 b subtracted; 1,253,918 points over 5594.7 d, white noise 943.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.55576 d | 172.1 | 4.95 | 9.264 | 16 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 8, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.1σ (120 and 236 ppm): an eclipsing binary at 145.1115 d?) |
| 53.67726 d | 108.3 | 5.64 | 7.673 | 22 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (156 and 54 ppm): an eclipsing binary at 107.3545 d?) |
| 58.34513 d | 112.8 | 4.12 | 6.857 | 22 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 10, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.5σ (64 and 180 ppm): an eclipsing binary at 116.6903 d?) |
| 51.10899 d | 140.9 | 2.77 | 6.567 | 21 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 12.6σ; another planet's transit or a gap's edge?)) |
| 16.44556 d | 157.2 | 0.614 | 6.565 | 62 | candidate (one transit deviates (epoch 38, 8.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

