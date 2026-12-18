# Kepler-1313

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63213622 | 8 | 2 min | 147,342 | 2459391 to 2460559 |
| Kepler | kplr006779260 | 22 | 29 min, 59 s | 414,911 | 2454954 to 2456391 |

## Kepler-1313 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 325 | 275 | 5.01 | 0.02265 +0.00028 −0.00031 | 86.11 +0.18 −0.20 | 0.838 +0.012 −0.012 | 12.36 +0.40 −0.43 | 1.391 +0.018 −0.016 | 513 +13 −14 | ok, 275 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 275 times over 3.9 yr; T0 2455715.920024 ± 0.000189, P 3.83308825 ± 1.6e-6 d; χ²ᵣ 1.136, scatter 7.792 min (median error 5.01 min). No flag.

No period stands out in the O − C.

Period change (not significant): -198.8 ± 289 ms/yr (ΔBIC 5.079).

![O − C of Kepler-1313 b](figures/Kepler-1313_b_oc.svg)

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 842.2 m/s, mass < 6.126 M Jup (95%), e held.

![Kepler-1313 b folded, Kepler](figures/Kepler-1313_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1313 b subtracted; 146,785 points over 1168.55 d, white noise 2120 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.84509 d | 4444 | 3.05 | 12.81 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 78.47336 d | 3421 | 3.9 | 12.4 | 3 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 5, -6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.1σ (214 and 4656 ppm): an eclipsing binary at 156.9467 d?) |
| 66.41222 d | 2902 | 4.63 | 12.05 | 3 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 5, -6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (2154 and 4410 ppm): an eclipsing binary at 132.8244 d?) |
| 95.96799 d | 3401 | 5.03 | 11.78 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 52.33187 d | 3037 | 3.9 | 11.67 | 3 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 7, -6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (2338 and 4737 ppm): an eclipsing binary at 104.6637 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1313 b subtracted; 413,272 points over 1437.39 d, white noise 69.17 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Listed: 6.147272 d (145.9 ppm, SNR 14.4, 204 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.6637 d | 547.2 | 8.32 | 16.27 | 38 | residue (inconsistent depths: χ²/dof 10.9; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (441 and 661 ppm): an eclipsing binary at 61.3274 d?; secondary eclipse at phase 0.624, 63% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 15.33851 d | 351.8 | 7.58 | 14.57 | 79 | residue (inconsistent depths: χ²/dof 7.3; odd/even transits offset by 190.5 min (6.6σ): an eccentric eclipsing binary at 30.6770 d?; secondary eclipse at phase 0.724, 64% of the transit's depth (SNR 9.6): a companion that bright is a star (eclipsing binary)) |
| 6.147272 d | 145.9 | 17.6 | 14.4 | 204 | threshold (inconsistent depths: χ²/dof 2.1) |
| 3.073676 d | 101 | 17.5 | 13.96 | 411 | alias (inconsistent depths: χ²/dof 2.4; odd/even depths differ by 5.9σ; odd/even depths differ by 5.5σ (66 and 146 ppm): an eclipsing binary at 6.1474 d?; odd/even transits offset by -331.4 min (4.4σ): an eccentric eclipsing binary at 6.1474 d?) |
| 61.32916 d | 651.5 | 8.59 | 13.81 | 19 | residue (inconsistent depths: χ²/dof 11.1; secondary eclipse at phase 0.812, 65% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

