# ESL survey: one folder per host, every mission

Each host of a known transiting planet through the ESL survey on its TESS, Kepler and K2 light curves
(`tools/survey/system.mjs` of the app repository; method and checks in its `docs/guide/validation.md`).

| File | Content |
|---|---|
| `report.md`, `figures/` | tables, O − C, folded transits, periodograms (SVG; the folds' numbers as CSV) |
| `system.json` | everything the report says, as numbers |
| `times.csv` | every mid-transit time of every planet and mission (BJD_TDB), with its flags |
| `timing/<planet>.json` | the times of all missions on one line: ephemeris, O − C, period search |
| `<mission>/fit/`, `<mission>/timing/` | the global fit and the ephemeris from that mission alone |
| `rotation.json` | the star's rotation: each TESS sector and ZTF field season (periodogram, autocorrelation, detection), the period and where it came from (`tools/survey/rotation.mjs`) |
| `ztf_nights.csv.gz` | ZTF photometry binned per night, the planets' transits masked, the nights the ZTF periods were measured on (ZTF: Samuel Oschin 48-inch Telescope, Palomar Observatory; NSF and the ZTF partners; data from IRSA, NASA/IPAC). IRSA's own tables are not copied |

The large files of a host are one archive among this repository's release assets: the timing products with the
windows' flux (`<mission>/products/<planet>.json.gz`), the light curve as used (`<mission>/lightcurve.csv.gz`) and
the search with the known planets subtracted (`<mission>/residual.json`). `assets.json` gives each host's release,
file name, size and SHA-256; `node tools/survey/publish_systems.mjs fetch "<host>"` downloads, checks and unpacks
one. `index.json` lists the systems; `catalogue.csv` is the survey as one table, a row per planet (columns in `CATALOGUE.md`). Raw photometry stays at MAST.

A dip listed in a report is a candidate to look at, never a detection. Reports are made by a program and most have
not been read by a person.

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))
