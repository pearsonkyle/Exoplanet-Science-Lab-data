# Kepler-576

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139036554 | 8 | 2 min | 146,010 | 2459391 to 2460559 |
| Kepler | kplr003559935 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-576 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | 34 | 12.7 | 0.02790 +0.00038 −0.00038 | 89.92 +0.05 −0.09 | 0.050 +0.054 −0.034 | 36.65 +0.50 −0.49 | 6.389 +0.087 −0.080 | 779 +21 −21 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 3.9 yr; T0 2455655.845090 ± 0.001690, P 29.91122826 ± 1.2e-4 d; χ²ᵣ 1.345, scatter 15.74 min (median error 12.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13080 ± 19400 ms/yr (ΔBIC 2.917).

![O − C of Kepler-576 b](figures/Kepler-576_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-576 b folded, Kepler](figures/Kepler-576_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-576 b subtracted; 145,414 points over 1168.55 d, white noise 20190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.51038 d | 121100 | 6.1 | 48.35 | 3 | residue (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 118.1; odd/even depths differ by 15.4σ; odd/even depths differ by 42.1σ (5691 and 136160 ppm): an eclipsing binary at 173.0208 d?) |
| 88.60769 d | 38660 | 9.25 | 33.77 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 39.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 46.6σ; odd/even depths differ by 47.3σ (4195 and 124410 ppm): an eclipsing binary at 177.2154 d?) |
| 74.91673 d | 35300 | 10.1 | 32.22 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 40.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.2σ; odd/even depths differ by 49.1σ (1437 and 123722 ppm): an eclipsing binary at 149.8335 d?) |
| 59.20087 d | 38270 | 8.51 | 31.9 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 40.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.9σ; odd/even depths differ by 48.7σ (3156 and 126298 ppm): an eclipsing binary at 118.4017 d?) |
| 73.84181 d | 34040 | 9.25 | 31.8 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 41.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.0σ; odd/even depths differ by 48.7σ (3725 and 124410 ppm): an eclipsing binary at 147.6836 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-576 b subtracted; 51,652 points over 1459.45 d, white noise 301.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6092883 d | 87.59 | 0.893 | 13.22 | 0 | threshold (0 transits with data) |
| 0.9139304 d | 93.36 | 0.808 | 10.94 | 0 | threshold (0 transits with data) |
| 0.7616139 d | 88.62 | 0.749 | 10.92 | 0 | threshold (0 transits with data) |
| 1.218586 d | 106.7 | 0.629 | 9.579 | 0 | alias (0 transits with data) |
| 1.523234 d | 100.4 | 0.881 | 9.531 | 0 | alias (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
