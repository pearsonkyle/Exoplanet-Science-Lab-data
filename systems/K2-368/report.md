# K2-368

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38136597 | 2 | 10 min, 2 min | 18,455 | 2459448 to 2460828 |
| K2 | ktwo206135682 | 1 | 29 min | 3,094 | 2456977 to 2457046 |

## K2-368 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 10.1) | — | 0.01772 +0.00159 −0.00182 | 88.94 +0.74 −1.07 | 0.286 +0.258 −0.196 | 15.35 +2.05 −2.10 | 2.378 +0.329 −0.300 | 314 +59 −61 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2457013.94863 ± 0.00259, P 5.0256420 ± 0.000654 d, 339 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-368 b folded, K2](figures/K2-368_b_k2_fold.svg)

## K2-368 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 7 | 12 | 0.02158 +0.00099 −0.00096 | 89.35 +0.44 −0.69 | 0.250 +0.221 −0.168 | 21.60 +1.54 −1.71 | 3.346 +0.169 −0.192 | 466 +44 −41 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2456997.200372 ± 0.004390, P 9.65471481 ± 1.8e-3 d; χ²ᵣ 2.504, scatter 23.8 min (median error 12 min). No flag.

![O − C of K2-368 c](figures/K2-368_c_oc.svg)

![K2-368 c folded, K2](figures/K2-368_c_k2_fold.svg)

## K2-368 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 11.5) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 11.6 | 0.02849 +0.00151 −0.00133 | 89.53 +0.32 −0.38 | 0.353 +0.224 −0.234 | 42.84 +3.21 −5.03 | 3.450 +0.181 −0.152 | 812 +88 −74 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 11.5; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-368 d folded, K2](figures/K2-368_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-368 b, K2-368 c, K2-368 d subtracted; 18,345 points over 1380.44 d, white noise 7195 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 476. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.25291 d | 721100 | 1.49 | 182.6 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -33.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.0σ; odd/even depths differ by 33.0σ (164461 and 753449 ppm): an eclipsing binary at 40.5058 d?) |
| 17.90233 d | 701700 | 1.18 | 136.6 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -23.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.6σ; odd/even depths differ by 29.3σ (175416 and 740569 ppm): an eclipsing binary at 35.8047 d?) |
| 16.04286 d | 297100 | 0.816 | 93.8 | 1 | threshold (1 transit with data; odd/even depths differ by 136.3σ (13049 and 812038 ppm): an eclipsing binary at 32.0857 d?; odd/even transits offset by 17.8 min (4.8σ): an eccentric eclipsing binary at 32.0857 d?) |
| 14.35377 d | 89320 | 2.53 | 78.87 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 137.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 147.2σ; odd/even depths differ by 147.1σ (33979 and 531738 ppm): an eclipsing binary at 28.7075 d?; odd/even transits offset by 72.0 min (34.7σ): an eccentric eclipsing binary at 28.7075 d?) |
| 17.70956 d | 112100 | 1.52 | 74.96 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 156.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 169.1σ; odd/even depths differ by 170.2σ (9262 and 743620 ppm): an eclipsing binary at 35.4191 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-368 b, K2-368 c, K2-368 d subtracted; 3,029 points over 69.0796 d, white noise 134.8 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 3.61. Listed: 11.41923 d (263.9 ppm, SNR 9.497, 6 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.51388 d | 996 | 0.624 | 9.873 | 0 |  (0 transits with data) |
| 11.41923 d | 263.9 | 6.39 | 9.497 | 6 | candidate (inconsistent depths: χ²/dof 6.4) |
| 3.188138 d | 839.2 | 0.203 | 9.028 | 0 |  (0 transits with data) |
| 11.76283 d | 2320 | 0.625 | 8.943 | 0 |  (0 transits with data) |
| 21.07349 d | 1854 | 0.833 | 8.905 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

