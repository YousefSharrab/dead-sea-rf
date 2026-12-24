Forecasting Dead Sea Water-Level Decline and Quantifying Water Compensation Requirements Using Random Forest Residual Learning
==============================================================================================================================

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YousefSharrab/dead-sea-rf/blob/main/Dead_Sea_RF_Colab.ipynb) · [View the executed notebook](Dead_Sea_RF_Colab.ipynb) · [Download the tables, figures and report](Dead_Sea_Journal_Outputs.zip?raw=true)

Reproduce the article in Google Colab
-------------------------------------

Open the notebook and choose Runtime → Run all on a CPU runtime. It verifies the [archived inputs](https://github.com/YousefSharrab/dead-sea-rf/tree/8fee05880d375a940589f001596ab975135a42e1), reconstructs the historical and test records, refits the 108 candidates and three controls, then reproduces all 8 main tables, 2 main figures, 5 supplementary tables and 1 supplementary figure. The original inputs and primary search code remain pinned to revision `8fee058` so the calculation uses the exact snapshot cited in the paper.

The final checks compare 15 archived result files, 536 table cells and 76 plotted values. They also verify the additional sensitivity analyses, the linear control and both compensation windows. The notebook builds `Dead_Sea_Journal_Outputs.zip` with an offline HTML report, CSV tables and chart data, PNG and PDF figures, diagnostics and verification records. You can inspect the saved outputs on GitHub without running the notebook. The original Python scripts and data are in the replication archive below.

[Download the complete replication archive](Dead_Sea_RF_Replication.zip?raw=true) · [View the search protocol](protocol.txt) · [Inspect annual forecasts](primary_forecasts.csv) · [Check the archive digest](SHA256SUMS.txt)

This repository contains the observations, Python scripts and saved results for a study of annual Dead Sea water levels. The snapshot is dated 23 December 2026. The archive preserves the directory structure the scripts use. The tables on this page are copies for browsing.

Study design
------------

The annual target is the mean of the dated gauge readings in each year. The reference forecast subtracts a historical median offset of 0.445 m from the preceding year's lowest recorded level. The Random Forest estimates a correction using four gauge variables and two indicators of atmospheric demand.

Training, imputation, chronological validation and model selection used only observations through 2013. The search evaluated 108 configurations in four successive five-year validation blocks from 1994 through 2013. For each test year from 2014 through 2026, the inputs advance through the preceding December while the fitted model remains fixed. Earlier exploratory analyses had examined the test years, so the evaluation is retrospective.

The selected six-input forest (RF049) reduced mean absolute error from 9.50 cm to 7.78 cm over 13 annual forecasts. The relative reduction was 18.11%. It had the smaller error in six of the 13 years. The uncertainty interval for the mean paired improvement includes zero. The 2026 mean is provisional because the last reading was on 1 December 2026, with 12 readings in nine months. The [score table](scores.csv) also reports results through 2025.

Water compensation accuracy
---------------------------

Supplementary Table S4 converts the minimum-based forecast and the selected Random Forest forecast to net storage equivalents relative to the preceding mean elevation. The reference is the volume inferred from observed levels. All three calculations share the same area curve. They estimate changes in storage. Actual deliveries were not measured. The analysis uses the full-precision values in [water.csv](water.csv).

| Test years | Rule MAE (Mm³) | RF049 MAE (Mm³) | Mean gain (Mm³) | Reduction | Forest wins | 95% interval for gain (Mm³) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2014–2025 | 57.36 | 44.30 | 13.06 | 22.77% | 6/12 | −8.21 to 27.13 |
| 2014–2026 | 56.76 | 46.49 | 10.27 | 18.09% | 6/13 | −8.92 to 25.50 |

Both descriptive intervals include zero. Each uses 20,000 circular three-year block resamples with seed 20261223. Omitting 2017 and 2025 from the 13-year retrospective comparison reverses the ranking. The remaining years give MAEs of 45.33 Mm³ for the rule and 47.20 Mm³ for RF049. All years remain in the main analysis. The 2026 result is provisional.

[Annual compensation errors](compensation_errors.csv) · [Both test windows and sensitivity results](compensation_mae.csv)

The notebook calculates these summaries after Table S4. The primary protocol remains unchanged. All analyses below are exploratory additions. They assess sensitivity without reselecting the original model.

Forecast and decision sensitivity
---------------------------------

The six-input linear model uses the same corrections, covariates and training windows as the demand forest, with an intercept and training-only median imputation. Its 2014–2026 MAE was 19.22 cm. The fixed six-input forest achieved 7.51 cm, slightly below the selected forest’s 7.78 cm. The paired reduction for the selected versus the fixed forest was −0.27 cm, with a descriptive 95% interval of −1.12 to 0.60 cm. The advantage over the minimum-based rule does not establish that tuning improved the six-input model.

| Validation scores omitted | Selected model | Predictor set |
| --- | --- | --- |
| None | RF049 | Demand |
| 1994–1998 | RF083 | Regional |
| 1999–2003 | RF086 | Regional |
| 2004–2008 | RF013 | Local |
| 2009–2013 | RF013 | Local |

The notebook reapplies the one-standard-error rule after omitting one block of scores at a time. All archived training windows stay fixed. The original selection clears its threshold by only 0.014 cm. The model choice is sensitive to which years receive weight.

| Annual target | End year | Rule MAE (cm) | RF049 MAE (cm) | Reduction |
| --- | ---: | ---: | ---: | ---: |
| Equal weight per reading | 2025 | 9.58 | 7.39 | 22.90% |
| Equal weight per day | 2025 | 10.17 | 8.63 | 15.07% |
| Equal weight per reading | 2026 | 9.50 | 7.78 | 18.11% |
| Equal weight per day | 2026 | 10.23 | 9.07 | 11.35% |

Table 6 averages elevations on a daily grid after linear interpolation between readings available by the end of each year. The last value carries forward through 31 December. The sensitivity run keeps the sampled minima and RF049 settings, recalculates all historical offsets and refits through 2013. The ten-year offset changes from 0.445 to 0.450 m. No annual outcome after 2013 enters a fit.

Table 7 defines signed error as predicted minus gauge-based net storage loss. Let U be the magnitude of an underestimate, O the magnitude of an overestimate. The last three rows below are annual mean scores, in weighted million m³ equivalents. Lower scores are preferred.

| 2014–2026 | Rule | RF049 |
| --- | ---: | ---: |
| Mean signed error (Mm³) | −24.73 | +16.02 |
| Years underestimated | 9/13 | 4/13 |
| Largest underestimate (Mm³) | 160.17 | 80.82 |
| Largest overestimate (Mm³) | 86.68 | 130.14 |
| U + O | 56.76 | 46.49 |
| 2U + O | 97.51 | 61.73 |
| U + 2O | 72.78 | 77.75 |

With a unit shortfall penalty the scores coincide at an excess penalty of approximately 1.674. Above this ratio the simple rule scores lower on these 13 years. The penalties are illustrative. A manager would need to specify feasible allocations, delivery timing and defensible costs in advance. The dated 1 January 2016 to 1 January 2017 storage change was 737.05 Mm³, while consecutive annual means implied 675.03 Mm³. These quantities answer different planning questions.

Recovery stress tests
---------------------

Table 8 estimates mean annual net additions (Mm³/year) to restore 12.89 m over three time horizons. The middle row uses a separate elevation-only forest trained on 37 transitions through 2013. The outer rows impose the smallest and largest observed annual declines of 2014–2026. These paths are scenarios, with no projection of RF049 across multiple years.

| Assumed continuing decline (m/year) | 10 years | 20 years | 30 years |
| --- | ---: | ---: | ---: |
| 0.8300 | 1,264.82 | 880.12 | 751.89 |
| 1.1002 | 1,425.42 | 1,040.91 | 912.73 |
| 1.3500 | 1,573.76 | 1,189.42 | 1,061.30 |

The primary conversion uses the two latest satellite scenes (2014 and 2022) after forecasting. Fitting a linear curve to all five scenes by ordinary least squares changes the two compensation MAEs to 56.58 and 46.35 Mm³. The central 20-year net mean becomes 1,037.23 Mm³/year. The two geometry fits share data. Interventions would require explicit treatment of mixing, salinity, evaporation and delivery losses.

Where to find the revised outputs
---------------------------------

The [results bundle](Dead_Sea_Journal_Outputs.zip?raw=true) includes an offline report, main Tables 1–8, Figures 1–2, supplementary Tables S1–S5 and Figure S1. Its diagnostics folder includes selection_stability.csv, ols_validation.csv, ols_fits.json, ols_test.csv, daily_targets.csv, daily_forecasts.csv, sampling_sensitivity.csv, RF049_vs_fixed_demand.csv, planning_errors.csv, planning_summary.csv, penalty_sensitivity.csv, calendar_year_check.csv, recovery_stress_paths.csv, recovery_sensitivity.csv, five_image_geometry.csv and geometry_sensitivity.csv. The main analysis and all exploratory calculations are in the notebook.

The supplement provides annual forecasts (S1), paired intervals (S2), monthly errors (S3 and Figure S1), annual storage equivalents (S4) and the full 20-year scenario (S5).

Files to inspect
----------------

| Files | Contents |
| --- | --- |
| [Gauge readings](dead_sea_gauge.csv) · [Annual statistics](annual.csv) | 696 dated observations from October 1976 through December 2026. Elevations are in metres relative to sea level. |
| [Monthly data](Dead_Sea_Monthly_Data.csv) | 603 calendar months, of which 553 have gauge observations. The panel is aligned to the observation month. Forecasting requires lagged inputs. |
| [Protocol](protocol.txt) · [Validation scores](validation_scores.csv) · [Saved choices](selection.json) | Search space, validation blocks, controls, selection rule, model settings and input checksums. |
| [Annual forecasts](primary_forecasts.csv) · [Scores](scores.csv) · [Monthly forecasts](monthly_predictions.csv) | Annual elevations, declines, absolute errors and comparisons. The one-month experiment is separate. |
| [Water balance](water.csv) · [Recovery scenarios](recovery.csv) | Estimated net volumes in million cubic metres. Holding the level offsets a decline. Reversing it offsets the decline and adds an equal rise. These are lake storage estimates. Conveyance losses would require separate estimates. |
| [Source key](source_key.csv) · [Complete archive](Dead_Sea_RF_Replication.zip?raw=true) | Source links, coverage notes, inputs, historical and test partitions, Python scripts, pinned dependencies and original analytical results. |

Verify the saved results
------------------------

Download the replication ZIP linked above and open a terminal in the download folder. Use Python 3.12 in a fresh virtual environment.

```sh
python -m zipfile -e Dead_Sea_RF_Replication.zip .
cd replication
python -m pip install -r requirements.txt
python verify.py
```

The outer SHA256SUMS.txt covers the ZIP. The inner replication/SHA256SUMS.txt covers the 81 archived files. To check the files before rerunning the analysis on a system with sha256sum, run `sha256sum -c SHA256SUMS.txt` inside the extracted replication directory.

Reproduce the original archived analysis
-----------------------------------------

Run the following commands from the extracted replication directory after installing the dependencies. The archived observations are sufficient for an offline run. The selection step fits the models and creates a local cache for the test step.

```sh
python data/aggregate.py
python data/evaporation_proxy.py
python kinneret/aggregate.py
python monthly_panel.py
python split.py
python select_rf.py
python test.py
python secondary.py
python verify.py
```

These terminal commands reproduce the original archived analysis. Run the revised notebook through the export section for the linear comparator, additional diagnostics, manuscript tables, supplement and report. The archive's README.txt explains column names, the model key, units and additional checks.

Sources and attribution
-----------------------

The [Israel Water Authority](https://data.gov.il/he/datasets/water_authority/https-www-data-gov-il-dataset-683/823479b4-4771-43d8-9189-6a2a1dcaaf10) provides the dated lake levels. The [Amman Airport series](https://en.tutiempo.net/climate/ws-402700.html) supplies regional meteorological observations. Reference evapotranspiration is a proxy for atmospheric demand. The [area study](https://doi.org/10.3390/w18131537) informs the volume calculations.

The Lower Jordan discharge subset uses data from N. Hillel, S. Geyer, T. Licha, S. Khayat, J. B. Laronne and C. Siebert (2020), [PANGAEA](https://doi.org/10.1594/PANGAEA.919104), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Date and discharge were extracted and aggregated by month. Missing values were left blank.

[Sharieh et al. (2018)](https://doi.org/10.1109/CSIT.2018.8486191) modelled canal compensation and long-term levels. [Hamadneh (2020)](https://doi.org/10.4018/IJSIR.2020070102) examined neural network projections. Here each annual forecast is assessed against an explicit minimum-based benchmark. The targets and horizons differ from earlier work. For bathymetry and the physical response to new inflow, see [Hall (1996)](https://doi.org/10.1016/S0040-1951(96)00189-8) and the [2011 Dead Sea Study](https://www.gov.il/BlobFolder/reports/gavrieli-et-al-report-2011/he/report_final-GSI-10-2011.pdf).

See data/lake_notes.txt, data/weather_sources.txt, data/COVERAGE.txt, data/source_key.csv and the station folders in the ZIP for the full provenance, coverage and limitations. Original providers retain their applicable rights.
