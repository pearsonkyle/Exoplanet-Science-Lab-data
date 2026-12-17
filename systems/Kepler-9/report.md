# Kepler-9

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120571842 | 7 | 2 min, 10 min | 67,524 | 2458683 to 2460533 |
| Kepler | kplr003323887 | 37 | 29 min, 59 s | 1,289,829 | 2454965 to 2456424 |

## Kepler-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | 44 | 1.05 | 0.07802 +0.00042 −0.00040 | 88.91 +0.05 −0.05 | 0.592 +0.018 −0.020 | 31.22 +0.49 −0.47 | 4.249 +0.014 −0.014 | 6087 +66 −63 | ok, not converged, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (2 passes).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 44 times over 3.6 yr; T0 2455612.685276 ± 0.040400, P 19.24963751 ± 2.1e-3 d; χ²ᵣ 140800, scatter 391.1 min (median error 1.05 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1294.5 d, half-amplitude 514.8 ± 0.228 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.07e-25 (near the sampling: an alias is possible).

![O − C of Kepler-9 b](figures/Kepler-9_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-9 b folded, Kepler](figures/Kepler-9_b_kepler_fold.svg)

## Kepler-9 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | part by part | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2121948.91263 ± null, P 140640.6609269 ± 2.44e-9 d, 72.4 ppm in the fold.

Kepler fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-9 c folded, Kepler](figures/Kepler-9_c_kepler_fold.svg)

## Kepler-9 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 115 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 792 | folded (SNR 38.9) | — | 0.01435 +0.00057 −0.00057 | 88.09 +1.34 −1.68 | 0.197 +0.171 −0.139 | 5.90 +0.21 −0.22 | 2.037 +0.095 −0.091 | 206 +17 −16 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 835 transits folded at one period: T0 2455692.09713 ± 0.00171, P 1.5929626 ± 0.00000648 d, 204 ppm in the fold.

Kepler fit: 87 of 519 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-9 d folded, Kepler](figures/Kepler-9_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-9 b, Kepler-9 c, Kepler-9 d subtracted; 67,173 points over 1849.78 d, white noise 20020 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.9955 d | 47420 | 2.79 | 11.95 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 73.5964 d | 47410 | 2.79 | 11.94 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 90.38087 d | 41350 | 2.79 | 11.83 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 7, -4.2σ; another planet's transit or a gap's edge?)) |
| 72.30469 d | 41350 | 2.79 | 11.83 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 9, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.0σ (13424 and 49202 ppm): an eclipsing binary at 144.6094 d?) |
| 68.02739 d | 46400 | 3.6 | 11.56 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-9 b, Kepler-9 c, Kepler-9 d subtracted; 1,205,492 points over 1456.32 d, white noise 960.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.5. Listed: 39.07164 d (2420 ppm, SNR 134.8, 34 transits); 38.83182 d (1057 ppm, SNR 83.33, 32 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.07164 d | 2420 | 3.91 | 134.8 | 34 | threshold (inconsistent depths: χ²/dof 737.4; odd/even depths differ by 11.2σ; odd/even depths differ by 11.3σ (2617 and 2211 ppm): an eclipsing binary at 78.1433 d?; secondary eclipse at phase 0.010, 322 ppm (SNR 18.1): the planet's dayside, or an eclipsing binary) |
| 78.1394 d | 2588 | 4.02 | 105 | 17 | alias (inconsistent depths: χ²/dof 771.4; odd/even depths differ by 18.3σ; odd/even depths differ by 18.7σ (3135 and 2203 ppm): an eclipsing binary at 156.2788 d?; odd/even transits offset by 8.5 min (6.1σ): an eccentric eclipsing binary at 156.2788 d?; secondary eclipse at phase 0.500, 83% of the transit's depth (SNR 84.0): a companion that bright is a star (eclipsing binary)) |
| 19.53621 d | 1245 | 4 | 97.06 | 65 | residue (inconsistent depths: χ²/dof 511.0; odd/even depths differ by 92.0σ; odd/even depths differ by 92.0σ (12 and 2377 ppm): an eclipsing binary at 39.0724 d?) |
| 38.83182 d | 1057 | 8.47 | 83.33 | 32 | threshold (inconsistent depths: χ²/dof 371.8; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1004 and 1111 ppm): an eclipsing binary at 77.6636 d?) |
| 13.02359 d | 856.6 | 4.06 | 80.12 | 91 | alias (inconsistent depths: χ²/dof 402.7; odd/even depths differ by 11.7σ; odd/even depths differ by 11.5σ (986 and 740 ppm): an eclipsing binary at 26.0472 d?; secondary eclipse at phase 0.028, 130 ppm (SNR 12.4): the planet's dayside, or an eclipsing binary) |

![Periodogram, Kepler](figures/residual_kepler.svg)

