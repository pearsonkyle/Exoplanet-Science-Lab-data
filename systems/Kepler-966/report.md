# Kepler-966

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28159758 | 5 | 2 min | 84,951 | 2460313 to 2460584 |
| Kepler | kplr011875734 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-966 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.92) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | 11 | 8.87 | 0.03875 +0.00081 −0.00089 | 89.24 +0.05 −0.05 | 0.855 +0.016 −0.018 | 64.48 +3.08 −2.88 | 6.972 +0.144 −0.135 | 1502 +63 −68 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.6 yr; T0 2455540.131781 ± 0.001750, P 99.74689462 ± 4.0e-4 d; χ²ᵣ 0.6743, scatter 6.639 min (median error 8.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): 58800 ± 74200 ms/yr (ΔBIC 1.769).

![O − C of Kepler-966 b](figures/Kepler-966_b_oc.svg)

**Velocities:** no velocities.

![Kepler-966 b folded, Kepler](figures/Kepler-966_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-966 b subtracted; 84,500 points over 271.472 d, white noise 14330 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 3.48. Listed: 0.7713966 d (3112 ppm, SNR 11.74, 157 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7713966 d | 3112 | 1.73 | 11.74 | 157 | threshold (secondary eclipse at phase 0.515, 77% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 0.5785556 d | 2484 | 1.84 | 11.05 | 205 | threshold (secondary eclipse at phase 0.684, 91% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 0.9643027 d | 2243 | 2.25 | 9.146 | 125 | threshold (secondary eclipse at phase 0.599, 99% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 1.157083 d | 2792 | 1.96 | 9.014 | 102 | threshold (secondary eclipse at phase 0.318, 89% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 1.542782 d | 3529 | 1.55 | 8.988 | 79 | alias (secondary eclipse at phase 0.494, 89% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-966 b subtracted; 64,570 points over 1459.45 d, white noise 283.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.328746 d | 85.67 | 0.699 | 5.643 | 0 |  (0 transits with data) |
| 57.02189 d | 162.6 | 2.57 | 5.587 | 23 | candidate |
| 13.06354 d | 106.7 | 1.28 | 5.408 | 60 | candidate |
| 32.08638 d | 132.3 | 2.12 | 5.339 | 38 | candidate |
| 1.143476 d | 52.09 | 0.447 | 5.278 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

