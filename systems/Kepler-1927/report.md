# Kepler-1927

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184427149 | 9 | 30 min, 10 min, 2 min | 87,410 | 2458683 to 2460559 |
| Kepler | kplr006058816 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1927 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | 18 | 24.5 | 0.01456 +0.00029 −0.00031 | 89.63 +0.23 −0.24 | 0.264 +0.147 −0.165 | 41.14 +1.30 −2.24 | 13.369 +0.206 −0.155 | 212 +9 −9 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.8 yr; T0 2455759.025016 ± 0.004020, P 73.75080996 ± 6.4e-4 d; χ²ᵣ 1.54, scatter 40.2 min (median error 24.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): -110900 ± 111000 ms/yr (ΔBIC 1.354).

![O − C of Kepler-1927 b](figures/Kepler-1927_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1927 b folded, Kepler](figures/Kepler-1927_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1927 b subtracted; 87,021 points over 1875.84 d, white noise 5354 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.4. Listed: 86.77174 d (28580 ppm, SNR 35.64, 2 transits); 66.0834 d (21100 ppm, SNR 30.38, 3 transits); 93.72648 d (19770 ppm, SNR 29.81, 3 transits); 37.30845 d (13460 ppm, SNR 24.74, 7 transits); 64.42923 d (13560 ppm, SNR 24.67, 4 transits); 63.17766 d (11980 ppm, SNR 23.95, 4 transits); 57.24721 d (11070 ppm, SNR 22.6, 5 transits); 61.67971 d (11220 ppm, SNR 22.44, 4 transits); 43.30782 d (10720 ppm, SNR 21.91, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.77174 d | 28580 | 4.61 | 35.64 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 27.0σ; another planet's transit or a gap's edge?)) |
| 66.0834 d | 21100 | 4.61 | 30.38 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 33.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.4σ; odd/even depths differ by 40.3σ (61368 and 1750 ppm): an eclipsing binary at 132.1668 d?) |
| 93.72648 d | 19770 | 4.6 | 29.81 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 34.1σ; another planet's transit or a gap's edge?)) |
| 75.78725 d | 18870 | 4.47 | 28.3 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 35.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.4σ; odd/even depths differ by 14.8σ (4774 and 26178 ppm): an eclipsing binary at 151.5745 d?; odd/even transits offset by 78.4 min (4.0σ): an eccentric eclipsing binary at 151.5745 d?) |
| 77.68736 d | 15670 | 4.6 | 26.92 | 2 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 37.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1927 b subtracted; 65,048 points over 1470.42 d, white noise 128.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.94. Listed: 4.748287 d (28.13 ppm, SNR 9.635, 285 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.748287 d | 28.13 | 4.91 | 9.635 | 285 | threshold (one transit deviates (epoch 53, -6.2σ; another planet's transit or a gap's edge?)) |
| 9.496423 d | 29.16 | 5.46 | 7.439 | 141 | alias |
| 14.24398 d | 33.39 | 4.87 | 6.648 | 96 | alias |
| 23.74112 d | 41.42 | 4.91 | 6.413 | 58 | alias |
| 42.73598 d | 62.23 | 3.51 | 6.115 | 33 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
