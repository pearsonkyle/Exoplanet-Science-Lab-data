# Kepler-1177

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399826020 | 5 | 2 min | 79,766 | 2460313 to 2460559 |
| Kepler | kplr011498128 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-1177 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.88) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 10 | 35.8 | 0.01909 +0.00053 −0.00058 | 89.95 +0.03 −0.06 | 0.059 +0.073 −0.043 | 73.88 +1.64 −1.35 | 11.144 +0.223 −0.247 | 364 +21 −22 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.88; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.2 yr; T0 2455606.224225 ± 0.006930, P 106.24711734 ± 2.1e-3 d; χ²ᵣ 0.5132, scatter 24.36 min (median error 35.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -376200 ± 389000 ms/yr (ΔBIC 1.366).

![O − C of Kepler-1177 b](figures/Kepler-1177_b_oc.svg)

![Kepler-1177 b folded, Kepler](figures/Kepler-1177_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1177 b subtracted; 79,247 points over 246.343 d, white noise 13460 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.47004 d | 9625 | 1.78 | 6.58 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 49.10253 d | 9625 | 1.78 | 6.58 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 70.17059 d | 8863 | 1.95 | 6.307 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 52.6303 d | 8448 | 2.12 | 6.253 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 42.279 d | 7718 | 1.65 | 6.141 | 3 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1177 b subtracted; 51,348 points over 1459.45 d, white noise 261.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.691984 d | 79.42 | 1.44 | 5.874 | 154 | candidate |
| 4.610699 d | 114 | 0.469 | 5.761 | 0 |  (0 transits with data) |
| 50.18556 d | 122.8 | 4.19 | 5.426 | 20 | candidate |
| 5.817098 d | 88.15 | 0.867 | 5.376 | 0 |  (0 transits with data) |
| 18.87121 d | 112.6 | 1.65 | 5.285 | 57 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

