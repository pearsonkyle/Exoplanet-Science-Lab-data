# Kepler-376

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137219378 | 7 | 30 min, 10 min, 2 min | 51,545 | 2458683 to 2460533 |
| Kepler | kplr003342794 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-376 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 277 | folded (SNR 14.2) | — | 0.00833 +0.00035 −0.00030 | 87.57 +1.27 −0.87 | 0.367 +0.117 −0.191 | 8.62 +0.30 −0.34 | 4.098 +0.162 −0.164 | 69 +6 −5 | ok, 277 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 294 transits folded at one period: T0 2455696.60919 ± 0.00357, P 4.9203278 ± 0.0000417 d, 61.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-376 b folded, Kepler](figures/Kepler-376_b_kepler_fold.svg)

## Kepler-376 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 21.8) | — | 0.01757 +0.00073 −0.00071 | 86.94 +0.15 −0.14 | 0.916 +0.010 −0.012 | 17.18 +0.73 −0.60 | 2.793 +0.115 −0.109 | 309 +26 −24 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455698.38600 ± 0.00209, P 14.1721791 ± 0.0000702 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-376 c folded, Kepler](figures/Kepler-376_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-376 b, Kepler-376 c subtracted; 51,293 points over 1849.77 d, white noise 8760 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 53.7. Listed: 43.56023 d (225800 ppm, SNR 114.2, 2 transits); 70.39186 d (138300 ppm, SNR 72.21, 2 transits); 82.32083 d (84960 ppm, SNR 64.93, 3 transits); 61.98981 d (67260 ppm, SNR 63.52, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.49166 d | 208200 | 7.27 | 119.5 | 1 | residue (1 transit with data) |
| 94.50221 d | 213300 | 6.9 | 119.2 | 1 | residue (1 transit with data; odd/even depths differ by 43.4σ (18301 and 213685 ppm): an eclipsing binary at 189.0044 d?; odd/even transits offset by 212.8 min (22.6σ): an eccentric eclipsing binary at 189.0044 d?) |
| 80.58607 d | 229600 | 5.64 | 114.7 | 1 | residue (1 transit with data) |
| 84.82782 d | 227500 | 5.64 | 114.4 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, -8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 87.7σ (6458 and 228859 ppm): an eclipsing binary at 169.6556 d?; odd/even transits offset by -196.2 min (12.2σ): an eccentric eclipsing binary at 169.6556 d?) |
| 43.56023 d | 225800 | 5.64 | 114.2 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 37, -8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 89.9σ (7103 and 228943 ppm): an eclipsing binary at 87.1205 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-376 b, Kepler-376 c subtracted; 64,599 points over 1459.45 d, white noise 183.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.34563 d | 49.17 | 0.563 | 5.955 | 0 |  (0 transits with data) |
| 1.830794 d | 33.68 | 0.681 | 5.116 | 0 |  (0 transits with data) |
| 3.657011 d | 43.2 | 0.831 | 5.074 | 0 |  (0 transits with data) |
| 2.670488 d | 38.65 | 0.748 | 5.063 | 0 |  (0 transits with data) |
| 0.9142541 d | 25.5 | 0.578 | 5.039 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

