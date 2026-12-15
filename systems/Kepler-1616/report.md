# Kepler-1616

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158274583 | 11 | 30 min, 10 min, 2 min | 100,790 | 2458683 to 2460559 |
| Kepler | kplr009009036 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1616 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 198 | folded (SNR 11.4) | — | 0.00625 +0.00026 −0.00027 | 88.84 +0.79 −1.06 | 0.172 +0.148 −0.117 | 8.52 +0.34 −0.40 | 5.960 +0.264 −0.192 | 39 +3 −3 | ok, 196 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 214 transits folded at one period: T0 2455692.30026 ± 0.00559, P 6.7628083 ± 0.0000898 d, 36.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1616 b folded, Kepler](figures/Kepler-1616_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1616 b subtracted; 100,260 points over 1875.84 d, white noise 5278 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.75984 d | 130000 | 0.393 | 64.38 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 79.6σ; another planet's transit or a gap's edge?)) |
| 93.8814 d | 125600 | 0.393 | 63.41 | 1 | residue (1 transit with data) |
| 97.91081 d | 142800 | 0.393 | 56.48 | 0 | residue (0 transits with data) |
| 72.45729 d | 98780 | 0.393 | 56.39 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 83.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 98.1σ; odd/even depths differ by 101.2σ (5692 and 434314 ppm): an eclipsing binary at 144.9146 d?) |
| 81.03325 d | 92190 | 0.393 | 53.95 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 83.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 98.2σ; odd/even depths differ by 56.6σ (194726 and 969 ppm): an eclipsing binary at 162.0665 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1616 b subtracted; 64,603 points over 1459.45 d, white noise 134.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.9407 d | 37.09 | 4.61 | 6.281 | 79 | candidate |
| 1.918998 d | 33.8 | 0.542 | 5.983 | 0 |  (0 transits with data) |
| 85.37434 d | 65.4 | 5.7 | 5.861 | 17 | candidate (one transit deviates (epoch 13, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (102 and 35 ppm): an eclipsing binary at 170.7487 d?) |
| 5.638354 d | 40.23 | 1.02 | 5.677 | 20 | candidate |
| 3.838193 d | 15.83 | 4.23 | 5.413 | 356 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

