# Kepler-1857

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184556217 | 2 | 2 min | 36,057 | 2459420 to 2460367 |
| Kepler | kplr004484336 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1857 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 15.6) | — | 0.01408 +0.00098 −0.00090 | 87.87 +1.14 −1.12 | 0.688 +0.139 −0.290 | 18.40 +4.72 −3.89 | 2.741 +0.199 −0.107 | 198 +28 −24 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 133 transits folded at one period: T0 2455694.71590 ± 0.00224, P 8.9434659 ± 0.0000475 d, 172 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1857 b folded, Kepler](figures/Kepler-1857_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1857 b subtracted; 35,914 points over 947.444 d, white noise 16210 ppm; periods 0.5 to 36.8 d; the periodogram's noise floor is SNR 3.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.149785 d | 2311 | 6.35 | 8.921 | 44 | candidate |
| 0.5703281 d | 1349 | 7.08 | 8.023 | 92 | candidate |
| 2.299597 d | 2341 | 5.9 | 6.484 | 24 | alias |
| 0.5789138 d | 1181 | 6.03 | 6.205 | 91 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (1889 and 498 ppm): an eclipsing binary at 1.1578 d?) |
| 3.458227 d | 3228 | 4.44 | 6.089 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1857 b subtracted; 51,629 points over 1459.45 d, white noise 242.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.562252 d | 88.62 | 1.02 | 5.482 | 9 | candidate |
| 2.357175 d | 64.22 | 0.532 | 5.157 | 0 |  (0 transits with data) |
| 1.500006 d | 52.57 | 0.499 | 5.143 | 0 |  (0 transits with data) |
| 4.827322 d | 70.77 | 0.876 | 5.089 | 0 |  (0 transits with data) |
| 5.815805 d | 67.96 | 1.14 | 5.08 | 58 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

