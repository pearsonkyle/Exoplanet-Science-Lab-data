# Kepler-1316

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171502232 | 9 | 30 min, 10 min, 2 min | 87,540 | 2458683 to 2460559 |
| Kepler | kplr005128673 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1316 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 15 | 11.6 | 0.02823 +0.00028 −0.00024 | 89.98 +0.01 −0.02 | 0.020 +0.023 −0.014 | 55.23 +0.07 −0.05 | 12.508 +0.012 −0.019 | 797 +16 −14 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 15 times over 3.6 yr; T0 2455705.077382 ± 0.001960, P 87.97257722 ± 4.9e-4 d; χ²ᵣ 0.9567, scatter 11.79 min (median error 11.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -81800 ± 98700 ms/yr (ΔBIC 2.021).

![O − C of Kepler-1316 b](figures/Kepler-1316_b_oc.svg)

**Transits and velocities in one fit** (12 velocities: Gaia RVS, 12): the sets are too coarse for this planet: K < 397.7 m/s, mass < 7.581 M Jup (95%), e held.

![Kepler-1316 b folded, Kepler](figures/Kepler-1316_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1316 b subtracted; 87,103 points over 1875.84 d, white noise 8553 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.67639 d | 16010 | 3.22 | 19.79 | 7 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 435.4; odd/even depths differ by 6.1σ; odd/even depths differ by 5.8σ (21848 and 12382 ppm): an eclipsing binary at 55.3528 d?; odd/even transits offset by 42.5 min (6.6σ): an eccentric eclipsing binary at 55.3528 d?) |
| 43.89656 d | 14750 | 2.96 | 19.38 | 7 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 383.5; odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (18907 and 11535 ppm): an eclipsing binary at 87.7931 d?) |
| 29.74016 d | 18270 | 2.96 | 17.62 | 5 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 349.9; odd/even depths differ by 17.2σ; odd/even depths differ by 17.2σ (43033 and 5389 ppm): an eclipsing binary at 59.4803 d?) |
| 42.64003 d | 14160 | 3.5 | 17.43 | 6 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 291.2; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (16052 and 10463 ppm): an eclipsing binary at 85.2801 d?) |
| 13.87562 d | 7177 | 3.5 | 16.85 | 18 | threshold (inconsistent depths: χ²/dof 213.6; odd/even depths differ by 5.1σ; odd/even depths differ by 4.5σ (9341 and 5521 ppm): an eclipsing binary at 27.7512 d?; odd/even transits offset by -29.2 min (9.3σ): an eccentric eclipsing binary at 27.7512 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1316 b subtracted; 64,587 points over 1459.45 d, white noise 235.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.92666 d | 183.1 | 2.27 | 6.188 | 17 | candidate |
| 86.42007 d | 156.4 | 3.49 | 6.176 | 15 | residue |
| 42.07503 d | 140.3 | 1.91 | 5.947 | 32 | candidate |
| 55.44799 d | 113.2 | 3.83 | 5.73 | 24 | candidate (one transit deviates (epoch 20, 4.1σ; another planet's transit or a gap's edge?)) |
| 36.22007 d | 155 | 1.32 | 5.701 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

