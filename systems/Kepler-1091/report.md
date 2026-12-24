# Kepler-1091

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269262974 | 2 | 2 min | 36,148 | 2460507 to 2460559 |
| Kepler | kplr007918992 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1091 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 936 | folded (SNR 26.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1000 transits folded at one period: T0 2455694.47693 ± 0.00167, P 1.4347512 ± 0.00000569 d, 163 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1091 b subtracted; 35,992 points over 52.6542 d, white noise 21580 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.22. Listed: 23.94271 d (39900 ppm, SNR 9.704, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.94271 d | 39900 | 0.608 | 9.704 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 11.97021 d | 14100 | 0.957 | 6.789 | 5 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 10.4; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (29497 and 3812 ppm): an eclipsing binary at 23.9404 d?) |
| 8.269917 d | 12350 | 1.02 | 6.505 | 6 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 4, 4.3σ; another planet's transit or a gap's edge?)) |
| 5.985979 d | 9758 | 0.999 | 6.435 | 9 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 6.6) |
| 6.273086 d | 9820 | 1.1 | 6.097 | 8 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 2, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1091 b subtracted; 64,590 points over 1459.45 d, white noise 325.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.25812 d | 160 | 1.47 | 6.144 | 72 | candidate |
| 1.895245 d | 67.23 | 0.629 | 5.341 | 0 |  (0 transits with data) |
| 0.8781965 d | 58.89 | 0.354 | 5.108 | 0 |  (0 transits with data) |
| 1.744514 d | 63.62 | 0.563 | 4.964 | 0 |  (0 transits with data) |
| 0.5411452 d | 46.18 | 0.282 | 4.587 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
