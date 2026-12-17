# Kepler-1912

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123444694 | 12 | 30 min, 2 min | 171,129 | 2458683 to 2460559 |
| Kepler | kplr009569711 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1912 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 222 | folded (SNR 24.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 242 transits folded at one period: T0 2455687.72080 ± 0.000925, P 6.0592209 ± 0.0000132 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1912 b subtracted; 170,363 points over 1875.82 d, white noise 2855 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.42. Listed: 99.96135 d (2191 ppm, SNR 9.866, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.96135 d | 2191 | 3.81 | 9.866 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 85.68033 d | 1599 | 3.82 | 9.176 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 21, -3.4σ; another planet's transit or a gap's edge?)) |
| 68.36135 d | 2844 | 2.67 | 9.123 | 2 | candidate (single event: one transit carries 71% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (2084 and 4235 ppm): an eclipsing binary at 136.7227 d?) |
| 76.13155 d | 1551 | 3.25 | 8.949 | 4 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 10.8) |
| 95.73766 d | 2647 | 1.78 | 8.9 | 3 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 17, -3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1912 b subtracted; 64,972 points over 1470.42 d, white noise 81.04 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.98965 d | 122.9 | 6.88 | 11.19 | 19 | residue (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 36.1; odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (39 and 200 ppm): an eclipsing binary at 155.9793 d?) |
| 66.52827 d | 134.6 | 5.43 | 11.15 | 19 | residue (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 33.8; odd/even depths differ by 8.8σ; odd/even depths differ by 8.8σ (247 and 33 ppm): an eclipsing binary at 133.0565 d?) |
| 72.55621 d | 190.9 | 2.42 | 10.92 | 16 | residue (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 38.3) |
| 84.62415 d | 162.6 | 4.26 | 10.82 | 15 | residue (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 43.6; odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (254 and 95 ppm): an eclipsing binary at 169.2483 d?) |
| 64.88587 d | 131.1 | 4.94 | 10.65 | 20 | residue (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 36.0; odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (195 and 69 ppm): an eclipsing binary at 129.7717 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

