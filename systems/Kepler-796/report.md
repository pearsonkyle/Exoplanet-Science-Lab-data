# Kepler-796

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121214909 | 8 | 30 min, 10 min, 2 min | 66,735 | 2458683 to 2460533 |
| Kepler | kplr004043190 | 18 | 29 min, 59 s | 140,205 | 2454954 to 2456424 |

## Kepler-796 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 19.8) | — | 0.01362 +0.00097 −0.00080 | 80.28 +0.37 −0.42 | 0.962 +0.004 −0.004 | 5.70 +0.21 −0.21 | 2.786 +0.085 −0.080 | 185 +27 −21 | ok, 169 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 205 transits folded at one period: T0 2455686.78126 ± 0.00223, P 6.4008452 ± 0.0000336 d, 112 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-796 b folded, Kepler](figures/Kepler-796_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-796 b subtracted; 66,339 points over 1849.77 d, white noise 3190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 22.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.28559 d | 741000 | 0.309 | 242.4 | 0 | residue (0 transits with data) |
| 80.9451 d | 740900 | 0.309 | 242.4 | 0 | residue (0 transits with data) |
| 66.59589 d | 407600 | 0.309 | 179.8 | 0 | residue (0 transits with data) |
| 86.3818 d | 401600 | 0.309 | 179.1 | 0 | residue (0 transits with data) |
| 87.36282 d | 400800 | 0.309 | 178.8 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-796 b subtracted; 139,701 points over 1470.43 d, white noise 132.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Listed: 86.24236 d (586.3 ppm, SNR 16.2, 2 transits); 57.49042 d (353.9 ppm, SNR 12.49, 2 transits); 41.43053 d (414.8 ppm, SNR 11.95, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.85004 d | 1999 | 0.398 | 22.86 | 1 |  (1 transit with data) |
| 95.67786 d | 1104 | 0.466 | 16.77 | 1 |  (1 transit with data) |
| 86.24236 d | 586.3 | 0.781 | 16.2 | 2 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 17, 16.7σ; another planet's transit or a gap's edge?)) |
| 43.12039 d | 358.2 | 0.662 | 13.04 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 34, 18.5σ; another planet's transit or a gap's edge?)) |
| 57.49042 d | 353.9 | 0.815 | 12.49 | 2 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 25, 17.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

