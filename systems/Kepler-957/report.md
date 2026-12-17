# Kepler-957

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267748934 | 3 | 2 min | 46,593 | 2460480 to 2460559 |
| Kepler | kplr011187436 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-957 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.99) | — | — | — | — | — | — | — | not run |
| Kepler | 230 | 201 | 3.19 | 0.16361 +0.04810 −0.04791 | 86.52 +0.37 −0.32 | 1.040 +0.057 −0.068 | 17.16 +0.83 −0.60 | 1.385 +0.027 −0.026 | 26767 +18054 −13381 | ok, 201 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.99; 7.1 and above the same search at other phases are needed).

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 201 times over 4.0 yr; T0 2455658.101824 ± 0.000180, P 5.90741009 ± 2.5e-6 d; χ²ᵣ 1.585, scatter 4.318 min (median error 3.19 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 23.555 d, half-amplitude 2.29 ± 0.291 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.09e-7.

![O − C of Kepler-957 b](figures/Kepler-957_b_oc.svg)

**Velocities:** velocity search incomplete.

![Kepler-957 b folded, Kepler](figures/Kepler-957_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-957 b subtracted; 46,328 points over 79.3182 d, white noise 28360 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.96267 d | 28420 | 0.527 | 6.231 | 4 | candidate (single event: one transit carries 67% of the SNR²) |
| 8.540192 d | 17840 | 0.746 | 5.785 | 7 | candidate (single event: one transit carries 66% of the SNR²) |
| 32.00011 d | 29410 | 0.69 | 5.53 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 3.151219 d | 10030 | 0.665 | 5.511 | 20 | candidate (single event: one transit carries 51% of the SNR²) |
| 4.270719 d | 11690 | 0.644 | 4.997 | 13 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-957 b subtracted; 64,374 points over 1459.45 d, white noise 526.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Listed: 4.560934 d (568.3 ppm, SNR 18.63, 300 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.560934 d | 568.3 | 18.4 | 18.63 | 300 | threshold (inconsistent depths: χ²/dof 1.5; odd/even transits offset by 193.5 min (3.6σ): an eccentric eclipsing binary at 9.1219 d?) |
| 9.123486 d | 529.3 | 18.5 | 12.39 | 150 | alias (inconsistent depths: χ²/dof 1.9; secondary eclipse at phase 0.493, 111% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 2.279331 d | 293.6 | 14.6 | 12.22 | 604 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 10.8σ; odd/even depths differ by 10.8σ (39 and 560 ppm): an eclipsing binary at 4.5587 d?) |
| 13.67843 d | 641 | 15.9 | 11.15 | 98 | alias (one transit deviates (epoch 9, 4.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.669, 89% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 41.3504 d | 1563 | 4.95 | 11.06 | 33 | residue (inconsistent depths: χ²/dof 13.7; secondary eclipse at phase 0.430, 81% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

