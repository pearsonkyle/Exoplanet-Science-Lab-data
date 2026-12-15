# Kepler-1740

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138479461 | 1 | 2 min | 18,788 | 2460313 to 2460340 |
| Kepler | kplr003859628 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-1740 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 30.6) | — | 0.02542 +0.00068 −0.00067 | 89.01 +0.55 −0.47 | 0.311 +0.128 −0.171 | 17.98 +0.63 −0.92 | 3.396 +0.078 −0.087 | 646 +35 −34 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455807.13444 ± 0.0029, P 8.1724117 ± 0.0000663 d, 673 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1740 b folded, Kepler](figures/Kepler-1740_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1740 b subtracted; 18,708 points over 26.6622 d, white noise 46060 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.094326 d | 21560 | 0.457 | 5.214 | 12 | candidate |
| 7.618994 d | 23790 | 1 | 4.92 | 4 | unstable (single event: one transit carries 53% of the SNR²) |
| 1.146225 d | 17440 | 0.337 | 4.906 | 22 | candidate |
| 2.442182 d | 27540 | 0.289 | 4.842 | 10 | alias |
| 1.047468 d | 12390 | 0.571 | 4.837 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1740 b subtracted; 41,845 points over 1238.54 d, white noise 526.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.252065 d | 145.5 | 1.06 | 5.891 | 42 | alias |
| 63.04435 d | 551.7 | 1.32 | 5.853 | 10 | candidate |
| 2.367058 d | 182.9 | 0.425 | 5.525 | 0 |  (0 transits with data) |
| 0.9181852 d | 130.4 | 0.322 | 5.478 | 0 |  (0 transits with data) |
| 6.504161 d | 189.2 | 1.04 | 5.419 | 17 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

