# Kepler-582

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005812960 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-582 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 76 | 74 | 7.84 | 0.03718 +0.00086 −0.00080 | 89.43 +0.25 −0.20 | 0.379 +0.103 −0.155 | 37.83 +1.73 −1.92 | 3.606 +0.058 −0.054 | 1382 +65 −59 | ok, 74 windows |

**All missions on one line:** 74 times over 3.9 yr; T0 2455579.760642 ± 0.000901, P 18.49235674 ± 4.3e-5 d; χ²ᵣ 2.097, scatter 17.24 min (median error 7.84 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9118 ± 7580 ms/yr (ΔBIC 1.274).

![O − C of Kepler-582 b](figures/Kepler-582_b_oc.svg)

**Velocities:** no velocities.

![Kepler-582 b folded, Kepler](figures/Kepler-582_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-582 b subtracted; 64,530 points over 1459.45 d, white noise 349.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.96798 d | 202.5 | 8.87 | 12.59 | 37 | residue (inconsistent depths: χ²/dof 10.4) |
| 18.50052 d | 142.5 | 7.04 | 11.18 | 76 | residue (inconsistent depths: χ²/dof 12.8; odd/even transits offset by 171.5 min (3.2σ): an eccentric eclipsing binary at 37.0010 d?) |
| 83.24172 d | 227.3 | 9.09 | 9.834 | 17 | residue (inconsistent depths: χ²/dof 13.7; odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (372 and 66 ppm): an eclipsing binary at 166.4834 d?; secondary eclipse at phase 0.889, 78% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 55.5 d | 242.2 | 5.81 | 9.656 | 24 | residue (inconsistent depths: χ²/dof 10.1) |
| 74.1988 d | 180.2 | 13.3 | 9.518 | 18 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 22.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

