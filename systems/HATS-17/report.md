# HATS-17

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 73717937 | 7 | 2 min | 109,301 | 2458571 to 2461125 |

## HATS-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 3.34 | 0.07402 +0.00128 −0.00139 | 89.21 +0.44 −0.31 | 0.357 +0.113 −0.193 | 25.77 +1.25 −1.32 | 4.896 +0.057 −0.058 | 5479 +191 −204 | ok, 10 windows |

**All missions on one line:** 10 times over 6.9 yr; T0 2460016.249077 ± 0.000886, P 16.25470233 ± 1.4e-5 d; χ²ᵣ 1.491, scatter 3.808 min (median error 3.34 min). No flag.

No period stands out in the O − C.

Period change (not significant): 270.7 ± 1340 ms/yr (ΔBIC 2.242).

![O − C of HATS-17 b](figures/HATS-17_b_oc.svg)

![HATS-17 b folded, TESS](figures/HATS-17_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-17 b subtracted; 108,884 points over 2553.99 d, white noise 2836 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.02. Listed: 99.55614 d (3097 ppm, SNR 12.15, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.72706 d | 3103 | 3.14 | 12.16 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.2σ; another planet's transit or a gap's edge?)) |
| 88.88941 d | 3103 | 3.14 | 12.16 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.2σ; another planet's transit or a gap's edge?)) |
| 69.13621 d | 3103 | 3.14 | 12.16 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.2σ; another planet's transit or a gap's edge?)) |
| 65.49746 d | 3103 | 3.14 | 12.16 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.2σ; another planet's transit or a gap's edge?)) |
| 71.11153 d | 3099 | 3.14 | 12.15 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (4945 and 1228 ppm): an eclipsing binary at 142.2231 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

