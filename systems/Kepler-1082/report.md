# Kepler-1082

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299218775 | 12 | 30 min, 10 min, 3 min, 2 min | 109,501 | 2458683 to 2460559 |
| Kepler | kplr012058147 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1082 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 190 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 876 | folded (SNR 30.1) | — | 0.00845 +0.00023 −0.00019 | 87.17 +1.93 −2.54 | 0.218 +0.174 −0.147 | 4.39 +0.18 −0.21 | 2.656 +0.069 −0.097 | 71 +4 −3 | ok, 828 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 937 transits folded at one period: T0 2455688.31874 ± 0.00227, P 1.5432018 ± 0.00000823 d, 74.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1082 b folded, Kepler](figures/Kepler-1082_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1082 b subtracted; 108,896 points over 1875.84 d, white noise 4538 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 21.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.08454 d | 128000 | 0.391 | 78.84 | 1 | residue (1 transit with data; odd/even depths differ by 62.5σ (211431 and -283 ppm): an eclipsing binary at 180.1691 d?) |
| 60.05629 d | 92810 | 0.391 | 66.86 | 1 | residue (1 transit with data) |
| 55.43677 d | 76720 | 0.391 | 61.72 | 1 | residue (1 transit with data; odd/even depths differ by 53.4σ (250906 and 51688 ppm): an eclipsing binary at 110.8735 d?; odd/even transits offset by 1.0 min (7.1σ): an eccentric eclipsing binary at 110.8735 d?) |
| 97.2828 d | 106800 | 0.391 | 55.93 | 0 | residue (0 transits with data) |
| 80.07538 d | 62820 | 0.391 | 55.9 | 3 | residue (odd/even depths differ by 23.3σ (43691 and 98040 ppm): an eclipsing binary at 160.1508 d?; odd/even transits offset by 2.0 min (11.8σ): an eccentric eclipsing binary at 160.1508 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1082 b subtracted; 65,065 points over 1470.42 d, white noise 149.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.16182 d | 74.92 | 3.73 | 5.875 | 22 | candidate |
| 5.841514 d | 34.23 | 1.59 | 5.539 | 219 | candidate |
| 0.8237418 d | 21.82 | 0.486 | 5.233 | 0 |  (0 transits with data) |
| 1.006382 d | 22.23 | 0.562 | 5.222 | 0 |  (0 transits with data) |
| 3.28542 d | 20 | 2.21 | 5.112 | 409 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

