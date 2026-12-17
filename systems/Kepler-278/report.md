# Kepler-278

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122225232 | 9 | 30 min, 2 min | 146,360 | 2458683 to 2460533 |
| Kepler | kplr003640905 | 33 | 29 min, 59 s | 1,076,899 | 2454965 to 2456424 |

## Kepler-278 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.32) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 33 | 24.5 | 0.01285 +0.00026 −0.00029 | 85.73 +0.87 −0.73 | 0.469 +0.061 −0.082 | 15.26 +0.59 −0.56 | 7.822 +0.105 −0.101 | 165 +7 −7 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.32; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**All missions on one line:** 33 times over 3.9 yr; T0 2455996.955015 ± 0.004720, P 30.15866695 ± 4.7e-4 d; χ²ᵣ 8.805, scatter 65.28 min (median error 24.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 35140 ± 70100 ms/yr (ΔBIC 1.285).

![O − C of Kepler-278 b](figures/Kepler-278_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-278 b folded, Kepler](figures/Kepler-278_b_kepler_fold.svg)

## Kepler-278 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.64) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | folded (SNR 11.6) | — | 0.01106 +0.00055 −0.00053 | 87.86 +0.13 −0.12 | 0.809 +0.020 −0.026 | 21.63 +0.85 −0.73 | 10.954 +0.451 −0.391 | 122 +12 −11 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455700.42850 ± 0.00982, P 51.0758118 ± 0.00119 d, 93.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-278 c folded, Kepler](figures/Kepler-278_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-278 b, Kepler-278 c subtracted; 145,745 points over 1849.77 d, white noise 1957 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.02298 d | 18670 | 4.26 | 33.35 | 1 | threshold (1 transit with data; odd/even depths differ by 22.3σ (1853 and 18825 ppm): an eclipsing binary at 192.0460 d?; odd/even transits offset by -147.7 min (17.6σ): an eccentric eclipsing binary at 192.0460 d?) |
| 75.46658 d | 18960 | 4.25 | 33.34 | 1 | alias (1 transit with data) |
| 76.57172 d | 20170 | 3.7 | 28.52 | 1 | residue (1 transit with data) |
| 83.82165 d | 10270 | 10.1 | 27.49 | 1 |  (1 transit with data; odd/even depths differ by 19.6σ (893 and 10279 ppm): an eclipsing binary at 167.6433 d?) |
| 93.70356 d | 3631 | 4.01 | 16.94 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 26.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.0σ; odd/even depths differ by 29.1σ (1082 and 19043 ppm): an eclipsing binary at 187.4071 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-278 b, Kepler-278 c subtracted; 1,072,599 points over 1459.46 d, white noise 262.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.74977 d | 82.95 | 6.05 | 6.64 | 18 | candidate |
| 22.05885 d | 61.85 | 2.89 | 6.223 | 58 | candidate |
| 7.353487 d | 34.02 | 2.91 | 5.826 | 173 | alias |
| 2.277507 d | 21.87 | 2.12 | 5.819 | 560 | candidate |
| 1.037372 d | 8.069 | 6.42 | 5.624 | 1244 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

