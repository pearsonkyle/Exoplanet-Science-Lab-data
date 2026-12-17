# Kepler-466

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27644083 | 11 | 30 min, 10 min, 3 min, 2 min | 94,738 | 2458683 to 2460559 |
| Kepler | kplr010984090 | 25 | 29 min, 59 s | 594,717 | 2454954 to 2456424 |

## Kepler-466 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.82) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | 26 | 4.17 | 0.02564 +0.00043 −0.00054 | 89.45 +0.19 −0.15 | 0.520 +0.092 −0.153 | 54.25 +4.57 −3.93 | 6.365 +0.048 −0.046 | 657 +22 −27 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.82; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 8 windows (the model integrates over the longer exposure).

**All missions on one line:** 26 times over 3.9 yr; T0 2455631.132489 ± 0.000533, P 51.07923023 ± 6.3e-5 d; χ²ᵣ 0.8647, scatter 3.797 min (median error 4.17 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9847 ± 11700 ms/yr (ΔBIC 2.545).

![O − C of Kepler-466 b](figures/Kepler-466_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-466 b folded, Kepler](figures/Kepler-466_b_kepler_fold.svg)

## Kepler-466 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 71 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 326 | folded (SNR 43.5) | — | 0.01018 +0.00029 −0.00028 | 87.77 +1.25 −0.93 | 0.386 +0.130 −0.205 | 9.99 +0.62 −0.64 | 2.646 +0.058 −0.042 | 104 +6 −6 | ok, 154 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 352 transits folded at one period: T0 2455690.28167 ± 0.00227, P 3.7092162 ± 0.0000199 d, 113 ppm in the fold.

Kepler fit: 154 of 308 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-466 c folded, Kepler](figures/Kepler-466_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-466 b, Kepler-466 c subtracted; 94,210 points over 1875.84 d, white noise 3372 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.53348 d | 17470 | 0.316 | 13.57 | 0 |  (0 transits with data) |
| 40.09864 d | 10280 | 0.323 | 10.96 | 1 |  (1 transit with data) |
| 93.27188 d | 6129 | 3.77 | 10.25 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 40.55074 d | 6218 | 0.394 | 9.613 | 3 | threshold (odd/even depths differ by 6.9σ (11852 and 2799 ppm): an eclipsing binary at 81.1015 d?) |
| 28.53381 d | 5191 | 0.606 | 8.581 | 4 | threshold (one transit deviates (epoch 38, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (7196 and 3189 ppm): an eclipsing binary at 57.0676 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-466 b, Kepler-466 c subtracted; 593,167 points over 1470.42 d, white noise 97.11 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.56207 d | 54.36 | 1.17 | 6.429 | 41 | alias |
| 25.96143 d | 55.3 | 1.58 | 6.399 | 46 | alias |
| 4.572509 d | 31.19 | 0.782 | 5.916 | 79 | alias (one transit deviates (epoch 84, 3.2σ; another planet's transit or a gap's edge?)) |
| 24.74223 d | 48.28 | 1.49 | 5.685 | 49 | candidate |
| 4.318507 d | 11.43 | 4.44 | 5.472 | 283 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

