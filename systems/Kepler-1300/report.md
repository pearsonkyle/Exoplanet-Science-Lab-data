# Kepler-1300

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121865605 | 9 | 30 min, 10 min, 2 min | 87,063 | 2458683 to 2460533 |
| Kepler | kplr004914566 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1300 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | folded (SNR 11.4) | — | 0.00713 +0.00032 −0.00032 | 88.45 +0.38 −0.32 | 0.541 +0.078 −0.112 | 19.99 +1.15 −1.17 | 7.253 +0.253 −0.263 | 51 +5 −5 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455689.46739 ± 0.00661, P 22.2417218 ± 0.000346 d, 45.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 3505 m/s, mass < 61.3 M Jup (95%), e held.

![Kepler-1300 b folded, Kepler](figures/Kepler-1300_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1300 b subtracted; 86,598 points over 1849.77 d, white noise 3018 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.59091 d | 125300 | 0.455 | 93.4 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -61.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 83.7σ; odd/even depths differ by 101.4σ (254950 and 5273 ppm): an eclipsing binary at 159.1818 d?) |
| 97.8181 d | 92380 | 0.455 | 79.9 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, 84.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 105.2σ; odd/even depths differ by 104.8σ (254973 and 2461 ppm): an eclipsing binary at 195.6362 d?) |
| 80.64232 d | 82140 | 0.455 | 76.51 | 1 | residue (1 transit with data; odd/even depths differ by 107.5σ (254971 and 4993 ppm): an eclipsing binary at 161.2846 d?) |
| 68.23558 d | 81780 | 0.455 | 76.5 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 85.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 104.5σ; odd/even depths differ by 107.5σ (4993 and 254959 ppm): an eclipsing binary at 136.4712 d?) |
| 88.50543 d | 76030 | 0.455 | 73.23 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1300 b subtracted; 65,047 points over 1470.42 d, white noise 97.53 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7996918 d | 23.35 | 0.273 | 6.15 | 0 |  (0 transits with data) |
| 90.18354 d | 63.06 | 4.11 | 5.878 | 15 | candidate |
| 9.248637 d | 28.81 | 1.7 | 5.421 | 140 | candidate |
| 7.849634 d | 16.6 | 4.3 | 5.326 | 172 | candidate |
| 1.043052 d | 13.08 | 0.841 | 5.273 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

