# Kepler-1982

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121215807 | 9 | 30 min, 10 min, 2 min | 86,456 | 2458683 to 2460533 |
| Kepler | kplr004548098 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1982 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |
| Kepler | 356 | folded (SNR 11.3) | — | 0.00649 +0.00038 −0.00041 | 85.41 +0.55 −0.48 | 0.719 +0.058 −0.067 | 9.00 +0.37 −0.37 | 2.294 +0.174 −0.182 | 42 +5 −5 | ok, 281 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 379 transits folded at one period: T0 2455688.64708 ± 0.00195, P 3.8231840 ± 0.0000175 d, 38.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1982 b folded, Kepler](figures/Kepler-1982_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1982 b subtracted; 85,971 points over 1849.77 d, white noise 3714 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.94758 d | 4178 | 4.32 | 7.753 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (10662 and 2471 ppm): an eclipsing binary at 195.8952 d?) |
| 0.5179848 d | 199.9 | 2.85 | 6.51 | 439 | candidate (inconsistent depths: χ²/dof 2.4) |
| 1.034286 d | 304.3 | 2.03 | 5.908 | 219 | candidate (inconsistent depths: χ²/dof 1.5) |
| 5.689257 d | 802.4 | 1.57 | 5.86 | 39 | alias (inconsistent depths: χ²/dof 4.1) |
| 0.5002557 d | 168.3 | 2.95 | 5.714 | 460 | candidate (inconsistent depths: χ²/dof 2.0) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1982 b subtracted; 65,037 points over 1470.42 d, white noise 90.28 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.215797 d | 34.96 | 1.49 | 7.729 | 258 | threshold |
| 10.43151 d | 45.22 | 1.46 | 6.974 | 125 | alias |
| 1.952921 d | 8.802 | 10 | 6.962 | 700 | candidate |
| 2.60783 d | 24.33 | 1.04 | 6.645 | 63 | alias (odd/even depths differ by 4.1σ (9 and 39 ppm): an eclipsing binary at 5.2157 d?) |
| 15.64689 d | 38.93 | 2.34 | 5.968 | 91 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

