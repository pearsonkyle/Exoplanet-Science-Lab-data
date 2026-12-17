# Kepler-659

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158489787 | 3 | 2 min | 45,241 | 2460480 to 2460559 |
| Kepler | kplr010395381 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-659 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | folded (SNR 31.4) | — | 0.02784 +0.00061 −0.00063 | 88.97 +0.12 −0.12 | 0.614 +0.044 −0.051 | 34.06 +1.39 −1.25 | 3.264 +0.063 −0.056 | 775 +35 −35 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 83 transits folded at one period: T0 2455690.89743 ± 0.00275, P 17.6717615 ± 0.000115 d, 715 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-659 b folded, Kepler](figures/Kepler-659_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-659 b subtracted; 44,980 points over 79.318 d, white noise 31900 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 4.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.23669 d | 224200 | 0.466 | 22.53 | 1 | alias (1 transit with data) |
| 25.18695 d | 219400 | 0.482 | 22.51 | 1 | threshold (1 transit with data) |
| 26.97152 d | 226600 | 0.454 | 22.42 | 1 |  (1 transit with data) |
| 30.35323 d | 137000 | 0.472 | 18.14 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -10.2σ; another planet's transit or a gap's edge?)) |
| 13.03204 d | 123500 | 0.456 | 17.45 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 4, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.3σ; odd/even depths differ by 14.3σ (23269 and 226450 ppm): an eclipsing binary at 26.0641 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-659 b subtracted; 64,557 points over 1459.45 d, white noise 443.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.463461 d | 197.2 | 0.769 | 5.83 | 0 |  (0 transits with data) |
| 7.602784 d | 152 | 1.04 | 5.823 | 21 | candidate |
| 5.799242 d | 123 | 1.17 | 5.625 | 81 | candidate |
| 17.04795 d | 215.4 | 1.02 | 5.532 | 2 | unstable |
| 6.923945 d | 190 | 0.541 | 5.477 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

