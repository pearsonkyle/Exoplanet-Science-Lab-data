# Kepler-129

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164999822 | 12 | 30 min, 2 min | 169,280 | 2458683 to 2460559 |
| Kepler | kplr010586004 | 19 | 29 min, 59 s | 332,842 | 2454954 to 2456424 |

## Kepler-129 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 59 | 12.3 | 0.01306 +0.00015 −0.00014 | 89.58 +0.29 −0.42 | 0.122 +0.116 −0.085 | 16.55 +0.21 −0.29 | 7.316 +0.058 −0.063 | 171 +4 −4 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 59 times over 3.9 yr; T0 2455625.705549 ± 0.001180, P 15.79193417 ± 4.9e-5 d; χ²ᵣ 1.56, scatter 17.24 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4571 ± 8090 ms/yr (ΔBIC 3.58).

![O − C of Kepler-129 b](figures/Kepler-129_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.347 +0.017 −0.020 g/cm³, every a/R★ from it): Rp/R★ 0.01321 +0.00022 −0.00025, i 89.58 +0.29 −0.39°, b 0.122 +0.110 −0.083, a/R★ 16.59 +0.27 −0.32.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1357 m/s, mass < 18.8 M Jup (95%), e held. The catalogue: K 4.5 m/s, 0.06292704 M Jup, e 0.01.

![Kepler-129 b folded, Kepler](figures/Kepler-129_b_kepler_fold.svg)

## Kepler-129 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 11 | 9.14 | 0.01470 +0.00022 −0.00022 | 89.35 +0.07 −0.06 | 0.577 +0.036 −0.045 | 50.65 +1.75 −1.49 | 10.333 +0.141 −0.121 | 216 +7 −6 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 11 times over 3.6 yr; T0 2455617.190288 ± 0.001740, P 82.20044239 ± 4.1e-4 d; χ²ᵣ 1.054, scatter 9.455 min (median error 9.14 min). No flag.

No period stands out in the O − C.

Period change (not significant): -16730 ± 59800 ms/yr (ΔBIC 2.315).

![O − C of Kepler-129 c](figures/Kepler-129_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.347 +0.017 −0.020 g/cm³, every a/R★ from it): Rp/R★ 0.01467 +0.00023 −0.00022, i 89.33 +0.03 −0.04°, b 0.584 +0.024 −0.023, a/R★ 49.84 +0.81 −0.98.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 924.3 m/s, mass < 22.05 M Jup (95%), e held. The catalogue: K 5.5 m/s, 0.13529313 M Jup, e 0.2.

![Kepler-129 c folded, Kepler](figures/Kepler-129_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-129 b, Kepler-129 c subtracted; 168,531 points over 1875.82 d, white noise 1921 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.66147 d | 1413 | 4.31 | 9.077 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 96.26875 d | 930 | 8.62 | 8.552 | 3 | alias (single event: one transit carries 65% of the SNR²) |
| 60.75206 d | 861 | 5.63 | 7.702 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.7σ (520 and 1685 ppm): an eclipsing binary at 121.5041 d?) |
| 91.12808 d | 858.9 | 5.63 | 7.694 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 11, -3.9σ; another planet's transit or a gap's edge?)) |
| 79.75914 d | 957.6 | 3.99 | 7.681 | 3 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 20, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (575 and 1752 ppm): an eclipsing binary at 159.5183 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-129 b, Kepler-129 c subtracted; 331,658 points over 1470.43 d, white noise 68.86 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Listed: 52.79828 d (84.63 ppm, SNR 8.609, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.79828 d | 84.63 | 2.28 | 8.609 | 17 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 25.7; odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (128 and 43 ppm): an eclipsing binary at 105.5966 d?) |
| 78.99819 d | 89.05 | 2.59 | 8.288 | 12 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 18, 14.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.7σ (41 and 143 ppm): an eclipsing binary at 157.9964 d?) |
| 24.74662 d | 53.96 | 1.91 | 7.838 | 39 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 59, 14.7σ; another planet's transit or a gap's edge?)) |
| 17.75614 d | 50.57 | 1.55 | 7.758 | 51 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 82, 19.8σ; another planet's transit or a gap's edge?)) |
| 27.95989 d | 51.14 | 2.29 | 7.723 | 36 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 52, 16.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

