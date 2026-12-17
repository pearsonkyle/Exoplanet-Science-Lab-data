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

**TESS:** Kepler-1927 b subtracted; 87,011 points over 1875.84 d, white noise 5353 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.2. Listed: 86.77174 d (28580 ppm, SNR 35.39, 2 transits); 66.06379 d (21060 ppm, SNR 30.27, 3 transits); 94.33576 d (19680 ppm, SNR 29.69, 3 transits); 64.42923 d (13670 ppm, SNR 24.62, 4 transits); 37.30845 d (13460 ppm, SNR 24.56, 7 transits); 63.17766 d (11990 ppm, SNR 23.78, 4 transits); 57.24721 d (11080 ppm, SNR 22.44, 5 transits); 61.67971 d (11230 ppm, SNR 22.28, 4 transits); 43.30782 d (10720 ppm, SNR 21.75, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.77174 d | 28580 | 4.61 | 35.39 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 26.8σ; another planet's transit or a gap's edge?)) |
| 66.06379 d | 21060 | 4.66 | 30.27 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 32.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.1σ; odd/even depths differ by 39.7σ (61000 and 2308 ppm): an eclipsing binary at 132.1276 d?) |
| 94.33576 d | 19680 | 4.61 | 29.69 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 33.9σ; another planet's transit or a gap's edge?)) |
| 75.78725 d | 18880 | 4.47 | 28.08 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 34.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.2σ; odd/even depths differ by 14.7σ (4774 and 26184 ppm): an eclipsing binary at 151.5745 d?; odd/even transits offset by 78.4 min (4.0σ): an eccentric eclipsing binary at 151.5745 d?) |
| 77.68736 d | 15670 | 4.6 | 26.73 | 2 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 37.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1927 b subtracted; 65,047 points over 1470.42 d, white noise 128.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.93. Listed: 4.748287 d (28.1 ppm, SNR 9.625, 285 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.748287 d | 28.1 | 4.91 | 9.625 | 285 | threshold (one transit deviates (epoch 53, -6.2σ; another planet's transit or a gap's edge?)) |
| 9.496423 d | 29.17 | 5.46 | 7.435 | 141 | alias |
| 14.24398 d | 33.4 | 4.87 | 6.65 | 96 | alias |
| 23.74112 d | 41.39 | 4.91 | 6.406 | 58 | alias |
| 42.73598 d | 62.14 | 3.51 | 6.11 | 33 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

