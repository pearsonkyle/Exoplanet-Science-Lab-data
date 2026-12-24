# Kepler-1931

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159571280 | 10 | 30 min, 10 min, 2 min | 90,335 | 2458683 to 2460559 |
| Kepler | kplr007679812 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1931 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.54) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 32 | 19 | 0.01634 +0.00001 −0.00007 | 90.00 +0.00 −0.06 | 0.002 +0.029 −0.000 | 25.12 +0.01 −0.01 | 11.927 +0.000 −0.008 | 267 +0 −2 | ok, not converged, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.54; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

Kepler fit: per sits at the edge of its prior.

**All missions on one line:** 32 times over 3.7 yr; T0 2455772.382111 ± 0.003730, P 38.57608411 ± 4.1e-4 d; χ²ᵣ 2.862, scatter 72.41 min (median error 19 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -27500 ± 79100 ms/yr (ΔBIC 3.12).

![O − C of Kepler-1931 b](figures/Kepler-1931_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1931 b folded, Kepler](figures/Kepler-1931_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1931 b subtracted; 87,657 points over 1875.84 d, white noise 2860 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.56. Listed: 86.1211 d (9978 ppm, SNR 9.965, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.1211 d | 9978 | 0.721 | 9.965 | 2 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 8, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ) |
| 72.94782 d | 3271 | 7.92 | 7.645 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 66.02746 d | 1944 | 5.61 | 7.296 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 75.69224 d | 3824 | 4.09 | 6.918 | 4 | candidate |
| 98.01242 d | 3965 | 3.95 | 6.847 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1931 b subtracted; 64,318 points over 1459.45 d, white noise 92.19 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.41248 d | 237.7 | 1.46 | 21.7 | 31 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 213.2; odd/even depths differ by 3.1σ (301 and 230 ppm): an eclipsing binary at 88.8250 d?; odd/even transits offset by 16.6 min (16.8σ): an eccentric eclipsing binary at 88.8250 d?) |
| 44.87113 d | 265.5 | 1.21 | 21.35 | 17 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 332.1; odd/even depths differ by 3.1σ (312 and 235 ppm): an eclipsing binary at 89.7423 d?) |
| 67.07074 d | 188 | 3.65 | 20.4 | 19 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 226.9) |
| 22.20369 d | 127.9 | 1.74 | 17.33 | 56 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 122.3; odd/even depths differ by 6.8σ; odd/even depths differ by 5.9σ (178 and 91 ppm): an eclipsing binary at 44.4074 d?; odd/even transits offset by 24.8 min (6.3σ): an eccentric eclipsing binary at 44.4074 d?) |
| 22.43374 d | 138.3 | 1.26 | 15.89 | 33 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 178.5; odd/even depths differ by 18.4σ; odd/even depths differ by 12.6σ (256 and 36 ppm): an eclipsing binary at 44.8675 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
