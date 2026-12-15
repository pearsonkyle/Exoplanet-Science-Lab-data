# Kepler-1770

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268603980 | 4 | 2 min | 74,595 | 2460313 to 2460559 |
| Kepler | kplr007779077 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1770 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | folded (SNR 32.1) | — | 0.02828 +0.00084 −0.00073 | 88.59 +0.11 −0.13 | 0.781 +0.028 −0.030 | 31.82 +1.60 −1.66 | 2.703 +0.064 −0.057 | 800 +48 −41 | ok, 72 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455695.19551 ± 0.00224, P 16.8419153 ± 0.0000894 d, 669 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1770 b folded, Kepler](figures/Kepler-1770_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1770 b subtracted; 74,247 points over 246.342 d, white noise 34210 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.59609 d | 211500 | 1.54 | 27.15 | 1 | alias (1 transit with data) |
| 75.45702 d | 210500 | 1.65 | 26.82 | 1 | untested (1 transit with data; odd/even depths differ by 13.9σ (32314 and 210128 ppm): an eclipsing binary at 150.9140 d?; odd/even transits offset by -37.0 min (3.4σ): an eccentric eclipsing binary at 150.9140 d?) |
| 68.57666 d | 111300 | 1.3 | 21.18 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.3σ; odd/even depths differ by 18.3σ (25277 and 218107 ppm): an eclipsing binary at 137.1533 d?) |
| 74.04041 d | 100100 | 1.41 | 19.92 | 2 | untested (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.2σ; odd/even depths differ by 19.2σ (18519 and 213081 ppm): an eclipsing binary at 148.0808 d?) |
| 55.53031 d | 100100 | 1.41 | 19.92 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 14.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1770 b subtracted; 64,545 points over 1459.45 d, white noise 261.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.6959 d | 158.7 | 6.57 | 8.773 | 39 | residue (inconsistent depths: χ²/dof 6.2) |
| 67.39693 d | 195.3 | 7.61 | 8.64 | 20 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 8.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (120 and 268 ppm): an eclipsing binary at 134.7939 d?) |
| 73.60768 d | 196.3 | 7.84 | 8.016 | 18 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 12.7) |
| 43.10401 d | 130.8 | 8.06 | 7.334 | 34 | candidate (inconsistent depths: χ²/dof 12.4) |
| 52.58073 d | 191 | 5.49 | 7.315 | 24 | alias (inconsistent depths: χ²/dof 10.4; odd/even depths differ by 3.0σ (296 and 136 ppm): an eclipsing binary at 105.1615 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

