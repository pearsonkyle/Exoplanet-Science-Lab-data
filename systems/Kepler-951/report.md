# Kepler-951

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121395761 | 6 | 2 min | 106,619 | 2459391 to 2460533 |
| Kepler | kplr002975770 | 8 | 29 min | 31,497 | 2455093 to 2456391 |

## Kepler-951 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 2.08 | 0.06949 +0.00125 −0.00111 | 89.79 +0.11 −0.08 | 0.342 +0.105 −0.166 | 93.21 +4.22 −4.34 | 5.940 +0.058 −0.054 | 4828 +175 −153 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.5 yr; T0 2455668.420182 ± 0.000971, P 71.52537398 ± 1.6e-4 d; χ²ᵣ 4.079, scatter 3.968 min (median error 2.08 min). Flags: excess scatter.

Period change (not significant): 8278 ± 26900 ms/yr (ΔBIC 1.692).

![O − C of Kepler-951 b](figures/Kepler-951_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-951 b folded, Kepler](figures/Kepler-951_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-951 b subtracted; 106,146 points over 1142.48 d, white noise 19250 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.05527 d | 9431 | 2.78 | 6.608 | 3 | residue |
| 67.10975 d | 12320 | 2.35 | 6.429 | 2 | unstable (single event: one transit carries 59% of the SNR²) |
| 58.91655 d | 13470 | 2.16 | 6.332 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 55.97072 d | 13340 | 2.16 | 6.283 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 44.81066 d | 11750 | 1.67 | 6.264 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-951 b subtracted; 31,347 points over 1297.67 d, white noise 282.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.27514 d | 764.5 | 1.93 | 12.68 | 7 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 70.1; odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (1218 and 433 ppm): an eclipsing binary at 194.5503 d?) |
| 93.88745 d | 784.8 | 1.93 | 12.15 | 7 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 70.6; odd/even depths differ by 8.0σ; odd/even depths differ by 7.6σ (180 and 1181 ppm): an eclipsing binary at 187.7749 d?) |
| 65.88541 d | 750.9 | 1.26 | 10.95 | 5 | unstable (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.9σ; odd/even depths differ by 8.5σ (1301 and 152 ppm): an eclipsing binary at 131.7708 d?) |
| 63.66121 d | 952.1 | 0.792 | 10.93 | 0 |  (0 transits with data) |
| 90.79077 d | 738.6 | 1.36 | 10.82 | 7 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 45.8; odd/even depths differ by 4.8σ; odd/even depths differ by 6.8σ (268 and 1193 ppm): an eclipsing binary at 181.5815 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

