# Kepler-1852

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121465404 | 2 | 2 min | 32,902 | 2460480 to 2460533 |
| Kepler | kplr005174858 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1852 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | folded (SNR 16.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455692.40830 ± 0.00112, P 7.9709994 ± 0.0000212 d, 388 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1852 b subtracted; 32,694 points over 53.2489 d, white noise 31290 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.75841 d | 43290 | 0.548 | 7.338 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 26.13989 d | 14880 | 4.96 | 7.249 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 25.62149 d | 12710 | 4.93 | 6.753 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 6.6663 d | 19630 | 0.615 | 6.1 | 7 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (33421 and 9468 ppm): an eclipsing binary at 13.3326 d?) |
| 5.104934 d | 17840 | 0.463 | 5.793 | 10 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1852 b subtracted; 64,566 points over 1459.45 d, white noise 428.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.3537 d | 202.8 | 4.18 | 6.308 | 27 | candidate (inconsistent depths: χ²/dof 3.5) |
| 63.70855 d | 312.3 | 2.23 | 5.996 | 20 | candidate |
| 8.018714 d | 168.1 | 0.836 | 5.788 | 0 |  (0 transits with data) |
| 3.987852 d | 128.4 | 0.719 | 5.755 | 0 |  (0 transits with data) |
| 4.04586 d | 144.7 | 0.565 | 5.592 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

