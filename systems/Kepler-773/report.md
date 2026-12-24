# Kepler-773

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122682991 | 6 | 30 min, 10 min, 2 min | 33,134 | 2458683 to 2460340 |
| Kepler | kplr002849805 | 16 | 29 min, 59 s | 114,969 | 2454965 to 2456424 |

## Kepler-773 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 4.42) | — | — | — | — | — | — | — | not run |
| Kepler | 322 | folded (SNR 34.9) | — | 0.01442 +0.00085 −0.00103 | 85.39 +0.33 −0.34 | 0.783 +0.036 −0.031 | 9.78 +0.36 −0.35 | 1.899 +0.070 −0.104 | 208 +25 −29 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 366 transits folded at one period: T0 2455695.43603 ± 0.0016, P 3.7491101 ± 0.0000142 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-773 b folded, Kepler](figures/Kepler-773_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-773 b subtracted; 32,937 points over 1656.16 d, white noise 4431 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 46.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.46778 d | 291400 | 1.27 | 127.8 | 1 | threshold (1 transit with data) |
| 61.64519 d | 288400 | 1.27 | 127.2 | 1 | alias (1 transit with data) |
| 86.20226 d | 119000 | 1.92 | 88.71 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 95.1σ; another planet's transit or a gap's edge?)) |
| 67.52218 d | 115800 | 1.92 | 86.51 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 96.0σ; another planet's transit or a gap's edge?)) |
| 83.10454 d | 119100 | 1.78 | 86.49 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 95.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 117.8σ; odd/even depths differ by 122.0σ (3993 and 358167 ppm): an eclipsing binary at 166.2091 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-773 b subtracted; 114,675 points over 1459.45 d, white noise 141.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.65765 d | 104.2 | 1.4 | 6.383 | 27 | candidate |
| 76.1757 d | 112.3 | 1.92 | 5.893 | 18 | candidate |
| 2.168864 d | 36.62 | 0.485 | 5.57 | 17 | alias |
| 1.783862 d | 31.01 | 0.509 | 5.263 | 20 | alias |
| 1.201582 d | 29.65 | 0.368 | 5.231 | 31 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
