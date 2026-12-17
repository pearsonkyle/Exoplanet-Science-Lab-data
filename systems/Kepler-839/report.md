# Kepler-839

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159580625 | 7 | 30 min, 10 min, 2 min | 64,572 | 2458711 to 2460533 |
| Kepler | kplr008950853 | 18 | 29 min, 59 s | 106,273 | 2454954 to 2456424 |

## Kepler-839 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | 31 | 14.9 | 0.01853 +0.00025 −0.00025 | 89.80 +0.14 −0.21 | 0.117 +0.121 −0.083 | 33.82 +0.52 −0.72 | 8.608 +0.107 −0.095 | 343 +9 −9 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 31 times over 3.9 yr; T0 2455723.952398 ± 0.001830, P 37.81456321 ± 1.5e-4 d; χ²ᵣ 1.081, scatter 15.78 min (median error 14.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): 12920 ± 25900 ms/yr (ΔBIC 3.164).

![O − C of Kepler-839 b](figures/Kepler-839_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-839 b folded, Kepler](figures/Kepler-839_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-839 b subtracted; 64,183 points over 1821.75 d, white noise 6047 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.73. Listed: 42.61626 d (20430 ppm, SNR 11.43, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.22914 d | 56300 | 0.339 | 14.7 | 0 |  (0 transits with data) |
| 96.60866 d | 58220 | 0.339 | 13.91 | 1 |  (1 transit with data) |
| 82.02916 d | 52460 | 0.339 | 13.85 | 1 |  (1 transit with data) |
| 32.75773 d | 41640 | 0.339 | 13.08 | 1 |  (1 transit with data) |
| 42.61626 d | 20430 | 1.01 | 11.43 | 2 | candidate (odd/even depths differ by 5.4σ (29027 and 9223 ppm): an eclipsing binary at 85.2325 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-839 b subtracted; 105,978 points over 1470.42 d, white noise 151.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5295735 d | 23.13 | 0.354 | 5.639 | 58 | candidate |
| 10.05432 d | 42.34 | 2.05 | 5.574 | 123 | alias |
| 1.156204 d | 23.5 | 0.642 | 5.183 | 27 | candidate |
| 13.3367 d | 44.04 | 1.91 | 5.02 | 97 | alias |
| 5.494863 d | 41.11 | 0.894 | 4.995 | 6 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

