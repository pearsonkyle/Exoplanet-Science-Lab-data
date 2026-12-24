# Kepler-16

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299096355 | 17 | 2 min | 267,115 | 2458683 to 2460584 |
| Kepler | kplr012644769 | 30 | 29 min, 59 s | 935,150 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 17 sectors; 5-95 % range 5.458 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 11.64 mmag (an upper bound).

## Kepler-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.96) | — | — | — | — | — | — | — | not run |
| Kepler | 4 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-16 b subtracted; 265,835 points over 1900.98 d, white noise 1834 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 278. Listed: 41.07765 d (116100 ppm, SNR 1823, 10 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.07765 d | 116100 | 4.6 | 1823 | 10 | threshold (inconsistent depths: χ²/dof 621.1; odd/even depths differ by 10.7σ; odd/even depths differ by 10.7σ (115165 and 116617 ppm): an eclipsing binary at 82.1553 d?; secondary eclipse at phase 0.489, 20543 ppm (SNR 297.2): the planet's dayside, or an eclipsing binary) |
| 82.15564 d | 117000 | 4.56 | 1493 | 6 | alias (inconsistent depths: χ²/dof 18.5; secondary eclipse at phase 0.500, 99% of the transit's depth (SNR 1037.5): a companion that bright is a star (eclipsing binary)) |
| 20.53862 d | 61320 | 4.49 | 1311 | 18 | alias (inconsistent depths: χ²/dof 92436.7; odd/even depths differ by 1250.1σ; odd/even depths differ by 1248.1σ (147 and 117009 ppm): an eclipsing binary at 41.0772 d?; secondary eclipse at phase 0.979, 9146 ppm (SNR 193.4): the planet's dayside, or an eclipsing binary) |
| 54.77016 d | 52580 | 4.68 | 831.2 | 9 | alias (inconsistent depths: χ²/dof 103123.5; odd/even depths differ by 280.2σ; odd/even depths differ by 281.7σ (32354 and 68313 ppm): an eclipsing binary at 109.5403 d?; secondary eclipse at phase 0.500, 66% of the transit's depth (SNR 464.3): a companion that bright is a star (eclipsing binary)) |
| 86.06683 d | 76780 | 4.63 | 724.7 | 3 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 132764.1; odd/even depths differ by 260.7σ; odd/even depths differ by 258.7σ (57951 and 116349 ppm): an eclipsing binary at 172.1337 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-16 b subtracted; 931,543 points over 1470.43 d, white noise 324.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 343. Listed: 41.07824 d (116200 ppm, SNR 10830, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.07824 d | 116200 | 4.24 | 10830 | 16 | threshold (inconsistent depths: χ²/dof 1002.8; odd/even depths differ by 45.5σ; odd/even depths differ by 98.9σ (115538 and 117668 ppm): an eclipsing binary at 82.1565 d?; secondary eclipse at phase 0.488, 13854 ppm (SNR 1561.4): the planet's dayside, or an eclipsing binary) |
| 82.15369 d | 114600 | 4.35 | 7835 | 8 | alias (inconsistent depths: χ²/dof 485.2; odd/even depths differ by 25.9σ; odd/even depths differ by 165.6σ (117361 and 112341 ppm): an eclipsing binary at 164.3074 d?; secondary eclipse at phase 0.500, 100% of the transit's depth (SNR 7536.1): a companion that bright is a star (eclipsing binary)) |
| 20.53892 d | 47740 | 4.14 | 6855 | 45 | alias (inconsistent depths: χ²/dof 1713938.7; odd/even depths differ by 8683.7σ; odd/even depths differ by 8273.3σ (-2 and 117387 ppm): an eclipsing binary at 41.0778 d?; secondary eclipse at phase 0.978, 6554 ppm (SNR 1032.1): the planet's dayside, or an eclipsing binary) |
| 13.69244 d | 30830 | 4.17 | 5525 | 70 | alias (inconsistent depths: χ²/dof 1351212.2; odd/even depths differ by 136.6σ; odd/even depths differ by 136.1σ (30176 and 31697 ppm): an eclipsing binary at 27.3849 d?; secondary eclipse at phase 0.467, 4016 ppm (SNR 792.3): the planet's dayside, or an eclipsing binary) |
| 61.61672 d | 54840 | 4.48 | 5204 | 16 | alias (inconsistent depths: χ²/dof 2121007.4; odd/even depths differ by 5639.9σ; odd/even depths differ by 5324.0σ (112225 and -45 ppm): an eclipsing binary at 123.2334 d?; secondary eclipse at phase 0.334, 79% of the transit's depth (SNR 3810.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-16 b subtracted; 1,197,378 points over 5630.8 d, white noise 346.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 560. Listed: 41.07752 d (129100 ppm, SNR 15220, 26 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.07752 d | 129100 | 3.61 | 15220 | 26 | threshold (inconsistent depths: χ²/dof 552.8; odd/even depths differ by 26.1σ; odd/even depths differ by 104.8σ (128334 and 130114 ppm): an eclipsing binary at 82.1550 d?; secondary eclipse at phase 0.488, 15186 ppm (SNR 2205.6): the planet's dayside, or an eclipsing binary) |
| 82.15578 d | 126000 | 3.69 | 10930 | 14 | alias (inconsistent depths: χ²/dof 1915.4; odd/even depths differ by 45.3σ; odd/even depths differ by 122.4σ (127210 and 124282 ppm): an eclipsing binary at 164.3116 d?; secondary eclipse at phase 0.500, 96% of the transit's depth (SNR 10220.0): a companion that bright is a star (eclipsing binary)) |
| 20.53889 d | 47820 | 4.14 | 9863 | 63 | alias (inconsistent depths: χ²/dof 2510779.7; odd/even depths differ by 12475.9σ; odd/even depths differ by 11881.5σ (-2 and 117382 ppm): an eclipsing binary at 41.0778 d?; secondary eclipse at phase 0.978, 6540 ppm (SNR 1478.5): the planet's dayside, or an eclipsing binary) |
| 13.69263 d | 30860 | 4.17 | 7951 | 102 | alias (inconsistent depths: χ²/dof 1899806.6; odd/even depths differ by 184.9σ; odd/even depths differ by 209.1σ (30123 and 31749 ppm): an eclipsing binary at 27.3853 d?; secondary eclipse at phase 0.467, 4209 ppm (SNR 1192.6): the planet's dayside, or an eclipsing binary) |
| 61.61668 d | 54790 | 4.48 | 7462 | 19 | alias (inconsistent depths: χ²/dof 3636992.9; odd/even depths differ by 8090.3σ; odd/even depths differ by 7620.1σ (111718 and -45 ppm): an eclipsing binary at 123.2334 d?; secondary eclipse at phase 0.334, 79% of the transit's depth (SNR 5497.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
