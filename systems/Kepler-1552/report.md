# Kepler-1552

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003747817 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1552 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | 7 | 22.8 | 0.03194 +0.00105 −0.00089 | 89.88 +0.07 −0.07 | 0.265 +0.137 −0.164 | 130.63 +4.59 −4.84 | 10.681 +0.305 −0.247 | 1020 +68 −56 | ok, 7 windows |

Kepler fit: rprs sits at the edge of its prior.

**All missions on one line:** 7 times over 3.5 yr; T0 2455789.402714 ± 0.029200, P 184.72697573 ± 1.5e-2 d; χ²ᵣ 19.64, scatter 84.28 min (median error 22.8 min). Flags: excess scatter.

![O − C of Kepler-1552 b](figures/Kepler-1552_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1552 b folded, Kepler](figures/Kepler-1552_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1552 b subtracted; 64,558 points over 1459.45 d, white noise 382.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.23719 d | 183.9 | 2.34 | 9.185 | 93 | threshold (one transit deviates (epoch 17, 5.6σ; another planet's transit or a gap's edge?)) |
| 28.47527 d | 208.5 | 2.31 | 7.393 | 47 | alias (inconsistent depths: χ²/dof 2.9) |
| 63.0837 d | 406 | 1.25 | 7.255 | 14 | candidate (inconsistent depths: χ²/dof 5.3) |
| 56.95245 d | 250.8 | 2.88 | 7.108 | 24 | candidate (inconsistent depths: χ²/dof 5.6) |
| 73.41745 d | 235.2 | 4.53 | 7.056 | 18 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 6.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

