# Kepler-1717

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27396246 | 13 | 30 min, 2 min, 3 min | 189,925 | 2458683 to 2460584 |
| Kepler | kplr011566064 | 17 | 29 min, 59 s | 91,077 | 2454965 to 2456424 |

## Kepler-1717 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 8.96) | — | 0.01681 +0.00139 −0.00153 | 88.30 +0.62 −0.51 | 0.822 +0.065 −0.162 | 27.61 +7.56 −4.70 | 5.123 +0.333 −0.302 | 283 +49 −49 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455703.71280 ± 0.00638, P 30.6529242 ± 0.000464 d, 238 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1717 b folded, Kepler](figures/Kepler-1717_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1717 b subtracted; 189,096 points over 1900.97 d, white noise 7936 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.73. Listed: 66.67214 d (14890 ppm, SNR 10.97, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.67214 d | 14890 | 0.944 | 10.97 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 10, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (21356 and 8312 ppm): an eclipsing binary at 133.3443 d?) |
| 29.33401 d | 3620 | 2.19 | 8.603 | 11 | unstable (inconsistent depths: χ²/dof 6.4; odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (5106 and 2409 ppm): an eclipsing binary at 58.6680 d?) |
| 81.5458 d | 5450 | 5.68 | 8.6 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 57.1413 d | 4320 | 4.82 | 8.149 | 3 | candidate (single event: one transit carries 75% of the SNR²; odd/even transits offset by -100.0 min (4.2σ): an eccentric eclipsing binary at 114.2826 d?) |
| 14.66736 d | 2619 | 1.89 | 8.068 | 19 | candidate (one transit deviates (epoch 126, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (1465 and 3767 ppm): an eclipsing binary at 29.3347 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1717 b subtracted; 90,749 points over 1459.45 d, white noise 132.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.79. Listed: 76.05319 d (1228 ppm, SNR 30.92, 18 transits); 50.70081 d (894.9 ppm, SNR 26.6, 25 transits); 21.72874 d (376.3 ppm, SNR 17.28, 58 transits); 16.90085 d (313.4 ppm, SNR 16.3, 78 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.05319 d | 1228 | 5.83 | 30.92 | 18 | threshold (inconsistent depths: χ²/dof 101.3; odd/even depths differ by 32.7σ; odd/even depths differ by 32.8σ (31 and 2636 ppm): an eclipsing binary at 152.1064 d?) |
| 50.70081 d | 894.9 | 5.59 | 26.6 | 25 | threshold (inconsistent depths: χ²/dof 81.3) |
| 38.02606 d | 649.8 | 5.74 | 22.91 | 35 | alias (inconsistent depths: χ²/dof 63.0; odd/even depths differ by 20.9σ; odd/even depths differ by 20.9σ (1236 and 53 ppm): an eclipsing binary at 76.0521 d?) |
| 30.42152 d | 517.4 | 5.08 | 19.87 | 43 | residue (inconsistent depths: χ²/dof 55.0) |
| 25.34995 d | 410.8 | 6.21 | 18.54 | 52 | alias (inconsistent depths: χ²/dof 44.4; odd/even depths differ by 18.3σ; odd/even depths differ by 18.1σ (849 and 41 ppm): an eclipsing binary at 50.6999 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
