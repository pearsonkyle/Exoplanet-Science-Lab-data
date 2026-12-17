# Kepler-785

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137402055 | 8 | 2 min | 146,694 | 2459391 to 2460559 |
| Kepler | kplr003749365 | 16 | 29 min | 63,172 | 2455003 to 2456424 |

## Kepler-785 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 107 | folded (SNR 20.5) | — | 0.16655 +0.00686 −0.00646 | 86.87 +1.09 −0.68 | 0.468 +0.091 −0.150 | 8.60 +0.40 −0.33 | 1.881 +0.055 −0.058 | 27739 +2334 −2111 | ok, 107 windows |
| Kepler | 661 | 660 | 0.694 | — | — | — | — | — | — | no posterior, 660 windows |

TESS: too shallow to time transit by transit; all 112 transits folded at one period: T0 2459975.69789 ± 0.00143, P 1.9737690 ± 0.00000838 d, 27800 ppm in the fold.

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 660 times over 3.9 yr; T0 2455718.295797 ± 0.000019, P 1.97376086 ± 9.3e-8 d; χ²ᵣ 1.146, scatter 1.043 min (median error 0.694 min). No flag.

No period stands out in the O − C.

Period change (not significant): 13.7 ± 16 ms/yr (ΔBIC 5.649).

![O − C of Kepler-785 b](figures/Kepler-785_b_oc.svg)

**Velocities:** no velocities.

![Kepler-785 b folded, TESS](figures/Kepler-785_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-785 b subtracted; 146,131 points over 1168.55 d, white noise 80940 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.54859 d | 99820 | 2.44 | 12.44 | 2 | threshold (single event: one transit carries 66% of the SNR²) |
| 68.68669 d | 85880 | 3.47 | 11.15 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 13, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.4σ (116571 and 64649 ppm): an eclipsing binary at 137.3734 d?) |
| 61.44593 d | 59220 | 4.1 | 10.59 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 76.93821 d | 81110 | 1.63 | 10.53 | 3 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 4, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (113442 and 59101 ppm): an eclipsing binary at 153.8764 d?) |
| 83.22614 d | 69790 | 2.09 | 10.42 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 5, -5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-785 b subtracted; 63,060 points over 1421.19 d, white noise 720.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.58021 d | 1609 | 0.846 | 9.577 | 0 | residue (0 transits with data) |
| 96.99164 d | 1130 | 1.37 | 8.747 | 11 | residue (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 16.2; odd/even depths differ by 3.8σ) |
| 61.14997 d | 1091 | 0.985 | 8.597 | 0 | residue (0 transits with data) |
| 79.21944 d | 1253 | 0.899 | 8.572 | 0 |  (0 transits with data) |
| 60.38505 d | 1098 | 0.892 | 8.406 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

