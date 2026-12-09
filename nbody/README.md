# TTV look-up table

`ttv_table.eslt` (3.3 MB): 219,504 three-body integrations (star, transiting planet, one outer companion on a
circular, coplanar orbit), each reduced to the amplitude and the two strongest periods of the inner planet's O-C.
Masses are fractions of the star's and times are in units of the inner period, so one table serves every star.

| Axis | Values |
|---|---|
| Period ratio (companion / planet) | 1.2 to 2.5 in steps of 0.002, then to 4.2 in steps of 0.004 |
| Companion mass / stellar mass | 5e-7 to 7.2e-3, 51 values |
| Planet mass / stellar mass | 3e-6, 3e-5, 3e-4, 3e-3 |

201,928 cells hold a result; in 17,576 the pair does not stay. Built on 2026-12-08 with
`node tools/nbody/build_ttv_table.mjs --threads 8` of the app repository (Wisdom-Holman, 20 steps per orbit, 400
inner orbits; 75 min). Format: `ESLT`, a uint32 header length, a JSON header (axes, fields), one status byte per
cell, then each field as int16 of round(2000 log10 value). Read it with `readTtvTable` in `src/core/ttvtable.js`;
method, checks and limits in the app's `docs/guide/ttv-table.md`. The site's copy is `public/nbody/ttv_table.eslt`.

`ttv_table_ecc.eslt` (12.6 MB): the same with the companion on an eccentric orbit, e = 0 (the table above, thinned),
0.1, 0.2, 0.3 and 0.4, with its periastron at ω = 0, 90, 180 and 270° (90: toward the observer), on a coarser grid:
period ratio 1.2 to 2.5 in steps of 0.004 and on to 4.196 in steps of 0.008 (538 values), 26 companion masses,
planet masses 3e-5, 3e-4, 3e-3 of the star: 839,280 cells, 41,964 a layer, ordered
[orientation][eccentricity][planet mass][period ratio][companion mass] (the circular layer repeated under each
orientation). Cells with a result at ω = 90°: 37,978, 36,011, 32,457, 26,157, 18,432 from e = 0 to 0.4. Cells are
matched within a factor 2; between two orientations the amplitude is not smooth, so the table is a guide there. Built on 2026-12-08, one `--ecc` run per layer, then `--stack`; checked
against REBOUND (IAS15) in the app's `test/ttvtable.test.mjs`. The site's copy is `public/nbody/ttv_table_ecc.eslt`.

The matching cells of a measured O-C say where to start an N-body fit. They are not a measurement. MIT licence, as the code.
