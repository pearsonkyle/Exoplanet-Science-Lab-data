# Kepler-454

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121276638 | 8 | 30 min, 2 min, 10 min | 107,632 | 2458683 to 2460533 |
| Kepler | kplr003102384 | 32 | 29 min, 59 s | 1,203,098 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 2.67 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-454 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | 98 | 3.86 | 0.02014 +0.00043 −0.00045 | 87.16 +0.09 −0.09 | 0.924 +0.005 −0.005 | 18.66 +0.54 −0.47 | 1.873 +0.025 −0.021 | 406 +17 −18 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 98 times over 4.0 yr; T0 2455801.098926 ± 0.000297, P 10.57375966 ± 8.4e-6 d; χ²ᵣ 1.345, scatter 5.9 min (median error 3.86 min). No flag.

No period stands out in the O − C.

Period change (not significant): -252.9 ± 1190 ms/yr (ΔBIC 4.524).

![O − C of Kepler-454 b](figures/Kepler-454_b_oc.svg)

**Transits and velocities in one fit** (159 velocities: HIRES · Weiss 2024, 50; HARPN HARPN · DRS 3.3.12, 109; left out as too coarse for this planet: Gaia RVS): K 1.40 +0.41 −0.47 m/s, mass 0.0142 +0.0046 −0.0048 M Jup (4.5 M⊕), e 0.227 +0.312 −0.152 (consistent with zero: under 0.69 at 95%). The catalogue: K 1.64 m/s, 0.0169903 M Jup, e 0.32. Also fitted as velocity signals: Kepler-454 c (K 112.3 m/s), Kepler-454 d (K 21.6 m/s).

![Kepler-454 b folded, Kepler](figures/Kepler-454_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-454 b subtracted; 107,113 points over 1849.77 d, white noise 2133 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.61984 d | 10870 | 4.72 | 40.01 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 25.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.3σ; odd/even depths differ by 31.4σ (5010 and 23327 ppm): an eclipsing binary at 131.2397 d?; secondary eclipse at phase 0.985, 42% of the transit's depth (SNR 16.6): a companion that bright is a star (eclipsing binary)) |
| 79.87009 d | 12590 | 4.38 | 38.96 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 23.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.0σ; odd/even depths differ by 30.0σ (4696 and 24471 ppm): an eclipsing binary at 159.7402 d?; secondary eclipse at phase 0.975, 34% of the transit's depth (SNR 14.8): a companion that bright is a star (eclipsing binary)) |
| 91.98752 d | 7883 | 7.21 | 38.21 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 31.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.007, 45% of the transit's depth (SNR 17.4): a companion that bright is a star (eclipsing binary)) |
| 56.60531 d | 7424 | 7.82 | 38.04 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 32.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.4σ; odd/even depths differ by 38.9σ (2418 and 18699 ppm): an eclipsing binary at 113.2106 d?; odd/even transits offset by 49.8 min (5.2σ): an eccentric eclipsing binary at 113.2106 d?; secondary eclipse at phase 0.749, 1257 ppm (SNR 13.6): the planet's dayside, or an eclipsing binary) |
| 73.65147 d | 7286 | 7.82 | 37.64 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 32.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-454 b subtracted; 1,199,165 points over 1470.43 d, white noise 271.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Listed: 82.7184 d (109.1 ppm, SNR 14.29, 13 transits); 91.90934 d (99.93 ppm, SNR 13.59, 13 transits); 72.26658 d (91.55 ppm, SNR 13.26, 14 transits); 59.25921 d (51.77 ppm, SNR 12.73, 15 transits); 43.53479 d (72.25 ppm, SNR 11.43, 24 transits); 30.84843 d (29.15 ppm, SNR 11.02, 37 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.7184 d | 109.1 | 3.28 | 14.29 | 13 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 144.0; odd/even depths differ by 13.9σ; odd/even depths differ by 13.8σ (219 and 10 ppm): an eclipsing binary at 165.4368 d?) |
| 91.90934 d | 99.93 | 3.4 | 13.59 | 13 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 139.3; odd/even depths differ by 5.4σ; odd/even depths differ by 5.3σ (63 and 139 ppm): an eclipsing binary at 183.8187 d?) |
| 72.26658 d | 91.55 | 3.73 | 13.26 | 14 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 82.3; odd/even depths differ by 14.1σ; odd/even depths differ by 13.8σ (8 and 200 ppm): an eclipsing binary at 144.5332 d?) |
| 59.25921 d | 51.77 | 7.48 | 12.73 | 15 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 77.2; odd/even depths differ by 6.1σ; odd/even depths differ by 5.7σ (33 and 80 ppm): an eclipsing binary at 118.5184 d?; odd/even transits offset by 87.3 min (3.4σ): an eccentric eclipsing binary at 118.5184 d?) |
| 43.53479 d | 72.25 | 2.51 | 11.43 | 24 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 53.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-454 b subtracted; 1,306,802 points over 5579.6 d, white noise 281.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.30585 d | 75.97 | 4.71 | 12.62 | 15 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 7, 30.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.2σ (112 and 36 ppm): an eclipsing binary at 162.6117 d?) |
| 78.04607 d | 55.66 | 5.46 | 10.77 | 16 | candidate (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 82.7; odd/even depths differ by 7.6σ; odd/even depths differ by 6.5σ (23 and 90 ppm): an eclipsing binary at 156.0921 d?) |
| 68.64018 d | 36.18 | 7.85 | 9.734 | 21 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 9, 33.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.4σ (68 and 6 ppm): an eclipsing binary at 137.2804 d?) |
| 41.18111 d | 33.28 | 6.49 | 9.634 | 30 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 15, 32.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (52 and 13 ppm): an eclipsing binary at 82.3622 d?) |
| 54.42711 d | 36.4 | 7.27 | 9.584 | 23 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, 32.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.4σ (66 and 9 ppm): an eclipsing binary at 108.8542 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

