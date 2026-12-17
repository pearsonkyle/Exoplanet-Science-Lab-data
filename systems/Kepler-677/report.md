# Kepler-677

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267746941 | 3 | 2 min | 46,588 | 2460480 to 2460559 |
| Kepler | kplr011960862 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-677 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | 207 | 4.87 | 0.05109 +0.00076 −0.00081 | 86.26 +0.64 −0.57 | 0.632 +0.053 −0.075 | 9.64 +0.69 −0.55 | 4.396 +0.037 −0.051 | 2610 +78 −82 | ok, not converged, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 207 times over 4.0 yr; T0 2455703.617396 ± 0.000245, P 6.57531635 ± 3.9e-6 d; χ²ᵣ 1.084, scatter 5.41 min (median error 4.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): -53.32 ± 663 ms/yr (ΔBIC 5.326).

![O − C of Kepler-677 b](figures/Kepler-677_b_oc.svg)

**Velocities:** velocity search incomplete.

![Kepler-677 b folded, Kepler](figures/Kepler-677_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-677 b subtracted; 46,321 points over 79.3183 d, white noise 48550 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.57737 d | 34930 | 1.95 | 9.907 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 27.90764 d | 117900 | 2.66 | 8.779 | 1 | threshold (1 transit with data) |
| 13.37744 d | 20490 | 1.99 | 7.956 | 4 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 4, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (33352 and 10665 ppm): an eclipsing binary at 26.7549 d?) |
| 17.71448 d | 19290 | 1.84 | 7.822 | 5 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 9.7) |
| 10.63099 d | 17060 | 1.2 | 6.754 | 7 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 5, 2.9σ; another planet's transit or a gap's edge?); odd/even transits offset by 29.8 min (4.2σ): an eccentric eclipsing binary at 21.2620 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-677 b subtracted; 64,572 points over 1459.45 d, white noise 444.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.199703 d | 151.7 | 0.651 | 5.498 | 0 |  (0 transits with data) |
| 4.345039 d | 138.5 | 0.624 | 5.424 | 0 |  (0 transits with data) |
| 6.791076 d | 143 | 0.85 | 5.265 | 0 |  (0 transits with data) |
| 1.934186 d | 106.4 | 0.438 | 5.259 | 0 |  (0 transits with data) |
| 2.845806 d | 89.36 | 0.785 | 4.913 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

