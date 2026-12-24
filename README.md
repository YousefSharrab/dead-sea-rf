Forecasting Dead Sea Water-Level Decline and Quantifying Water Compensation Requirements Using Random Forest Residual Learning
==============================================================================================================================

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YousefSharrab/dead-sea-rf/blob/main/Dead_Sea_RF_Colab.ipynb) · [View the executed notebook](Dead_Sea_RF_Colab.ipynb) · [Download the tables, figures and report](Dead_Sea_Journal_Outputs.zip?raw=true)

Reproduce the journal in Google Colab
-------------------------------------

Open the notebook and choose Runtime → Run all on a CPU runtime. It verifies the [archived inputs](https://github.com/YousefSharrab/dead-sea-rf/tree/8fee05880d375a940589f001596ab975135a42e1), reconstructs the historical and test records, refits the 108 candidates and three controls, then reproduces all 10 journal tables and 3 figures. The data and model code remain pinned to revision `8fee058` so the calculation uses the exact snapshot cited in the paper.

The final checks compare 15 archived result files, 454 table cells and 76 plotted values, then validate the compensation calculations for both evaluation periods. The notebook builds `Dead_Sea_Journal_Outputs.zip` with an offline HTML report, CSV tables and chart data, PNG and PDF figures, diagnostics and verification records. You can inspect the saved outputs on GitHub without running the notebook. The original Python scripts and data are in the replication archive below.

[Download the complete replication archive](Dead_Sea_RF_Replication.zip?raw=true) · [View the search protocol](protocol.txt) · [Inspect annual forecasts](primary_forecasts.csv) · [Check the archive digest](SHA256SUMS.txt)

This repository contains the observations, Python scripts and saved results for a study of annual Dead Sea water levels. The snapshot is dated 23 December 2026. The archive preserves the directory structure the scripts use. The tables on this page are copies for browsing.

Study design
------------

The annual target is the mean of the dated gauge readings in each year. The reference forecast subtracts a historical median offset of 0.445 m from the preceding year's lowest recorded level. The Random Forest estimates a correction using four gauge variables and two indicators of atmospheric demand.

Training, imputation, chronological validation and model selection used only observations through 2013. The search evaluated 108 configurations in four successive five-year validation blocks from 1994 through 2013. For each test year from 2014 through 2026, the inputs advance through the preceding December while the fitted model remains fixed. Earlier exploratory analyses had examined the test years, so the evaluation is retrospective.

The selected six-input forest (RF049) reduced mean absolute error from 9.50 cm to 7.78 cm over 13 annual forecasts. The relative reduction was 18.11%. It had the smaller error in six of the 13 years. The uncertainty interval for the mean paired improvement includes zero. The 2026 mean is provisional because the last reading was on 1 December 2026, with 12 readings in nine months. The [score table](scores.csv) also reports results through 2025.

Water compensation accuracy
---------------------------

Table 9 converts the minimum-based forecast and the selected Random Forest forecast to net volumes needed to hold the preceding year's mean. The reference is the volume inferred from observed levels. All three calculations share the same area curve. They estimate changes in storage. Actual deliveries were not measured. The analysis uses the full-precision values in [water.csv](water.csv).

| Test years | Rule MAE (Mm³) | RF049 MAE (Mm³) | Mean gain (Mm³) | Reduction | Forest wins | 95% interval for gain (Mm³) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2014–2025 | 57.36 | 44.30 | 13.06 | 22.77% | 6/12 | −8.21 to 27.13 |
| 2014–2026 | 56.76 | 46.49 | 10.27 | 18.09% | 6/13 | −8.92 to 25.50 |

Both descriptive intervals include zero. Each uses 20,000 circular three-year block resamples with seed 20261223. Omitting 2017 and 2025 from the 13-year retrospective comparison reverses the ranking. The remaining years give MAEs of 45.33 Mm³ for the rule and 47.20 Mm³ for RF049. All years remain in the main analysis. The 2026 result is provisional.

[Annual compensation errors](compensation_errors.csv) · [Both test windows and sensitivity results](compensation_mae.csv)

The notebook calculates these summaries after Table 9, then estimates recovery requirements over 10, 20 and 30 years. The supplemental CSVs are also in the diagnostics directory of the [output bundle](Dead_Sea_Journal_Outputs.zip?raw=true). The original training protocol and archived forecasts remain unchanged.

Files to inspect
----------------

| Files | Contents |
| --- | --- |
| [Gauge readings](dead_sea_gauge.csv) · [Annual statistics](annual.csv) | 696 dated observations from October 1976 through December 2026. Elevations are in metres relative to sea level. |
| [Monthly data](Dead_Sea_Monthly_Data.csv) | 603 calendar months, of which 553 have gauge observations. The panel is aligned to the observation month. Forecasting requires lagged inputs. |
| [Protocol](protocol.txt) · [Validation scores](validation_scores.csv) · [Saved choices](selection.json) | Search space, validation blocks, controls, selection rule, model settings and input checksums. |
| [Annual forecasts](primary_forecasts.csv) · [Scores](scores.csv) · [Monthly forecasts](monthly_predictions.csv) | Annual elevations, declines, absolute errors and comparisons. The one-month experiment is separate. |
| [Water balance](water.csv) · [Recovery scenarios](recovery.csv) | Estimated net volumes in million cubic metres. Holding the level offsets a decline. Reversing it offsets the decline and adds an equal rise. These are lake storage estimates. Conveyance losses would require separate estimates. |
| [Source key](source_key.csv) · [Complete archive](Dead_Sea_RF_Replication.zip?raw=true) | Source links, coverage notes, inputs, historical and test partitions, Python scripts, pinned dependencies and all saved tables. |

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

Reproduce the analysis
----------------------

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

For the additional compensation MAE calculations, run the notebook through the cells following Table 9. The archive's README.txt explains column names, the model key, units and additional checks.

Sources and attribution
-----------------------

The [Israel Water Authority](https://data.gov.il/he/datasets/water_authority/https-www-data-gov-il-dataset-683/823479b4-4771-43d8-9189-6a2a1dcaaf10) provides the dated lake levels. The [Amman Airport series](https://en.tutiempo.net/climate/ws-402700.html) supplies regional meteorological observations. Reference evapotranspiration is a proxy for atmospheric demand. The [area study](https://doi.org/10.3390/w18131537) informs the volume calculations.

The Lower Jordan discharge subset uses data from N. Hillel, S. Geyer, T. Licha, S. Khayat, J. B. Laronne and C. Siebert (2020), [PANGAEA](https://doi.org/10.1594/PANGAEA.919104), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Date and discharge were extracted and aggregated by month. Missing values were left blank.

See data/lake_notes.txt, data/weather_sources.txt, data/COVERAGE.txt, data/source_key.csv and the station folders in the ZIP for the full provenance, coverage and limitations. Original providers retain their applicable rights.
