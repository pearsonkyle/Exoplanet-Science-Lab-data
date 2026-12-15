# Kepler-1752

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417655835 | 5 | 2 min | 81,746 | 2460368 to 2460584 |
| Kepler | kplr012406749 | 16 | 29 min | 63,172 | 2455003 to 2456424 |

## Kepler-1752 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 22 | 10.7 | 0.04720 +0.00130 −0.00124 | 89.72 +0.16 −0.13 | 0.360 +0.140 −0.195 | 73.96 +3.56 −4.49 | 5.713 +0.128 −0.120 | 2227 +125 −115 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 3.7 yr; T0 2455731.626043 ± 0.004350, P 56.35859440 ± 6.2e-4 d; χ²ᵣ 8.879, scatter 28.12 min (median error 10.7 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -442000 ± 106000 ms/yr (ΔBIC -150.4).

![O − C of Kepler-1752 b](figures/Kepler-1752_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1752 b folded, Kepler](figures/Kepler-1752_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1752 b subtracted; 81,294 points over 216.64 d, white noise 42690 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.78269 d | 24240 | 1.19 | 5.949 | 4 | candidate |
| 25.91657 d | 34930 | 0.908 | 5.877 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 2.50111 d | 7663 | 0.806 | 5.525 | 48 | candidate |
| 43.12005 d | 13770 | 3.29 | 5.516 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 5.002248 d | 9140 | 1.08 | 5.478 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1752 b subtracted; 62,978 points over 1421.2 d, white noise 685.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.89478 d | 396.3 | 1.13 | 5.749 | 17 | candidate |
| 35.57307 d | 340.7 | 2.23 | 5.533 | 37 | candidate |
| 10.30984 d | 223 | 1.48 | 5.508 | 125 | candidate |
| 5.723684 d | 199.7 | 0.947 | 5.317 | 0 |  (0 transits with data) |
| 7.341468 d | 241.5 | 0.839 | 5.315 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

