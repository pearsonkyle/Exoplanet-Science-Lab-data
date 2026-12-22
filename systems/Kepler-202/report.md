# Kepler-202

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258202719 | 8 | 30 min, 2 min | 125,221 | 2458683 to 2460533 |
| Kepler | kplr006020753 | 20 | 29 min, 59 s | 586,484 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 7.321 ppt. ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-202 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 191 | folded (SNR 51.9) | — | 0.02106 +0.00044 −0.00050 | 88.06 +0.37 −0.30 | 0.467 +0.058 −0.075 | 13.80 +0.50 −0.48 | 2.049 +0.034 −0.030 | 444 +19 −21 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 211 transits folded at one period: T0 2455679.54217 ± 0.00184, P 4.0694216 ± 0.0000182 d, 439 ppm in the fold.

Kepler fit: 96 of 191 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.990 +0.344 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.02147 +0.00061 −0.00069, i 88.03 +0.38 −0.30°, b 0.472 +0.058 −0.079, a/R★ 13.78 +0.51 −0.43.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 3557 m/s, mass < 22.31 M Jup (95%), e held.

![Kepler-202 b folded, Kepler](figures/Kepler-202_b_kepler_fold.svg)

## Kepler-202 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 47 | 7.64 | 0.02682 +0.00044 −0.00045 | 88.96 +0.10 −0.10 | 0.632 +0.035 −0.038 | 34.69 +1.20 −1.22 | 2.903 +0.041 −0.039 | 719 +24 −24 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455567.402876 ± 0.000816, P 16.28249514 ± 3.3e-5 d; χ²ᵣ 1.336, scatter 10.41 min (median error 7.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9808 ± 5090 ms/yr (ΔBIC -1.103).

![O − C of Kepler-202 c](figures/Kepler-202_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.990 +0.344 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.02747 +0.00059 −0.00067, i 88.96 +0.10 −0.09°, b 0.633 +0.038 −0.044, a/R★ 34.74 +1.28 −1.09.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 4494 m/s, mass < 44.86 M Jup (95%), e held.

![Kepler-202 c folded, Kepler](figures/Kepler-202_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-202 b, Kepler-202 c subtracted; 124,696 points over 1849.77 d, white noise 7795 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.21. Listed: 81.27935 d (7109 ppm, SNR 10.35, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.27935 d | 7109 | 2.41 | 10.35 | 3 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 13, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (4165 and 9169 ppm): an eclipsing binary at 162.5587 d?) |
| 72.85522 d | 4656 | 5.61 | 9.722 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 78.75863 d | 6828 | 2.64 | 9.686 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 13, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (3534 and 9675 ppm): an eclipsing binary at 157.5173 d?) |
| 57.78613 d | 5713 | 2.05 | 9.609 | 4 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 28, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (3636 and 8586 ppm): an eclipsing binary at 115.5723 d?) |
| 86.67935 d | 6037 | 2.05 | 9.536 | 3 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 18, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-202 b, Kepler-202 c subtracted; 584,883 points over 1426.42 d, white noise 966.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.78831 d | 515.7 | 0.795 | 8.057 | 5 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.6σ (945 and 123 ppm): an eclipsing binary at 149.5766 d?) |
| 62.59972 d | 439.1 | 0.617 | 7.972 | 8 | candidate (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 36.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.0σ (642 and 306 ppm): an eclipsing binary at 125.1994 d?) |
| 73.49703 d | 511.4 | 0.833 | 7.862 | 4 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.1σ (673 and 260 ppm): an eclipsing binary at 146.9941 d?) |
| 89.3594 d | 297.1 | 1.8 | 7.298 | 9 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 11.4σ; another planet's transit or a gap's edge?)) |
| 48.01246 d | 272.1 | 1.25 | 7.242 | 12 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 20, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 3.7σ (152 and 429 ppm): an eclipsing binary at 96.0249 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-202 b, Kepler-202 c subtracted; 709,790 points over 5568.62 d, white noise 1062 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.84084 d | 337.7 | 1.98 | 8.174 | 8 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (436 and 38 ppm): an eclipsing binary at 181.6817 d?) |
| 73.49627 d | 509.9 | 0.717 | 7.85 | 7 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ) |
| 74.78661 d | 362 | 1.34 | 7.798 | 8 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 13, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.0σ (661 and 102 ppm): an eclipsing binary at 149.5732 d?) |
| 89.35898 d | 291.7 | 1.9 | 7.544 | 12 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 11, 11.8σ; another planet's transit or a gap's edge?)) |
| 78.9023 d | 228.7 | 2.52 | 7.275 | 12 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 13, 11.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

