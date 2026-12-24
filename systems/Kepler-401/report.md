# Kepler-401

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr012206313 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-401 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 89 | folded (SNR 25.5) | — | 0.01063 +0.00021 −0.00022 | 89.65 +0.25 −0.40 | 0.084 +0.092 −0.059 | 13.64 +0.17 −0.21 | 8.099 +0.098 −0.085 | 113 +5 −5 | ok, 89 windows |

Kepler: too shallow to time transit by transit; all 101 transits folded at one period: T0 2455692.73727 ± 0.00713, P 14.3832291 ± 0.000243 d, 108 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-401 b folded, Kepler](figures/Kepler-401_b_kepler_fold.svg)

## Kepler-401 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 28 | folded (SNR 18.8) | — | 0.01169 +0.00037 −0.00037 | 89.32 +0.28 −0.21 | 0.407 +0.102 −0.158 | 34.28 +1.54 −1.59 | 9.771 +0.262 −0.304 | 137 +9 −9 | ok, 28 windows |

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455712.84729 ± 0.00847, P 47.3184802 ± 0.000951 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-401 c folded, Kepler](figures/Kepler-401_c_kepler_fold.svg)

## Kepler-401 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 6 | 17.4 | 0.01668 +0.00051 −0.00052 | 89.49 +0.04 −0.04 | 0.750 +0.032 −0.035 | 83.37 +3.90 −3.46 | 11.565 +0.368 −0.331 | 278 +17 −17 | ok, 6 windows |

**All missions on one line:** 6 times over 3.0 yr; T0 2455825.273911 ± 0.005290, P 184.26098887 ± 2.5e-3 d; χ²ᵣ 0.8597, scatter 17.2 min (median error 17.4 min). No flag.

![O − C of Kepler-401 d](figures/Kepler-401_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-401 d folded, Kepler](figures/Kepler-401_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-401 b, Kepler-401 c, Kepler-401 d subtracted; 64,563 points over 1459.45 d, white noise 142.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.65901 d | 116.5 | 6.19 | 9.325 | 13 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (177 and 51 ppm): an eclipsing binary at 191.3180 d?) |
| 76.06388 d | 97.58 | 6.48 | 8.776 | 16 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 14, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (50 and 129 ppm): an eclipsing binary at 152.1278 d?) |
| 93.98532 d | 92.41 | 8.21 | 8.672 | 13 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.8σ (162 and 39 ppm): an eclipsing binary at 187.9706 d?) |
| 84.11951 d | 91.83 | 6.7 | 8.44 | 17 | residue (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 13, 19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 7.1σ (173 and 20 ppm): an eclipsing binary at 168.2390 d?) |
| 75.29898 d | 89.91 | 7.64 | 8.415 | 15 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 14, 18.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (53 and 119 ppm): an eclipsing binary at 150.5980 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
