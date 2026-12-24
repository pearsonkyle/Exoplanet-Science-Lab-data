# Kepler-1328

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164778883 | 10 | 30 min, 10 min, 3 min, 2 min | 85,124 | 2458683 to 2460559 |
| Kepler | kplr008415200 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1328 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 293 | folded (SNR 21.1) | — | 0.00944 +0.00030 −0.00029 | 87.12 +0.98 −0.62 | 0.452 +0.082 −0.139 | 9.00 +0.40 −0.37 | 3.485 +0.119 −0.111 | 89 +6 −5 | ok, 288 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 321 transits folded at one period: T0 2455694.19236 ± 0.00303, P 4.5215678 ± 0.0000325 d, 81.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 4080 m/s, mass < 34.25 M Jup (95%), e held.

![Kepler-1328 b folded, Kepler](figures/Kepler-1328_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1328 b subtracted; 84,736 points over 1875.84 d, white noise 5122 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Listed: 93.88618 d (33230 ppm, SNR 29.36, 2 transits); 82.63722 d (22150 ppm, SNR 25.85, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.88618 d | 33230 | 2.78 | 29.36 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 17, 15.0σ; another planet's transit or a gap's edge?)) |
| 82.63722 d | 22150 | 4.59 | 25.85 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 19, 13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.6σ; odd/even depths differ by 17.6σ (39006 and 8706 ppm): an eclipsing binary at 165.2744 d?) |
| 96.17233 d | 16840 | 3.02 | 19.89 | 3 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 258.0; odd/even depths differ by 15.6σ; odd/even depths differ by 15.5σ (27400 and 284 ppm): an eclipsing binary at 192.3447 d?) |
| 41.22127 d | 17860 | 1.8 | 18.5 | 4 | candidate (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 140.6; odd/even depths differ by 7.7σ; odd/even depths differ by 7.8σ (22085 and 4552 ppm): an eclipsing binary at 82.4425 d?) |
| 13.74709 d | 5274 | 3.12 | 15.63 | 15 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 129.8) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1328 b subtracted; 64,583 points over 1459.45 d, white noise 155.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.539896 d | 33.17 | 0.818 | 5.622 | 0 |  (0 transits with data) |
| 0.8388201 d | 38.92 | 0.197 | 5.608 | 0 |  (0 transits with data) |
| 7.238 d | 47.8 | 1.16 | 5.599 | 62 | candidate |
| 7.555112 d | 31.62 | 2.55 | 5.483 | 178 | candidate |
| 3.618892 d | 28.01 | 1.5 | 5.345 | 354 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
