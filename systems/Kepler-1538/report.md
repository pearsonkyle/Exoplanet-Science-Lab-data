# Kepler-1538

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164522561 | 3 | 2 min | 47,217 | 2460480 to 2460559 |
| Kepler | kplr008934103 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1538 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.71) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 7 | 32.1 | 0.02348 +0.00080 −0.00083 | 89.95 +0.03 −0.05 | 0.111 +0.117 −0.077 | 136.80 +4.68 −4.20 | 9.896 +0.306 −0.324 | 551 +38 −38 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.4 yr; T0 2455829.589399 ± 0.007630, P 175.14346227 ± 3.2e-3 d; χ²ᵣ 0.3513, scatter 13.32 min (median error 32.1 min). No flag.

![O − C of Kepler-1538 b](figures/Kepler-1538_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1538 b folded, Kepler](figures/Kepler-1538_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1538 b subtracted; 46,946 points over 79.3175 d, white noise 25570 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.88709 d | 11940 | 2.06 | 7.13 | 5 | threshold |
| 28.48864 d | 18720 | 1.74 | 6.559 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 33.05268 d | 23140 | 1.09 | 6.198 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 27.77411 d | 13230 | 2.03 | 6.097 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 14.23831 d | 12460 | 1.43 | 6.068 | 5 | candidate (one transit deviates (epoch 1, 2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (20054 and 7369 ppm): an eclipsing binary at 28.4766 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1538 b subtracted; 64,556 points over 1459.45 d, white noise 387.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.79538 d | 196.1 | 4.48 | 5.746 | 18 | candidate |
| 9.665282 d | 155 | 0.909 | 5.744 | 0 |  (0 transits with data) |
| 1.192714 d | 99.35 | 0.253 | 5.513 | 0 |  (0 transits with data) |
| 23.70683 d | 187 | 1.33 | 5.234 | 38 | alias |
| 14.86337 d | 107.7 | 2.28 | 5.071 | 89 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

