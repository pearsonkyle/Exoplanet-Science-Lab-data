# Kepler-1554

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120900025 | 2 | 2 min | 31,075 | 2460480 to 2460533 |
| Kepler | kplr006349881 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1554 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 6 | 26.6 | 0.03002 +0.00138 −0.00135 | 89.86 +0.06 −0.04 | 0.447 +0.107 −0.170 | 176.71 +9.09 −9.00 | 7.930 +0.348 −0.309 | 901 +85 −79 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 3.3 yr; T0 2455746.997047 ± 0.005640, P 198.08824166 ± 2.6e-3 d; χ²ᵣ 0.5039, scatter 14.47 min (median error 26.6 min). No flag.

![O − C of Kepler-1554 b](figures/Kepler-1554_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1554 b folded, Kepler](figures/Kepler-1554_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1554 b subtracted; 30,886 points over 53.2488 d, white noise 44750 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.53409 d | 82980 | 3.4 | 7.187 | 1 |  (1 transit with data) |
| 13.63924 d | 51200 | 1.01 | 6.746 | 2 | alias (single event: one transit carries 83% of the SNR²; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (31166 and 77734 ppm): an eclipsing binary at 27.2785 d?) |
| 14.33635 d | 49210 | 0.947 | 6.372 | 2 | alias (single event: one transit carries 87% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (27521 and 78008 ppm): an eclipsing binary at 28.6727 d?) |
| 22.82947 d | 47870 | 1.02 | 6.341 | 2 | alias (single event: one transit carries 87% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (25710 and 77717 ppm): an eclipsing binary at 45.6589 d?) |
| 21.58302 d | 47000 | 1.08 | 6.328 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (25526 and 77600 ppm): an eclipsing binary at 43.1660 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1554 b subtracted; 64,549 points over 1459.45 d, white noise 500.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.29299 d | 300.5 | 1.19 | 5.78 | 20 | candidate |
| 58.47696 d | 289.8 | 2.38 | 5.551 | 24 | candidate |
| 10.79662 d | 214.5 | 0.844 | 5.442 | 0 |  (0 transits with data) |
| 1.832152 d | 96.86 | 0.692 | 5.434 | 0 |  (0 transits with data) |
| 7.459646 d | 173.7 | 0.764 | 5.206 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

