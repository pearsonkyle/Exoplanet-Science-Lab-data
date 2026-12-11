# HAT-P-11

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28230919 | 11 | 2 min | 200,822 | 2458683 to 2460584 |
| Kepler | kplr010748390 | 37 | 59 s | 1,484,042 | 2454954 to 2456424 |

## HAT-P-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | 59 | 0.561 | 0.05987 +0.00000 −0.00000 | 89.94 +0.00 −0.00 | 0.012 +0.000 −0.000 | 14.93 +0.00 −0.00 | 2.297 +0.000 −0.000 | 3584 +0 −0 | ok, not converged, 59 windows |
| Kepler | 205 | 205 | 0.305 | 0.05871 +0.00000 −0.00000 | 89.84 +0.00 −0.00 | 0.036 +0.000 −0.000 | 15.32 +0.00 −0.00 | 2.235 +0.000 −0.000 | 3446 +0 −0 | ok, not converged, 205 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

Kepler fit: Short cadence binned to 300 s in 205 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 264 times over 15.4 yr; T0 2455906.046940 ± 0.000013, P 4.88780230 ± 5.9e-8 d; χ²ᵣ 1.181, scatter 0.7054 min (median error 0.354 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.64 ± 2.19 ms/yr (ΔBIC 4.914).

![O − C of HAT-P-11 b](figures/HAT-P-11_b_oc.svg)

![HAT-P-11 b folded, TESS](figures/HAT-P-11_b_tess_fold.svg)

![HAT-P-11 b folded, Kepler](figures/HAT-P-11_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-11 b subtracted; 199,999 points over 1900.98 d, white noise 551.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.00248 d | 391.3 | 2.66 | 10.38 | 4 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 28.9) |
| 97.87909 d | 561.8 | 2.92 | 10.1 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (228 and 1113 ppm): an eclipsing binary at 195.7582 d?) |
| 86.14626 d | 383.7 | 2.48 | 9.776 | 4 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 34.7; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (214 and 641 ppm): an eclipsing binary at 172.2925 d?) |
| 95.21372 d | 367.5 | 2.46 | 9.286 | 4 | candidate (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 32.3; odd/even depths differ by 8.3σ; odd/even depths differ by 8.4σ (228 and 1145 ppm): an eclipsing binary at 190.4274 d?) |
| 57.15566 d | 665.7 | 1.35 | 9.17 | 4 | candidate (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** HAT-P-11 b subtracted; 1,477,779 points over 1470.44 d, white noise 89.84 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.27827 d | 242.2 | 2.86 | 21.23 | 11 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 115.2; odd/even depths differ by 5.9σ; odd/even depths differ by 5.5σ (166 and 296 ppm): an eclipsing binary at 168.5565 d?; odd/even transits offset by -34.4 min (3.2σ): an eccentric eclipsing binary at 168.5565 d?; secondary eclipse at phase 0.377, 59% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |
| 48.15925 d | 182.9 | 2 | 19.51 | 22 | candidate (inconsistent depths: χ²/dof 83.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (142 and 228 ppm): an eclipsing binary at 96.3185 d?) |
| 73.31194 d | 211.2 | 2.73 | 19.4 | 12 | residue (inconsistent depths: χ²/dof 91.6; odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (169 and 256 ppm): an eclipsing binary at 146.6239 d?; secondary eclipse at phase 0.269, 50% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 42.13896 d | 161.4 | 2.27 | 18.66 | 23 | alias (inconsistent depths: χ²/dof 71.9; odd/even depths differ by 11.7σ; odd/even depths differ by 11.7σ (269 and 67 ppm): an eclipsing binary at 84.2779 d?; secondary eclipse at phase 0.754, 53% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 37.45446 d | 177.1 | 0.804 | 16.25 | 28 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 52.0; secondary eclipse at phase 0.284, 80% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

