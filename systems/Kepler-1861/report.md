# Kepler-1861

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27649489 | 13 | 30 min, 10 min, 3 min, 2 min | 130,651 | 2458683 to 2460584 |
| Kepler | kplr011771430 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1861 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 16.4) | — | 0.01432 +0.00048 −0.00051 | 88.84 +0.11 −0.10 | 0.789 +0.029 −0.033 | 38.98 +2.14 −1.97 | 5.003 +0.149 −0.167 | 205 +14 −14 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455702.41006 ± 0.004, P 40.0305791 ± 0.00038 d, 164 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1861 b folded, Kepler](figures/Kepler-1861_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1861 b subtracted; 129,980 points over 1900.97 d, white noise 6399 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Listed: 94.12157 d (11800 ppm, SNR 10.64, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.95837 d | 45420 | 3.95 | 16.81 | 1 |  (1 transit with data; odd/even depths differ by 13.9σ (4290 and 45426 ppm): an eclipsing binary at 191.9167 d?; odd/even transits offset by 110.0 min (5.9σ): an eccentric eclipsing binary at 191.9167 d?) |
| 79.52876 d | 81380 | 0.501 | 16.49 | 0 |  (0 transits with data) |
| 94.12157 d | 11800 | 3.69 | 10.64 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 12.4σ; another planet's transit or a gap's edge?)) |
| 86.77058 d | 8271 | 3.4 | 8.963 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 13.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (5151 and 11948 ppm): an eclipsing binary at 173.5412 d?) |
| 84.78392 d | 6003 | 3.69 | 7.672 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (1661 and 6003 ppm): an eclipsing binary at 169.5678 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1861 b subtracted; 64,569 points over 1459.45 d, white noise 162.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.24838 d | 60.54 | 7.38 | 6.356 | 27 | candidate (one transit deviates (epoch 3, 6.0σ; another planet's transit or a gap's edge?)) |
| 16.40088 d | 55.85 | 2.59 | 6.137 | 81 | candidate |
| 10.07106 d | 37.26 | 3.42 | 6.125 | 135 | alias |
| 8.369379 d | 49.55 | 1.61 | 5.905 | 152 | candidate |
| 6.825535 d | 52.48 | 1.12 | 5.85 | 53 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
