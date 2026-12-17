# Kepler-956

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424867045 | 10 | 30 min, 10 min, 3 min, 2 min | 93,294 | 2458683 to 2460559 |
| Kepler | kplr011298298 | 20 | 29 min, 59 s | 343,793 | 2454965 to 2456424 |

## Kepler-956 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 228 | 211 | 5.23 | 0.02567 +0.00025 −0.00027 | 86.43 +0.20 −0.23 | 0.823 +0.017 −0.017 | 13.22 +0.53 −0.53 | 1.860 +0.020 −0.018 | 659 +13 −14 | ok, not converged, 211 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 211 times over 4.0 yr; T0 2455687.584639 ± 0.000368, P 5.24867139 ± 4.6e-6 d; χ²ᵣ 2.342, scatter 8.891 min (median error 5.23 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 232.62 d, half-amplitude 7.973 ± 0.51 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 4.94e-29.

![O − C of Kepler-956 b](figures/Kepler-956_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-956 b folded, Kepler](figures/Kepler-956_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-956 b subtracted; 92,757 points over 1875.84 d, white noise 4564 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.58. Listed: 94.0438 d (26350 ppm, SNR 25.54, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.0438 d | 26350 | 3.15 | 25.54 | 2 | threshold (single event: one transit carries 89% of the SNR²) |
| 68.05024 d | 24160 | 2.63 | 21.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, -8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 16.1σ (3854 and 29996 ppm): an eclipsing binary at 136.1005 d?; odd/even transits offset by 43.7 min (3.4σ): an eccentric eclipsing binary at 136.1005 d?) |
| 95.18389 d | 16490 | 3.43 | 20.37 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.1σ; another planet's transit or a gap's edge?)) |
| 81.81369 d | 16300 | 3.44 | 20.11 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.3σ; another planet's transit or a gap's edge?)) |
| 66.38332 d | 15300 | 3.15 | 19.62 | 3 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 16, -12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.5σ; odd/even depths differ by 14.8σ (27956 and 4842 ppm): an eclipsing binary at 132.7666 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-956 b subtracted; 342,312 points over 1459.46 d, white noise 121.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.696446 d | 24.16 | 9.36 | 7.874 | 257 | threshold (one transit deviates (epoch 267, 6.7σ; another planet's transit or a gap's edge?)) |
| 89.23447 d | 120.3 | 8.86 | 7.59 | 10 | alias (inconsistent depths: χ²/dof 5.7) |
| 99.70423 d | 117 | 6.8 | 7.352 | 13 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 12.6; odd/even depths differ by 6.6σ; odd/even depths differ by 5.7σ (38 and 218 ppm): an eclipsing binary at 199.4085 d?) |
| 9.393505 d | 29 | 9.93 | 6.871 | 128 | alias (one transit deviates (epoch 133, 6.8σ; another planet's transit or a gap's edge?)) |
| 7.786492 d | 33.72 | 5.6 | 6.751 | 155 | alias (one transit deviates (epoch 183, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

