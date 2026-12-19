# Kepler-63

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299158887 | 12 | 2 min, 30 min | 183,321 | 2458683 to 2460559 |
| Kepler | kplr011554435 | 46 | 29 min, 59 s | 1,827,678 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 5.424 d in 11 of 12 sectors; 5-95 % range 11.98 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **5.424 d** (TESS).

## Kepler-63 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | 31 | 2.94 | 0.05866 +0.00053 −0.00051 | 89.68 +0.21 −0.28 | 0.053 +0.046 −0.035 | 17.45 +0.12 −0.13 | 2.691 +0.020 −0.019 | 3441 +62 −60 | ok, 31 windows |
| Kepler | 136 | 136 | 1.5 | — | — | — | — | — | — | no posterior, 136 windows |

Kepler fit: Short cadence binned to 300 s in 135 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 167 times over 15.3 yr; T0 2455727.838620 ± 0.000087, P 9.43415371 ± 1.1e-6 d; χ²ᵣ 2.656, scatter 4.155 min (median error 1.91 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 30.39 ± 34.8 ms/yr (ΔBIC 3.095).

![O − C of Kepler-63 b](figures/Kepler-63_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 608.9 m/s, mass < 5.245 M Jup (95%), e held. The catalogue: K 40 m/s, 0.378 M Jup, e 0.45.

**Long baseline:** 167 times over 15.34 yr (Kepler 136, TESS 31): dP/dt 30.39 ± 34.8 ms/yr (ΔBIC 4.357). No flag.

![All published times of Kepler-63 b](figures/Kepler-63_b_baseline.svg)

![Kepler-63 b folded, TESS](figures/Kepler-63_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-63 b subtracted; 182,459 points over 1875.85 d, white noise 1862 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.83957 d | 2570 | 3.86 | 11.93 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 95.44173 d | 1867 | 4.2 | 10.64 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.2σ (2271 and 526 ppm): an eclipsing binary at 190.8835 d?) |
| 78.62329 d | 2136 | 6.38 | 10.51 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 97.05519 d | 2546 | 5.88 | 10.41 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 82.12613 d | 2676 | 6.38 | 10.15 | 2 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-63 b subtracted; 1,821,537 points over 1470.43 d, white noise 266.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.399861 d | 152 | 17.5 | 19.24 | 238 | threshold (inconsistent depths: χ²/dof 1.7) |
| 37.72702 d | 609.6 | 6.27 | 18.84 | 32 | residue (inconsistent depths: χ²/dof 10.8; odd/even depths differ by 4.5σ; odd/even depths differ by 4.3σ (776 and 494 ppm): an eclipsing binary at 75.4540 d?; odd/even transits offset by 72.2 min (3.3σ): an eccentric eclipsing binary at 75.4540 d?; secondary eclipse at phase 0.243, 59% of the transit's depth (SNR 11.3): a companion that bright is a star (eclipsing binary)) |
| 75.45135 d | 710.1 | 7.9 | 14.9 | 15 | residue (inconsistent depths: χ²/dof 7.1; secondary eclipse at phase 0.499, 66% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 10.7974 d | 179.9 | 8.27 | 11.15 | 118 | unstable (secondary eclipse at phase 0.505, 96% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |
| 12.57941 d | 197.2 | 4.35 | 10.7 | 101 | residue (inconsistent depths: χ²/dof 9.6; secondary eclipse at phase 0.756, 81% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-63 b subtracted; 2,004,787 points over 5605.67 d, white noise 274.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Listed: 5.520858 d (112 ppm, SNR 10.95, 279 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.73275 d | 575.1 | 6.27 | 21.3 | 41 | residue (inconsistent depths: χ²/dof 22.0; odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (716 and 457 ppm): an eclipsing binary at 75.4655 d?; secondary eclipse at phase 0.241, 71% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 5.39867 d | 186.7 | 4.91 | 18.56 | 286 | variability (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.891, 69% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 75.46183 d | 665.2 | 7.9 | 17.01 | 20 | residue (inconsistent depths: χ²/dof 15.8; odd/even transits offset by 82.6 min (3.4σ): an eccentric eclipsing binary at 150.9237 d?; secondary eclipse at phase 0.499, 63% of the transit's depth (SNR 11.7): a companion that bright is a star (eclipsing binary)) |
| 10.79717 d | 185.9 | 6.18 | 13.32 | 145 | unstable (inconsistent depths: χ²/dof 1.9; odd/even transits offset by 159.0 min (3.7σ): an eccentric eclipsing binary at 21.5943 d?; secondary eclipse at phase 0.497, 96% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 12.57955 d | 196.5 | 4.35 | 12.8 | 124 | residue (inconsistent depths: χ²/dof 11.0; secondary eclipse at phase 0.756, 82% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

