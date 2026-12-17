# Kepler-252

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271769940 | 2 | 2 min | 36,093 | 2460507 to 2460559 |
| Kepler | kplr008505670 | 17 | 29 min, 59 s | 162,444 | 2454965 to 2456391 |

## Kepler-252 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 20.5) | — | 0.01674 +0.00176 −0.00184 | 88.09 +0.50 −0.34 | 0.655 +0.100 −0.169 | 19.56 +0.72 −0.68 | 2.032 +0.282 −0.252 | 280 +62 −58 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 197 transits folded at one period: T0 2455677.28570 ± 0.00151, P 6.6683554 ± 0.0000245 d, 307 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-252 b folded, Kepler](figures/Kepler-252_b_kepler_fold.svg)

## Kepler-252 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | 108 | 5.91 | 0.03685 +0.00062 −0.00061 | 89.28 +0.25 −0.22 | 0.346 +0.086 −0.114 | 27.40 +1.01 −1.00 | 2.955 +0.032 −0.030 | 1358 +46 −45 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 108 times over 3.9 yr; T0 2455688.257641 ± 0.000475, P 10.84845150 ± 1.3e-5 d; χ²ᵣ 1.428, scatter 9.337 min (median error 5.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2013 ± 2050 ms/yr (ΔBIC 3.304).

![O − C of Kepler-252 c](figures/Kepler-252_c_oc.svg)

**Velocities:** no velocities.

![Kepler-252 c folded, Kepler](figures/Kepler-252_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-252 b, Kepler-252 c subtracted; 35,916 points over 52.654 d, white noise 20680 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.557006 d | 5059 | 1.67 | 5.732 | 13 | candidate |
| 10.42678 d | 13120 | 0.646 | 5.714 | 5 | unstable |
| 6.711351 d | 8728 | 0.996 | 5.624 | 7 | residue |
| 4.328148 d | 12460 | 0.263 | 5.307 | 12 | alias |
| 3.175929 d | 8958 | 0.368 | 5.247 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-252 b, Kepler-252 c subtracted; 161,902 points over 1426.42 d, white noise 329.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.34095 d | 208.9 | 6.86 | 12.86 | 36 | threshold (inconsistent depths: χ²/dof 4.2; odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (285 and 130 ppm): an eclipsing binary at 66.6819 d?; secondary eclipse at phase 0.210, 55% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 66.681 d | 275.7 | 7.5 | 12.77 | 19 | alias (inconsistent depths: χ²/dof 4.7) |
| 74.56103 d | 317.8 | 3.59 | 9.764 | 17 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 19.5; odd/even depths differ by 6.3σ; odd/even depths differ by 6.0σ (125 and 516 ppm): an eclipsing binary at 149.1221 d?) |
| 37.28063 d | 226.6 | 3.09 | 8.65 | 32 | threshold (inconsistent depths: χ²/dof 11.5; odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (103 and 337 ppm): an eclipsing binary at 74.5613 d?) |
| 16.6704 d | 97.79 | 7.05 | 8.623 | 72 | alias (inconsistent depths: χ²/dof 3.9; odd/even depths differ by 9.7σ; odd/even depths differ by 8.3σ (20 and 208 ppm): an eclipsing binary at 33.3408 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

