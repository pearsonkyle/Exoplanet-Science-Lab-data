# Kepler-693

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237159318 | 3 | 2 min | 51,113 | 2460313 to 2460533 |
| Kepler | kplr005164255 | 15 | 29 min, 59 s | 391,216 | 2455003 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 71.33 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.761 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-693 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.55) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 50 | 2.37 | 0.12095 +0.00128 −0.00175 | 88.73 +0.10 −0.07 | 0.698 +0.022 −0.035 | 31.64 +1.07 −0.82 | 3.259 +0.032 −0.032 | 14629 +311 −421 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.55; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 16 windows (the model integrates over the longer exposure).

**All missions on one line:** 50 times over 3.8 yr; T0 2455929.151517 ± 0.000548, P 15.37560516 ± 2.4e-5 d; χ²ᵣ 5.725, scatter 6.103 min (median error 2.37 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1065 d, half-amplitude 6.307 ± 0.591 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.00028.

![O − C of Kepler-693 b](figures/Kepler-693_b_oc.svg)

**Velocities:** no velocities.

![Kepler-693 b folded, Kepler](figures/Kepler-693_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-693 b subtracted; 50,806 points over 220.278 d, white noise 70760 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 6.37. Listed: 7.997962 d (101000 ppm, SNR 34.68, 10 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.997962 d | 101000 | 2.67 | 34.68 | 10 | threshold (inconsistent depths: χ²/dof 50.9) |
| 3.998735 d | 61780 | 2.69 | 27.99 | 17 | alias (inconsistent depths: χ²/dof 54.9; odd/even depths differ by 20.0σ; odd/even depths differ by 19.6σ (13050 and 99800 ppm): an eclipsing binary at 7.9975 d?) |
| 15.99606 d | 104300 | 2.62 | 27.77 | 6 | residue (inconsistent depths: χ²/dof 58.6; secondary eclipse at phase 0.501, 90% of the transit's depth (SNR 19.6): a companion that bright is a star (eclipsing binary)) |
| 1.99955 d | 33430 | 2.41 | 20.97 | 36 | alias (inconsistent depths: χ²/dof 36.3; odd/even depths differ by 19.0σ; odd/even depths differ by 19.0σ (4364 and 64988 ppm): an eclipsing binary at 3.9991 d?) |
| 2.666035 d | 36730 | 2.88 | 20.75 | 26 | alias (inconsistent depths: χ²/dof 48.6; odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (48235 and 27578 ppm): an eclipsing binary at 5.3321 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-693 b subtracted; 390,369 points over 1388.16 d, white noise 1272 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.937101 d | 420.6 | 0.719 | 6.307 | 84 | candidate |
| 1.752101 d | 347.9 | 0.533 | 5.912 | 145 | alias |
| 21.24804 d | 840.7 | 0.992 | 5.564 | 11 | candidate |
| 8.924064 d | 570 | 0.877 | 5.515 | 28 | candidate |
| 2.20733 d | 214.6 | 1.48 | 5.414 | 328 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-693 b subtracted; 441,311 points over 5530.37 d, white noise 1343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.1637 d | 630.3 | 2.08 | 5.14 | 28 | alias |
| 15.99303 d | 555.6 | 1.21 | 4.599 | 31 | residue |
| 19.99046 d | 692.9 | 0.972 | 4.533 | 16 | alias |
| 11.9952 d | 413.3 | 1.29 | 4.067 | 53 | alias |
| 1.999518 d | 283.7 | 0.416 | 4.006 | 164 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

