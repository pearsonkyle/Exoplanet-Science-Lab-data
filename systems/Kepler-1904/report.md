# Kepler-1904

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299089587 | 13 | 2 min, 10 min, 3 min | 150,225 | 2459391 to 2460584 |
| Kepler | kplr012352520 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1904 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 68 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 283 | folded (SNR 16.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 315 transits folded at one period: T0 2455692.84246 ± 0.000843, P 4.5769822 ± 0.00000916 d, 589 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1904 b subtracted; 149,393 points over 1193.68 d, white noise 28060 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 26.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.08024 d | 467900 | 0.631 | 44.5 | 1 | threshold (1 transit with data) |
| 95.23241 d | 188300 | 0.977 | 34.82 | 3 | threshold (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 1043.8; odd/even depths differ by 44.2σ; odd/even depths differ by 44.5σ (656033 and 66424 ppm): an eclipsing binary at 190.4648 d?) |
| 77.12696 d | 95830 | 2.08 | 29.84 | 4 | threshold (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 480.1; odd/even depths differ by 32.2σ; odd/even depths differ by 34.7σ (236725 and 5626 ppm): an eclipsing binary at 154.2539 d?) |
| 92.54846 d | 100400 | 1.37 | 29.09 | 3 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 901.3; odd/even depths differ by 39.7σ; odd/even depths differ by 50.6σ (805402 and 43652 ppm): an eclipsing binary at 185.0969 d?; odd/even transits offset by 42.1 min (38.0σ): an eccentric eclipsing binary at 185.0969 d?) |
| 53.46808 d | 77980 | 0.578 | 18.28 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 50.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.3σ; odd/even depths differ by 17.3σ (9434 and 157597 ppm): an eclipsing binary at 106.9362 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1904 b subtracted; 64,593 points over 1459.45 d, white noise 762.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.27065 d | 248.8 | 0.705 | 5.748 | 0 |  (0 transits with data) |
| 7.424462 d | 227.1 | 1.09 | 5.509 | 39 | candidate |
| 2.57594 d | 197.6 | 0.493 | 5.495 | 0 |  (0 transits with data) |
| 0.8175992 d | 130.1 | 0.344 | 5.315 | 0 |  (0 transits with data) |
| 0.840902 d | 128.5 | 0.312 | 5.01 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

