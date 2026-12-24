# Kepler-1640

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377915723 | 4 | 2 min | 72,604 | 2460313 to 2460559 |
| Kepler | kplr005629353 | 2 | 29 min | 7,901 | 2456207 to 2456391 |

## Kepler-1640 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 20 | 14.4 | 0.03343 +0.00316 −0.00196 | 86.85 +1.90 −2.33 | 0.644 +0.185 −0.326 | 11.69 +2.77 −3.05 | 4.029 +0.205 −0.157 | 1118 +221 −127 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 0.5 yr; T0 2456298.121308 ± 0.005630, P 7.58427025 ± 7.0e-4 d; χ²ᵣ 8.037, scatter 52.84 min (median error 14.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 27590 ± 918000 ms/yr (ΔBIC 2.988).

![O − C of Kepler-1640 b](figures/Kepler-1640_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1640 b folded, Kepler](figures/Kepler-1640_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1640 b subtracted; 72,267 points over 246.345 d, white noise 29550 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.72407 d | 7040 | 6.23 | 5.985 | 5 | candidate (single event: one transit carries 61% of the SNR²) |
| 2.264384 d | 2172 | 6.24 | 5.658 | 47 | candidate |
| 4.760448 d | 4374 | 3.11 | 5.43 | 23 | candidate |
| 1.586992 d | 5215 | 0.713 | 5.302 | 63 | candidate |
| 4.529774 d | 10060 | 0.531 | 5.277 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1640 b subtracted; 7,856 points over 184.409 d, white noise 276 ppm; periods 0.5 to 92.204 d; the periodogram's noise floor is SNR 3.47. Listed: 33.3461 d (3122 ppm, SNR 16.73, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.13825 d | 6513 | 4.26 | 18.22 | 1 | threshold (1 transit with data) |
| 33.3461 d | 3122 | 5.4 | 16.73 | 4 | threshold (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 60.8; odd/even depths differ by 9.9σ; odd/even depths differ by 10.0σ (6094 and 1970 ppm): an eclipsing binary at 66.6922 d?) |
| 53.7495 d | 2119 | 5.45 | 12.08 | 4 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 7.9σ (3516 and 764 ppm): an eclipsing binary at 107.4990 d?) |
| 16.67561 d | 1329 | 5.4 | 11.08 | 9 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 43.2; odd/even depths differ by 12.8σ; odd/even depths differ by 12.7σ (92 and 3169 ppm): an eclipsing binary at 33.3512 d?) |
| 11.11761 d | 1005 | 4.84 | 9.716 | 12 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 37.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)
