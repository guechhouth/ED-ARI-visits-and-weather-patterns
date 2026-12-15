This study examines the relationship between acute respiratory infection (ARI) emergency department (ED) visits (Centers for Disease Control and Prevention, n.d.) and environmental factors, including humidity, temperature, extreme weather (cold snaps and winter storms), and air pollution, across the United States from October 2022 to September 2026. We address three research questions:

1. How does humidity across states affect ARI ED visits?
2. Is a colder mean minimum temperature associated with more ARI ED visits? Do cold snaps increase the visits, and do winter storms reduce them?
3. Are higher air pollution concentrations associated with a higher proportion of ARI ED visits, and is there evidence of a delayed association?
   
We find that colder temperatures are associated with a higher ARI share, while humidity, extreme weather days, and air pollution show no strong associations.


```bash
Model 1:
ARI ~ monthly_mean_humidity_pct + tmin_mean + cold_snap_days + storm_days + C(geography) 
Model 2:
ARI ~ monthly_mean_humidity_pct + tmin_mean + cold_snap_days + storm_days
	+ C(geography) + C(month) + C(season)

```
We varied interaction and controlled variables in the models. 

As part of the analysis, we use regression models with weather, state, and seasonal controls. We find that colder monthly temperatures were associated with a higher ARI share once state and seasonal differences were controlled for. The humidity effect in Model 1 reflected seasonal confounding, and neither cold snaps, winter storms, nor current- or previous-month PM2.5 showed significant associations with ARI share. 

Future research could use daily or weekly data to capture short-term effects and shorter exposure lags, include more states and non-overlapping events to increase statistical power, and model ARI counts or rates rather than shares so that non-respiratory visits do not mask changes in respiratory illness.


# References
Centers for Disease Control and Prevention. (n.d.). NSSP Emergency Department Respiratory Daily [Data set]. https://data.cdc.gov/d/vjzj-u7u8
Durre, I., Squires, M. F., Vose, R. S., Arguez, A., Gross, W. S., Rennie, J. R., & Schreck, C. J. (2022). NOAA's nClimGrid-Daily Version 1 [Data set]. NOAA NCEI. https://doi.org/10.25921/c4gt-r169

NOAA National Centers for Environmental Information. (n.d.). Storm Events Database [Data set]. https://www.ncei.noaa.gov/pub/data/swdi/stormevents/ 

Open-Meteo. (n.d.). Historical weather API: Hourly relative humidity (2 m), 2022–2026 [Data set]. Retrieved November 21, 2026, from https://open-meteo.com/en/docs/historical-weather-api?hourly=relative_humidity_2m 

United States Environmental Protection Agency. (n.d.). PM2.5 FRM/FEM mass (88101) [Data set]. https://aqs.epa.gov/aqsweb/airdata/download_files.html#Daily

