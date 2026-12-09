# ESL survey: results per star

Our own results for stars with transits in TESS, written by the stages of `tools/survey/` in the app repository.
A snapshot of 2026-12-08, while the batches were still running: 5,010 systems; 1,197 with a fitted star, 305 global
fits, 205 stars searched, 17 companion estimates from flagged timing.

| File | What |
|---|---|
| `site/index.json` | every system: host, TIC, planets and candidates, counts, flags |
| `site/systems/<tic>.json` | one star: the SED fit, each planet's ephemeris, O-C, flags and global fit, the transit search, the follow-up (format `esl-survey-system`, described at the top of `tools/survey/compile.mjs`) |
| `site/ephemerides.json` | the ephemeris of every planet and candidate, for planning |
| `timing.csv`, `fit.csv`, `stars.csv`, `search_new.csv` | the stages' tables |
| `timing_summary.json`, `stars_calibration*.json` | the sample's summary and the band offsets of the SED fits |

The survey page reads a system from here when the site does not carry it (`survey/?system=<star or planet>`).

Read with care: these are batch results and only a few systems have been looked at by hand. A timing flag or a
search signal is a candidate, never a detection. The 111 searches written before 2026-12-08 13:41 that clipped deep
dips were run again the same day. Catalogue values appear only where a stage compared with them, and are named so.
The light curves are TESS's (MAST: SPOC, TESS-SPOC, QLP); magnitudes are from VizieR (Gaia DR3, 2MASS, AllWISE, Tycho-2).
