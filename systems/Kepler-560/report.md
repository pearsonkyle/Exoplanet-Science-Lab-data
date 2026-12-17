# Kepler-560

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239275865 | 7 | 2 min | 126,874 | 2459420 to 2460559 |
| Kepler | kplr008845205 | 20 | 29 min, 59 s | 312,438 | 2454965 to 2456424 |

## Kepler-560 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 63 | 3.78 | 0.05189 +0.00064 −0.00059 | 89.07 +0.05 −0.06 | 0.798 +0.019 −0.020 | 49.35 +1.86 −1.87 | 1.962 +0.029 −0.028 | 2692 +67 −61 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 63 times over 3.9 yr; T0 2455775.851747 ± 0.000426, P 18.47763364 ± 1.8e-5 d; χ²ᵣ 2.136, scatter 5.569 min (median error 3.78 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1767 ± 3390 ms/yr (ΔBIC 3.563).

![O − C of Kepler-560 b](figures/Kepler-560_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-560 b folded, Kepler](figures/Kepler-560_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-560 b subtracted; 126,340 points over 1139.22 d, white noise 35960 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.68. Listed: 2.701742 d (17570 ppm, SNR 26.58, 68 transits); 74.87784 d (61790 ppm, SNR 15.13, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.701742 d | 17570 | 4.24 | 26.58 | 68 | threshold (inconsistent depths: χ²/dof 13.7; odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (22038 and 13293 ppm): an eclipsing binary at 5.4035 d?; odd/even transits offset by 20.1 min (3.3σ): an eccentric eclipsing binary at 5.4035 d?) |
| 5.403475 d | 23230 | 3.82 | 23.22 | 33 | alias (inconsistent depths: χ²/dof 17.4; odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (27219 and 19195 ppm): an eclipsing binary at 10.8070 d?; secondary eclipse at phase 0.496, 59% of the transit's depth (SNR 13.4): a companion that bright is a star (eclipsing binary)) |
| 10.80714 d | 26370 | 4.05 | 19.7 | 17 | alias (inconsistent depths: χ²/dof 22.1; secondary eclipse at phase 0.503, 65% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 1.350849 d | 8979 | 4 | 18.44 | 136 | alias (inconsistent depths: χ²/dof 9.2; odd/even depths differ by 18.0σ; odd/even depths differ by 18.1σ (18075 and 416 ppm): an eclipsing binary at 2.7017 d?) |
| 16.21029 d | 26740 | 3.94 | 16.34 | 12 | alias (inconsistent depths: χ²/dof 21.1; secondary eclipse at phase 0.332, 79% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-560 b subtracted; 311,697 points over 1459.45 d, white noise 399.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.15332 d | 311.2 | 1.57 | 7.441 | 34 | candidate |
| 23.55755 d | 196 | 2.68 | 7.407 | 50 | threshold (one transit deviates (epoch 18, 4.3σ; another planet's transit or a gap's edge?)) |
| 72.31082 d | 347.3 | 3.3 | 7.301 | 13 | candidate (one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (156 and 492 ppm): an eclipsing binary at 144.6216 d?) |
| 6.539819 d | 223.9 | 0.474 | 7.047 | 29 | candidate (one transit deviates (epoch 197, -3.4σ; another planet's transit or a gap's edge?)) |
| 13.87761 d | 341 | 0.404 | 6.934 | 14 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

