# Kepler-101

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48304653 | 12 | 30 min, 10 min, 3 min, 2 min | 90,575 | 2458683 to 2460559 |
| Kepler | kplr010905239 | 22 | 29 min, 59 s | 473,242 | 2454965 to 2456424 |

## Kepler-101 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 84 | folded (SNR 7.66) | — | 0.02871 +0.00268 −0.00264 | 85.50 +2.57 −2.23 | 0.537 +0.183 −0.296 | 6.74 +0.78 −0.81 | 3.458 +0.355 −0.372 | 824 +161 −145 | ok, 83 windows |
| Kepler | 344 | 343 | 3.68 | 0.03318 +0.00000 −0.00000 | 86.63 +0.00 −0.00 | 0.438 +0.000 −0.000 | 7.00 +0.00 −0.00 | 3.818 +0.000 −0.000 | 1101 +0 −0 | ok, not converged, 172 windows |

TESS: too shallow to time transit by transit; all 97 transits folded at one period: T0 2459621.63248 ± 0.00553, P 3.4877262 ± 0.0000356 d, 822 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 84 windows (the model integrates over the longer exposure).

Kepler fit: 172 of 343 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 343 times over 4.0 yr; T0 2455638.691210 ± 0.000135, P 3.48768756 ± 1.2e-6 d; χ²ᵣ 1.147, scatter 3.967 min (median error 3.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): -194.9 ± 206 ms/yr (ΔBIC 4.812).

![O − C of Kepler-101 b](figures/Kepler-101_b_oc.svg)

![Kepler-101 b folded, TESS](figures/Kepler-101_b_tess_fold.svg)

![Kepler-101 b folded, Kepler](figures/Kepler-101_b_kepler_fold.svg)

## Kepler-101 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |
| Kepler | 198 | folded (SNR 11.3) | — | 0.00683 +0.00060 −0.00059 | 86.89 +1.78 −1.56 | 0.529 +0.191 −0.289 | 9.71 +1.20 −1.13 | 4.003 +0.424 −0.470 | 47 +9 −8 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455695.08408 ± 0.00384, P 6.0297412 ± 0.0000549 d, 51.5 ppm in the fold.

Kepler fit: 99 of 197 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-101 c folded, Kepler](figures/Kepler-101_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-101 b, Kepler-101 c subtracted; 90,081 points over 1875.84 d, white noise 4371 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.9. Listed: 86.72057 d (16150 ppm, SNR 22.03, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.72057 d | 16150 | 4.49 | 22.03 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 18, 18.3σ; another planet's transit or a gap's edge?)) |
| 79.59732 d | 11850 | 4.84 | 19.07 | 3 | threshold (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 316.6; odd/even depths differ by 14.3σ; odd/even depths differ by 13.3σ (379 and 18117 ppm): an eclipsing binary at 159.1946 d?) |
| 58.44943 d | 9163 | 3.51 | 15.99 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 28, 23.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.1σ (1792 and 12108 ppm): an eclipsing binary at 116.8989 d?) |
| 67.08355 d | 7212 | 4.14 | 15.68 | 4 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 24, 25.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.1σ; odd/even depths differ by 11.4σ (2383 and 12900 ppm): an eclipsing binary at 134.1671 d?) |
| 63.36888 d | 9141 | 3.51 | 15.48 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 25, 24.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 7.2σ (11367 and 351 ppm): an eclipsing binary at 126.7378 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-101 b, Kepler-101 c subtracted; 472,081 points over 1459.45 d, white noise 174.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Listed: 0.7953615 d (9.95 ppm, SNR 10.51, 1534 transits); 0.7050674 d (16.68 ppm, SNR 8.932, 1696 transits); 30.14885 d (58.8 ppm, SNR 7.278, 39 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.487733 d | 41.74 | 6.42 | 15.25 | 344 | residue (inconsistent depths: χ²/dof 2.2) |
| 1.743903 d | 24.85 | 6.42 | 12.79 | 689 | residue (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 8.8σ; odd/even depths differ by 8.7σ (8 and 42 ppm): an eclipsing binary at 3.4878 d?) |
| 1.162615 d | 19.3 | 7.01 | 12.73 | 1035 | residue (inconsistent depths: χ²/dof 1.5) |
| 6.975536 d | 43.5 | 6.85 | 11.58 | 171 | residue (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.498, 86% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 0.5812717 d | 9.176 | 11.2 | 10.84 | 2093 | alias (inconsistent depths: χ²/dof 1.2; odd/even depths differ by 6.1σ; odd/even depths differ by 5.8σ (14 and 5 ppm): an eclipsing binary at 1.1625 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

