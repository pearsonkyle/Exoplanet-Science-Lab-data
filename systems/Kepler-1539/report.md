# Kepler-1539

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008282846 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1539 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 10 | 15.7 | 0.03113 +0.00083 −0.00090 | 89.86 +0.08 −0.06 | 0.335 +0.114 −0.178 | 136.64 +5.39 −6.23 | 7.268 +0.177 −0.173 | 969 +53 −55 | ok, 10 windows |

**All missions on one line:** 10 times over 3.3 yr; T0 2455667.267289 ± 0.007690, P 133.30172867 ± 3.0e-3 d; χ²ᵣ 5.868, scatter 48.02 min (median error 15.7 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -84030 ± 490000 ms/yr (ΔBIC 2.13).

![O − C of Kepler-1539 b](figures/Kepler-1539_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1539 b folded, Kepler](figures/Kepler-1539_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1539 b subtracted; 64,554 points over 1459.45 d, white noise 383.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Listed: 84.34474 d (540.1 ppm, SNR 9.723, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.34474 d | 540.1 | 2.25 | 9.723 | 13 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 12, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (302 and 688 ppm): an eclipsing binary at 168.6895 d?) |
| 99.9541 d | 558.9 | 2.31 | 9.646 | 12 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 10, 18.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.0σ (209 and 898 ppm): an eclipsing binary at 199.9082 d?) |
| 98.5826 d | 525.9 | 2.29 | 9.447 | 13 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.5σ (207 and 716 ppm): an eclipsing binary at 197.1652 d?) |
| 92.17253 d | 508.6 | 2.52 | 9.274 | 12 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 18.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.5σ (718 and 225 ppm): an eclipsing binary at 184.3451 d?) |
| 78.94927 d | 501.8 | 1.79 | 9.226 | 17 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.3σ (857 and 170 ppm): an eclipsing binary at 157.8985 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

