# AU Mic

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441420236 | 3 | 2 min | 49,565 | 2458326 to 2460907 |

## AU Mic b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 11.6 | 0.05028 +0.00158 −0.00144 | 89.18 +0.54 −0.55 | 0.258 +0.156 −0.171 | 16.87 +0.64 −0.69 | 4.086 +0.148 −0.140 | 2529 +161 −143 | ok, 6 windows |

**All missions on one line:** 6 times over 7.0 yr; T0 2459295.176038 ± 0.019800, P 8.46310553 ± 1.6e-4 d; χ²ᵣ 43.41, scatter 82.55 min (median error 11.6 min). Flags: excess scatter.

![O − C of AU Mic b](figures/AU_Mic_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.913 +0.085 −0.066 g/cm³, every a/R★ from it): Rp/R★ 0.05072 +0.00160 −0.00161, i 88.49 +0.60 −0.38°, b 0.399 +0.093 −0.152, a/R★ 15.12 +0.45 −0.37. AU Mic b and AU Mic c alone give stellar densities 3.6σ apart (1.27 and 0.660 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (493 velocities: HARPS pre-2015, 25; HIRES post-2004, 14; HIRES post-2004 · CLS, 10; HARPS post-2015, 22; HARPS15 · DRS 3.3.6 · DACE, 142; CARMENES VIS, 100; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 28; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 152; left out as too coarse for this planet: HIRES pre-2004): K 123.40 +15.30 −14.90 m/s, mass 0.6149 +0.0839 −0.0774 M Jup (195.4 M⊕), e 0.736 +0.037 −0.037, ω 222.2 +4.9 −5.6°. The catalogue: K 3.8 m/s, 0.0282857 M Jup, e 0.07. Also fitted as velocity signals: AU Mic e (K 74.9 m/s), AU Mic c (K 17.3 m/s), AU Mic d (K 37.4 m/s).

![AU Mic b folded, TESS](figures/AU_Mic_b_tess_fold.svg)

## AU Mic c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 3 | 7.49 | 0.06460 +0.00158 −0.00160 | 89.80 +0.14 −0.20 | 0.068 +0.067 −0.046 | 23.15 +0.95 −0.78 | 5.542 +0.195 −0.221 | 4173 +207 −204 | ok, 3 windows |

**All missions on one line:** 3 times over 7.0 yr; T0 2458964.612596 ± 0.073700, P 18.85511868 ± 1.7e-3 d; χ²ᵣ 511.5, scatter 108.6 min (median error 7.49 min). No flag.

![O − C of AU Mic c](figures/AU_Mic_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.913 +0.085 −0.066 g/cm³, every a/R★ from it): Rp/R★ 0.06342 +0.00172 −0.00170, i 89.79 +0.14 −0.22°, b 0.093 +0.097 −0.065, a/R★ 25.80 +0.78 −0.63. AU Mic b and AU Mic c alone give stellar densities 3.6σ apart (1.27 and 0.660 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (497 velocities: HARPS pre-2015, 23; HIRES post-2004, 14; HIRES post-2004 · CLS, 10; HARPS post-2015, 22; HARPS15 · DRS 3.3.6 · DACE, 143; CARMENES VIS, 100; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 92; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 93; left out as too coarse for this planet: HIRES pre-2004): K 173.00 +13.30 −10.80 m/s, mass 0.5244 +0.0486 −0.0454 M Jup (166.7 M⊕), e 0.948 +0.004 −0.004, ω 311.1 +1.9 −2.0°. The catalogue: K 4.696 m/s, 0.04549625 M Jup, e 0.18. Also fitted as velocity signals: AU Mic e (K 158.7 m/s), AU Mic b (K 7.6 m/s), AU Mic d (K 116.9 m/s).

![AU Mic c folded, TESS](figures/AU_Mic_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** AU Mic b, AU Mic c, TOI-2221.01 subtracted; 48,514 points over 2580.85 d, white noise 331.3 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 5.94. Listed: 2.503983 d (1654 ppm, SNR 7.393, 29 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.37601 d | 6326 | 4.93 | 9.114 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 24.91754 d | 8409 | 2.13 | 8.917 | 2 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 102, 3.0σ; another planet's transit or a gap's edge?)) |
| 42.86156 d | 7381 | 4.93 | 8.851 | 2 | residue (single event: one transit carries 68% of the SNR²) |
| 40.06624 d | 7381 | 4.93 | 8.851 | 2 | residue (single event: one transit carries 68% of the SNR²) |
| 31.23808 d | 7381 | 4.93 | 8.851 | 2 | residue (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

