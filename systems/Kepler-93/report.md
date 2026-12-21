# Kepler-93

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137151335 | 7 | 2 min | 122,331 | 2458683 to 2460367 |
| Kepler | kplr003544595 | 47 | 29 min, 59 s | 1,825,763 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 0.767 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-93 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | folded (SNR 12.8) | — | 0.01546 +0.00058 −0.00063 | 88.90 +0.73 −0.75 | 0.235 +0.152 −0.155 | 12.21 +0.32 −0.38 | 2.906 +0.097 −0.111 | 239 +18 −19 | ok, 37 windows |
| Kepler | 275 | 272 | 1.54 | 0.01521 +0.00013 −0.00011 | 88.84 +0.69 −0.60 | 0.250 +0.115 −0.145 | 12.31 +0.33 −0.46 | 2.892 +0.007 −0.007 | 231 +4 −3 | ok, 55 windows |

TESS: too shallow to time transit by transit; all 43 transits folded at one period: T0 2459524.49807 ± 0.00232, P 4.7267083 ± 0.0000226 d, 234 ppm in the fold.

Kepler fit: 55 of 272 windows fitted (one in 5), to keep the fit under 60000 points.

**All missions on one line:** 272 times over 4.0 yr; T0 2455719.478077 ± 0.000068, P 4.72673906 ± 8.4e-7 d; χ²ᵣ 1.322, scatter 2.634 min (median error 1.54 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -31.41 ± 149 ms/yr (ΔBIC 5.547).

![O − C of Kepler-93 b](figures/Kepler-93_b_oc.svg)

**Transits and velocities in one fit** (217 velocities: HIRES · Weiss 2024, 99; HARPN HARPN · DRS 3.3.12, 118; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 12.2 m/s, mass < 0.07323 M Jup (95%), e 0.228 +0.390 −0.184 (consistent with zero: under 0.694 at 95%). The catalogue: K 1.89 m/s, 0.014662 M Jup, e 0. Also fitted as velocity signals: Kepler-93 c (K 16.1 m/s).

![Kepler-93 b folded, TESS](figures/Kepler-93_b_tess_fold.svg)

![Kepler-93 b folded, Kepler](figures/Kepler-93_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-93 b subtracted; 121,848 points over 1684.08 d, white noise 796 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.76395 d | 393 | 1.66 | 5.927 | 4 | candidate |
| 1.894885 d | 102.1 | 0.88 | 5.574 | 92 | alias |
| 2.311517 d | 140.6 | 0.484 | 5.125 | 75 | candidate |
| 3.994288 d | 154.8 | 0.63 | 5.002 | 45 | candidate |
| 1.234937 d | 97.38 | 0.511 | 4.917 | 135 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-93 b subtracted; 1,818,503 points over 1470.43 d, white noise 124.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.7. Listed: 95.04817 d (166.4 ppm, SNR 21.61, 14 transits); 85.54315 d (157.7 ppm, SNR 20.43, 14 transits); 82.81939 d (155.4 ppm, SNR 19.56, 15 transits); 77.76881 d (138.9 ppm, SNR 18.55, 17 transits); 26.73213 d (56.34 ppm, SNR 13.86, 47 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.79608 d | 205.4 | 0.683 | 21.93 | 12 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 99.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.5σ; odd/even depths differ by 17.1σ (33 and 355 ppm): an eclipsing binary at 197.5922 d?) |
| 95.04817 d | 166.4 | 0.818 | 21.61 | 14 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 653.1; odd/even depths differ by 11.1σ; odd/even depths differ by 11.0σ (245 and 75 ppm): an eclipsing binary at 190.0963 d?) |
| 85.54315 d | 157.7 | 0.79 | 20.43 | 14 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 677.1; odd/even depths differ by 18.8σ; odd/even depths differ by 19.1σ (317 and 24 ppm): an eclipsing binary at 171.0863 d?) |
| 82.81939 d | 155.4 | 0.72 | 19.56 | 15 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 97.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.8σ; odd/even depths differ by 13.8σ (263 and 44 ppm): an eclipsing binary at 165.6388 d?) |
| 77.76881 d | 138.9 | 0.705 | 18.55 | 17 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 639.7; odd/even depths differ by 13.6σ; odd/even depths differ by 13.9σ (47 and 256 ppm): an eclipsing binary at 155.5376 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-93 b subtracted; 1,941,215 points over 5413.9 d, white noise 125.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.47. Listed: 84.25078 d (29.89 ppm, SNR 11.14, 18 transits); 95.05123 d (38.3 ppm, SNR 10.84, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.25078 d | 29.89 | 5.47 | 11.14 | 18 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 20.9; odd/even depths differ by 8.2σ; odd/even depths differ by 8.2σ (57 and 12 ppm): an eclipsing binary at 168.5016 d?) |
| 95.05123 d | 38.3 | 3.93 | 10.84 | 15 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 26.7; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (27 and 51 ppm): an eclipsing binary at 190.1025 d?) |
| 9.453767 d | 9.027 | 5.59 | 10.51 | 159 | residue (inconsistent depths: χ²/dof 3.6) |
| 18.90684 d | 10.35 | 7.2 | 10.36 | 81 | residue (inconsistent depths: χ²/dof 4.6) |
| 91.64666 d | 27.85 | 5.17 | 10.2 | 19 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 21.1; odd/even depths differ by 4.1σ; odd/even depths differ by 3.4σ (21 and 40 ppm): an eclipsing binary at 183.2933 d?; odd/even transits offset by -72.1 min (4.4σ): an eccentric eclipsing binary at 183.2933 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

