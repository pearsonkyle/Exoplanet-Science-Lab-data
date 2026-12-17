# Kepler-776

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121114760 | 2 | 2 min | 31,061 | 2460480 to 2460533 |
| Kepler | kplr006272413 | 22 | 29 min, 59 s | 456,844 | 2454965 to 2456424 |

## Kepler-776 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 259 | folded (SNR 13.9) | — | 0.01386 +0.00177 −0.00131 | 87.73 +1.18 −0.73 | 0.567 +0.177 −0.300 | 14.27 +0.61 −0.58 | 2.208 +0.330 −0.399 | 192 +52 −35 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 281 transits folded at one period: T0 2455696.08317 ± 0.00144, P 4.8972232 ± 0.0000167 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-776 b folded, Kepler](figures/Kepler-776_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-776 b subtracted; 30,872 points over 53.2489 d, white noise 27600 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.444615 d | 5814 | 1.24 | 5.769 | 28 | candidate |
| 3.64597 d | 10100 | 0.908 | 5.698 | 12 | alias |
| 0.977337 d | 4406 | 1.18 | 5.351 | 45 | alias |
| 1.251777 d | 8041 | 0.444 | 5.265 | 34 | candidate |
| 2.857891 d | 10790 | 0.493 | 5.237 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-776 b subtracted; 455,790 points over 1459.41 d, white noise 421.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.14859 d | 1221 | 1.28 | 16.82 | 8 | threshold (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 144.9; odd/even depths differ by 4.7σ) |
| 42.58129 d | 960.5 | 0.832 | 14.54 | 7 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 163.0; odd/even depths differ by 15.9σ; odd/even depths differ by 10.2σ (318 and 1671 ppm): an eclipsing binary at 85.1626 d?) |
| 72.32332 d | 837.3 | 1.71 | 13.96 | 17 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 51.6) |
| 89.5038 d | 699.2 | 2.16 | 12.26 | 15 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 46.1; odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (550 and 961 ppm): an eclipsing binary at 179.0076 d?; odd/even transits offset by 36.1 min (3.4σ): an eccentric eclipsing binary at 179.0076 d?) |
| 28.38122 d | 439.3 | 1.25 | 10.25 | 28 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 45.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

