# AU Mic

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441420236 | 3 | 2 min | 49,565 | 2458326 to 2460907 |

## AU Mic b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 11.6 | 0.05050 +0.00160 −0.00158 | 89.25 +0.50 −0.64 | 0.240 +0.181 −0.159 | 16.99 +0.78 −0.90 | 4.064 +0.160 −0.145 | 2550 +164 −157 | ok, 6 windows |

**All missions on one line:** 6 times over 7.0 yr; T0 2459295.176038 ± 0.019800, P 8.46310553 ± 1.6e-4 d; χ²ᵣ 43.41, scatter 82.55 min (median error 11.6 min). Flags: excess scatter.

![O − C of AU Mic b](figures/AU_Mic_b_oc.svg)

![AU Mic b folded, TESS](figures/AU_Mic_b_tess_fold.svg)

## AU Mic c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 3 | 7.49 | 0.06431 +0.00172 −0.00164 | 89.76 +0.16 −0.24 | 0.078 +0.077 −0.054 | 22.47 +0.83 −0.67 | 5.703 +0.171 −0.203 | 4136 +224 −209 | ok, 3 windows |

**All missions on one line:** 3 times over 7.0 yr; T0 2458964.612596 ± 0.073700, P 18.85511868 ± 1.7e-3 d; χ²ᵣ 511.5, scatter 108.6 min (median error 7.49 min). No flag.

![O − C of AU Mic c](figures/AU_Mic_c_oc.svg)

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

