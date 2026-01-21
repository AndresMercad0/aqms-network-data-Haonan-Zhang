# Data Dictionary
 
 This document describes the meaning of the columns in the CSV files under `data/raw/`.
 
 ## Files
 
 - `data/raw/<node_id>_AllRawData_<first>_to_<last>.csv`
 
 ## Time format
 
 - **Column**: `time`
 - **Format**: ISO 8601 with offset (e.g. `2026-01-03T23:24:44+00:00`)
 - **Time zone**: UTC (`+00:00`)
 
 ## Metadata columns (tags)
 
 These columns describe the node and its location. They are typically constant within a given file.
 
 | Column | Type | Description |
 | --- | --- | --- |
 | `node_id` | string | Node identifier (e.g. `node_1`). |
 | `location` | string | General site (e.g. `QMUL`). |
 | `specific_location` | string | Sub-location (e.g. `Stefan's office`). |
 | `location_type` | string | Location type (e.g. `Outdoor`). |
 | `environment` | string | Qualitative environment description. |
 | `latitude` | float/string | Latitude (WGS84). |
 | `longitude` | float/string | Longitude (WGS84). |
 
 ## Variable columns (sensors)
 
 ### Temperature and humidity
 
 | Column | Unit | Sensor | Type | Description |
 | --- | --- | --- | --- | --- |
 | `temperature_degC` | °C | SHT45 | float | Air temperature. |
 | `humidity_rh_percent` | %RH | SHT45 | float | Relative humidity. |
 
 ### Particulate matter (mass)
 
 | Column | Unit | Sensor | Type | Description |
 | --- | --- | --- | --- | --- |
 | `particles_pm2_5_ug_m3` | µg/m³ | SPS30 | float | PM2.5 mass concentration (mass density). |
 | `particles_pm10_ug_m3` | µg/m³ | SPS30 | float | PM10 mass concentration (mass density). |
 
 ### VOC
 
 | Column | Unit | Sensor | Type | Description |
 | --- | --- | --- | --- | --- |
 | `voc_raw_ticks` | (raw) | SGP40 | int | Raw sensor signal (internal code/ticks). Not a concentration. |
 | `voc_index` | (index) | SGP40 | int | Dimensionless index (higher = higher VOC load per the algorithm). |
 
 ### O3 (ozone) — raw signal
 
 | Column | Unit | Sensor | Type | Description |
 | --- | --- | --- | --- | --- |
 | `ozone_adc_counts` | (raw) | MQ131 + ADS1115 | int | ADC counts (ADS1115) reading the analogue sensor. Not ppb/µg/m³. |
 | `ozone_voltage_V` | V | MQ131 + ADS1115 | float | Voltage associated with `ozone_adc_counts`. |
 
 ### CO and NO2 — raw signal
 
 | Column | Unit | Sensor | Type | Description |
 | --- | --- | --- | --- | --- |
 | `co_raw_counts` | (raw) | MGSv2 | int | Raw reading from the CO channel. Not ppm/ppb. |
 | `no2_raw_counts` | (raw) | MGSv2 | int | Raw reading from the NO2 channel. Not ppm/ppb. |
 
 ## Important notes
 
 - Several columns are **RAW**: they can be used as input for calibration/modelling, but they do not directly represent concentrations.
 - Empty values may appear if a sensor did not report at a given timestamp.
