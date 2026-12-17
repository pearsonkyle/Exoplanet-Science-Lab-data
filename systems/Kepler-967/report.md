# Kepler-967

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003326377 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-967 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 100 | folded (SNR 50.1) | — | 0.02460 +0.00054 −0.00050 | 89.07 +0.20 −0.17 | 0.453 +0.065 −0.084 | 27.88 +1.06 −0.95 | 3.330 +0.052 −0.051 | 605 +27 −25 | ok, 98 windows |

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455689.46812 ± 0.00272, P 13.2271723 ± 0.0000853 d, 629 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-967 b folded, Kepler](figures/Kepler-967_b_kepler_fold.svg)

## Kepler-967 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | 6 | 8.35 | 0.04250 +0.00098 −0.00099 | 89.88 +0.05 −0.03 | 0.368 +0.086 −0.128 | 170.02 +6.12 −6.05 | 8.700 +0.175 −0.147 | 1806 +84 −83 | ok, 6 windows |

**All missions on one line:** 6 times over 3.3 yr; T0 2455585.646865 ± 0.002070, P 198.71582105 ± 1.0e-3 d; χ²ᵣ 0.7396, scatter 6.917 min (median error 8.35 min). No flag.

![O − C of Kepler-967 c](figures/Kepler-967_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-967 c folded, Kepler](figures/Kepler-967_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-967 b, Kepler-967 c subtracted; 64,554 points over 1459.45 d, white noise 279.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.58694 d | 271.9 | 3.79 | 9.806 | 17 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 14.0; odd/even depths differ by 4.0σ; odd/even depths differ by 4.5σ (421 and 167 ppm): an eclipsing binary at 145.1739 d?; odd/even transits offset by -59.5 min (4.2σ): an eccentric eclipsing binary at 145.1739 d?) |
| 98.19602 d | 336.6 | 2.58 | 9.015 | 13 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 10, 15.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.5σ (145 and 555 ppm): an eclipsing binary at 196.3920 d?) |
| 93.297 d | 233.8 | 5.49 | 9.013 | 14 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 30.1; odd/even depths differ by 8.0σ; odd/even depths differ by 7.9σ (42 and 451 ppm): an eclipsing binary at 186.5940 d?) |
| 90.71647 d | 197.4 | 6.37 | 8.981 | 16 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 27.1; odd/even depths differ by 9.2σ; odd/even depths differ by 9.0σ (22 and 423 ppm): an eclipsing binary at 181.4329 d?) |
| 52.50672 d | 276.2 | 1.92 | 8.509 | 24 | threshold (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 10.7; odd/even depths differ by 5.9σ; odd/even depths differ by 5.8σ (96 and 467 ppm): an eclipsing binary at 105.0134 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

