# Kepler-543

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121123361 | 7 | 30 min, 2 min | 107,523 | 2458683 to 2460533 |
| Kepler | kplr003733628 | 17 | 29 min, 59 s | 99,688 | 2454954 to 2456424 |

## Kepler-543 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | 83 | 5.66 | 0.03069 +0.00032 −0.00031 | 89.66 +0.22 −0.25 | 0.188 +0.131 −0.121 | 31.93 +0.60 −1.01 | 3.365 +0.028 −0.029 | 942 +20 −19 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 83 times over 4.0 yr; T0 2455683.046777 ± 0.000693, P 13.89959926 ± 2.6e-5 d; χ²ᵣ 4.234, scatter 23.55 min (median error 5.66 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1983 ± 4030 ms/yr (ΔBIC 3.394).

![O − C of Kepler-543 b](figures/Kepler-543_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-543 b folded, Kepler](figures/Kepler-543_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-543 b subtracted; 107,089 points over 1849.77 d, white noise 6144 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.46126 d | 3997 | 1.87 | 6.163 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 94.38391 d | 3925 | 1.72 | 6.151 | 3 | candidate |
| 71.60784 d | 4165 | 1.72 | 6.148 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 41.35696 d | 2644 | 1.87 | 5.913 | 4 | candidate |
| 12.08993 d | 1926 | 1.01 | 5.636 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-543 b subtracted; 99,298 points over 1470.42 d, white noise 148 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.69821 d | 186.6 | 5.61 | 20.37 | 31 | residue (inconsistent depths: χ²/dof 31.1; odd/even transits offset by 40.3 min (4.1σ): an eccentric eclipsing binary at 83.3964 d?; secondary eclipse at phase 0.343, 39% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 83.39276 d | 211.3 | 5.99 | 17.34 | 16 | alias (inconsistent depths: χ²/dof 37.7; odd/even depths differ by 7.3σ; odd/even depths differ by 7.1σ (136 and 309 ppm): an eclipsing binary at 166.7855 d?; secondary eclipse at phase 0.501, 70% of the transit's depth (SNR 11.4): a companion that bright is a star (eclipsing binary)) |
| 20.84929 d | 95.77 | 5.47 | 14.58 | 59 | residue (inconsistent depths: χ²/dof 20.9; odd/even depths differ by 14.1σ; odd/even depths differ by 13.7σ (9 and 188 ppm): an eclipsing binary at 41.6986 d?) |
| 90.36177 d | 116.3 | 7.88 | 10.27 | 14 | candidate (inconsistent depths: χ²/dof 10.7; odd/even depths differ by 7.9σ; odd/even depths differ by 8.3σ (32 and 219 ppm): an eclipsing binary at 180.7235 d?; secondary eclipse at phase 0.077, 84% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 51.12711 d | 90.53 | 7.38 | 10.27 | 25 | alias (inconsistent depths: χ²/dof 21.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

