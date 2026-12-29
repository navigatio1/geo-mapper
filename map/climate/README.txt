Geo Mapper climate overlays - data files (for v2.10.466 and later)
===================================================================

WHERE TO PUT THEM
Copy this "climate" folder into the "map" folder of the navigatio1/geo-mapper
repository (next to the ne_10m_*.geojson Natural Earth files), so you have:

    map/climate/climate_precip_annual.png
    map/climate/climate_temp_jan.png
    map/climate/climate_temp_jul.png
    map/climate/climate_sst_annual.png

Then commit and push with GitHub Desktop. Geo Mapper loads them from
https://cdn.jsdelivr.net/gh/navigatio1/geo-mapper@main/map/climate/
(jsDelivr can take a few hours to pick up brand-new files).

WHAT THEY ARE
These are not pictures to look at: each pixel stores a number (16-bit value in
the red + green channels; transparent = no data). Geo Mapper colours them itself.

  climate_precip_annual.png  Average annual precipitation (mm), land, 0.25 deg, 1981-2010
                             GPCC Full Data Monthly v2020, Deutscher Wetterdienst - CC BY 4.0
                             (Schneider et al. 2020, doi:10.5676/DWD_GPCC/FD_M_V2020_025)
  climate_temp_jan.png       Average January air temperature (deg C), land, 0.5 deg, 1981-2010
  climate_temp_jul.png       Average July air temperature (deg C), land, 0.5 deg, 1981-2010
                             University of Delaware Air Temperature v5.01 (Willmott & Matsuura)
  climate_sst_annual.png     Average sea surface temperature (deg C), 0.25 deg, 1991-2020
                             NOAA OISST v2.1 (public domain)

All four were downloaded from NOAA PSL (downloads.psl.noaa.gov) on 29 Dec 2026.
