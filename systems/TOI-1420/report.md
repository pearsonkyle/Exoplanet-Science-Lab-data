# TOI-1420

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 321857016 | 12 | 2 min, 30 min | 159,932 | 2458739 to 2460636 |

## TOI-1420 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 40 | 0.822 | 0.11881 +0.00063 −0.00094 | 88.58 +0.17 −0.09 | 0.424 +0.025 −0.045 | 16.92 +0.29 −0.19 | 3.355 +0.009 −0.007 | 14115 +151 −222 | ok, not converged, 40 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 40 times over 5.2 yr; T0 2459865.238794 ± 0.000094, P 6.95610761 ± 9.5e-7 d; χ²ᵣ 0.6439, scatter 0.6482 min (median error 0.822 min). No flag.

No period stands out in the O − C.

Period change (not significant): 75.52 ± 121 ms/yr (ΔBIC 3.297).

![O − C of TOI-1420 b](figures/TOI-1420_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 827.4 m/s, mass < 7.662 M Jup (95%), e held. The catalogue: K 8.5 m/s, 0.07897343 M Jup, e 0.17.

![TOI-1420 b folded, TESS](figures/TOI-1420_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1420 b subtracted; 159,200 points over 1897.35 d, white noise 1915 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.48535 d | 2099 | 1.25 | 9.602 | 3 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (904 and 2722 ppm): an eclipsing binary at 140.9707 d?) |
| 56.19381 d | 1858 | 0.805 | 8.825 | 4 | candidate |
| 95.8584 d | 1857 | 1.6 | 8.585 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 6.0σ (989 and 3875 ppm): an eclipsing binary at 191.7168 d?) |
| 65.45046 d | 1782 | 1.35 | 8.453 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.1σ (277 and 2566 ppm): an eclipsing binary at 130.9009 d?) |
| 97.10178 d | 1387 | 2.23 | 7.922 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 7.1σ (724 and 3881 ppm): an eclipsing binary at 194.2036 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

