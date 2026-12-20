# XRO shoreline study — data

Data underlying the manuscript on shoreline preconditioning and the 2026–2027 El Niño forecast.

## Climate indices

- `climate_scenarios.csv` — monthly climate inputs from January 1984 to July 2026, used for the historical scenario experiments.
- `climate_october_2026.csv` — monthly climate inputs from January 1984 to October 2026, used for the forecast.
- Niño3.4, NPMM, SPMM, IOB, IOD, SIOD, TNA, ATL3 and SASD are temperature or temperature-contrast indices (°C); WWV is the project thermocline-depth proxy (m); NAO is unitless. Both climate vintages are provided before anomaly preparation and normalization. Dates identify calendar months.

## Local satellite-derived shoreline records

Records cover Torrey Pines, Ensenada, Hasaki, Collaroy and Sunset Beach.

- `<site>_scenarios.csv` — monthly positions, preprocessing stages and the prepared anomalies used in the scenario experiments. `mensuel` is the screened monthly position (m), `observe` and `interpole` identify measured and interpolated values, and `final` is the prepared anomaly (m).
- `<site>_forecast.csv` — monthly positions and preparation stages through the October 2026 forecast origin. `raw_m`, `smoothed_m`, `trend_m`, `seasonal_m` and `anomaly_m` are in metres; `observed` indicates finite screened monthly values.
- `satellite_<site>.zip` — original IQR-filtered and tide-corrected transect-level NetCDF used by the local shoreline preparation pipeline. Each ZIP contains one unmodified NetCDF file.

The prepared coastal records for Sunset Beach exclude observations before January 2000. Earlier dates may exist in the original transect archive. Blank or missing values denote unavailable data.

## North American West Coast waterlines

The regional data are taken from the satellite-derived waterline dataset described by Graffin et al. (2025), *Waterline responses to climate forcing along the North American West Coast*, https://doi.org/10.1038/s43247-025-02414-x. The published dataset is available at https://zenodo.org/records/15490216.

The analysis source contains 6,071 transects and 302 monthly dates from January 1997 to February 2022. The following NetCDF files preserve the original shoreline-related arrays, alongshore coordinate (km), dates, latitude and longitude without changing values.

- `graffin_NAWC_waterlines.nc` — monthly waterline positions.
- `graffin_NAWC_fit.nc` — fitted trend component supplied with the source.
- `graffin_NAWC_cycle.nc` — supplied seasonal-cycle component.
- `graffin_NAWC_anomalies.nc` — supplied anomaly component.

The regional inputs are split by variable for convenient download, with identical coordinates in each file. Cite Graffin et al. when using the regional waterline dataset.

## Integrity

`SHA256SUMS.txt` lists the SHA-256 checksums of the distributed files.
