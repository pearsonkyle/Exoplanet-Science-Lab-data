# ESL survey catalogue

Built 2026-12-24 by `tools/survey/catalogue.mjs`: 4078 planets and candidates of 3021 hosts, one row each in `catalogue.csv` (`catalogue.json`: the same rows with these columns). Every number is copied from the host's own record, `<host>/system.json`, where the fit's warnings and the full results are. Intervals are the 16th and 84th percentiles. A flag is a candidate to look at, never a detection; a row with `candidate` 1 is a TESS Object of Interest, not a confirmed planet. Hosts built by different versions of the tools: esl-survey 0.3 1028, esl-survey 0.1 854, esl-survey 0.2 1139.

| Column | Unit | Meaning |
|---|---|---|
| `host` |  | Host star, the name the record is filed under |
| `tic` |  | TESS Input Catalog number of the host |
| `planet` |  | Planet or candidate |
| `candidate` |  | 1: a TESS Object of Interest still open at ExoFOP, not a confirmed planet |
| `missions` |  | Missions with a light curve of the star in which the planet was looked for (TESS, Kepler, K2) |
| `transits` |  | Transits in the data, all missions |
| `timed` |  | Transits with a mid-time of their own, all missions |
| `t0_bjd_tdb` | BJD_TDB | Reference mid-transit time of the linear ephemeris |
| `t0_err` | d | Its 1σ error |
| `period` | d | Orbital period of the linear ephemeris |
| `period_err` | d | Its 1σ error |
| `ephemeris_from` |  | times: a line through the measured mid-times of all missions; <mission> times: one mission's; <mission> fold: one period through all the data of a planet too shallow to time (timing variations not measured); <mission> sectors: sector by sector |
| `oc_rms` | min | Scatter of the mid-times about the line |
| `timing_flags` |  | Flags of the timing analysis (candidates, not detections), separated by ; |
| `fit_mission` |  | Mission whose global fit of all transits is quoted: the one with the narrowest Rp/R★ interval; "K2+TESS": the transits of both in one fit, limb darkening per band |
| `rprs` |  | Planet-to-star radius ratio |
| `rprs_lo` |  | 16th percentile |
| `rprs_hi` |  | 84th percentile |
| `inc` | deg | Orbital inclination |
| `inc_lo` | deg | 16th percentile |
| `inc_hi` | deg | 84th percentile |
| `b` |  | Impact parameter |
| `b_lo` |  | 16th percentile |
| `b_hi` |  | 84th percentile |
| `ars` |  | a/R★, from Kepler's law with the star's mass and radius (never sampled) |
| `ars_lo` |  | 16th percentile |
| `ars_hi` |  | 84th percentile |
| `t14` | h | Transit duration, first to fourth contact |
| `t14_lo` | h | 16th percentile |
| `t14_hi` | h | 84th percentile |
| `depth` | ppm | Transit depth in that mission's band |
| `depth_lo` | ppm | 16th percentile |
| `depth_hi` | ppm | 84th percentile |
| `fit_converged` |  | 1: the sampler converged; 0: it stopped at its budget and the intervals are approximate |
| `star_teff` | K | Effective temperature of the host from the survey's SED fit |
| `star_teff_lo` | K | 16th percentile |
| `star_teff_hi` | K | 84th percentile |
| `star_radius` | R_Sun | Radius of the host from the SED fit |
| `star_radius_lo` | R_Sun | 16th percentile |
| `star_radius_hi` | R_Sun | 84th percentile |
| `star_scatter` | mag | Median scatter of the fitted magnitudes about the SED model (the fits use the radius only under 0.05) |
| `star_prot` | d | Rotation period of the host: a reliable TESS period (two sectors agreeing, no caution), else a reliable ZTF one (two seasons); empty when neither |
| `star_prot_source` |  | Where star_prot comes from: TESS, ZTF g or ZTF r |
| `star_prot_tess` | d | Period from the TESS sectors (PDCSAP, transits masked), reliable or not |
| `star_prot_tess_sectors` |  | Sectors that found it, of those used ("2/3") |
| `star_prot_tess_caution` |  | Why a TESS period may be off (over 10 d on a star fainter than V 12; over 13 d) |
| `rv_status` |  | ok: transits and archive velocities fitted together; otherwise why not |
| `rv_points` |  | Velocities in that fit |
| `rv_detected` |  | 1: the velocity amplitude is measured at 3σ or more |
| `rv_converged` |  | 1: the sampler converged |
| `k` | m/s | Velocity semi-amplitude (empty when not measured) |
| `k_lo` | m/s | 16th percentile |
| `k_hi` | m/s | 84th percentile |
| `k_upper95` | m/s | 95% upper limit |
| `mass` | M_Jup | Planet mass (empty when not measured) |
| `mass_lo` | M_Jup | 16th percentile |
| `mass_hi` | M_Jup | 84th percentile |
| `mass_upper95` | M_Jup | 95% upper limit |
| `ecc` |  | Eccentricity (empty when consistent with zero) |
| `ecc_lo` |  | 16th percentile |
| `ecc_hi` |  | 84th percentile |
| `ecc_upper95` |  | 95% upper limit |
| `omega` | deg | Argument of periastron, 0 to 360 (empty when the eccentricity is consistent with zero) |
| `baseline_n` |  | Mid-times of all missions and of the literature together |
| `baseline_years` | yr | Their span |
| `dpdt` | ms/yr | Change of the period from those times |
| `dpdt_err` | ms/yr | 1σ error |
| `baseline_flags` |  | Flags of the long baseline (candidates, not detections) |
| `residual_listed` |  | Dips the search with the known planets subtracted lists for this star (candidates to look at, never detections) |
| `version` |  | Version of the survey's tools |
| `built` |  | Date the host's record was built |


## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))
