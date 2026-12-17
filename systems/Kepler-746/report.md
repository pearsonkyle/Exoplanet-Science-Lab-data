# Kepler-746

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122515955 | 7 | 30 min, 10 min, 2 min | 50,086 | 2458683 to 2460533 |
| Kepler | kplr001865042 | 16 | 29 min, 59 s | 103,399 | 2454965 to 2456424 |

## Kepler-746 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.96) | — | — | — | — | — | — | — | not run |
| Kepler | 351 | folded (SNR 20.6) | — | 0.01054 +0.00200 −0.00200 | 86.64 +1.93 −1.31 | 0.606 +0.188 −0.344 | 10.09 +1.05 −0.85 | 2.087 +0.440 −0.369 | 111 +46 −38 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 385 transits folded at one period: T0 2455693.64095 ± 0.00156, P 3.4815946 ± 0.0000129 d, 113 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-746 b folded, Kepler](figures/Kepler-746_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-746 b subtracted; 49,782 points over 1849.77 d, white noise 7733 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.24532 d | 35510 | 3.95 | 23.58 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?)) |
| 85.22501 d | 35490 | 3.95 | 23.58 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.4σ; odd/even depths differ by 31.4σ (13004 and 134639 ppm): an eclipsing binary at 170.4500 d?) |
| 92.4539 d | 42140 | 2.34 | 20.56 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?)) |
| 61.63593 d | 42140 | 2.34 | 20.56 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?)) |
| 46.22695 d | 42140 | 2.34 | 20.56 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-746 b subtracted; 103,094 points over 1459.45 d, white noise 180.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.283278 d | 44.29 | 0.374 | 6.05 | 22 | candidate |
| 5.932086 d | 60.44 | 0.788 | 5.606 | 4 | candidate |
| 2.801525 d | 32.17 | 1.05 | 4.971 | 73 | alias |
| 0.8853546 d | 26.35 | 0.465 | 4.843 | 32 | candidate |
| 2.250913 d | 30.51 | 0.831 | 4.696 | 12 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

