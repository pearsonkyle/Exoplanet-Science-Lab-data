# Kepler-955

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121603761 | 4 | 2 min | 69,973 | 2460313 to 2460533 |
| Kepler | kplr005088591 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-955 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | 86 | 8.8 | 0.03322 +0.00071 −0.00055 | 89.58 +0.26 −0.25 | 0.240 +0.127 −0.146 | 32.98 +0.94 −1.24 | 3.376 +0.051 −0.051 | 1103 +48 −36 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 86 times over 3.9 yr; T0 2455729.411293 ± 0.001320, P 14.53246566 ± 4.8e-5 d; χ²ᵣ 4.662, scatter 36.46 min (median error 8.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 9672 ± 8230 ms/yr (ΔBIC -1.985).

![O − C of Kepler-955 b](figures/Kepler-955_b_oc.svg)

**Velocities:** no velocities.

![Kepler-955 b folded, Kepler](figures/Kepler-955_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-955 b subtracted; 69,567 points over 220.275 d, white noise 14980 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.71098 d | 12630 | 0.762 | 6.831 | 4 | residue |
| 3.187258 d | 4600 | 0.748 | 6.468 | 28 | candidate |
| 20.34686 d | 7884 | 1.7 | 6.18 | 4 | candidate (single event: one transit carries 72% of the SNR²) |
| 22.44865 d | 7464 | 1.46 | 6.083 | 5 | candidate (single event: one transit carries 66% of the SNR²) |
| 13.34748 d | 6183 | 1.36 | 5.942 | 7 | unstable (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-955 b subtracted; 64,504 points over 1459.45 d, white noise 260.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.535237 d | 98.39 | 23.6 | 14.79 | 185 | threshold (inconsistent depths: χ²/dof 3.1; secondary eclipse at phase 0.456, 57% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 3.767042 d | 80.66 | 14.9 | 13.66 | 368 | alias (inconsistent depths: χ²/dof 3.4; odd/even depths differ by 3.6σ; odd/even depths differ by 3.8σ (112 and 67 ppm): an eclipsing binary at 7.5341 d?; odd/even transits offset by 541.9 min (5.5σ): an eccentric eclipsing binary at 7.5341 d?) |
| 15.07542 d | 114.4 | 27.2 | 13.07 | 93 | alias (inconsistent depths: χ²/dof 3.1; secondary eclipse at phase 0.514, 65% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 67.84538 d | 298.4 | 10.2 | 10.13 | 22 | residue (inconsistent depths: χ²/dof 10.3; secondary eclipse at phase 0.786, 72% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 30.1417 d | 142.5 | 19.6 | 9.755 | 46 | alias (inconsistent depths: χ²/dof 4.1; secondary eclipse at phase 0.509, 79% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

