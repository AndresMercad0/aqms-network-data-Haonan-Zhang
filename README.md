# AQMS Network Dataset (CSV)

This repository contains **CSV** files with **RAW** data from an air quality monitoring node network.
Its purpose is to facilitate access, interpretation and reuse of these data with the minimum essential context.

- Access the CSV files
- Interpret what each column represents
- Reuse the data with the minimum necessary context

## Data folder

CSV files are stored in:

`data/raw/`

Filename convention:

`data/raw/<node_id>_AllRawData_<first>_to_<last>.csv`

## CSV format

- Each file is a **wide** CSV: one row per timestamp, variables as columns.
- The `time` column is **ISO 8601** with an offset, e.g. `2026-01-03T23:24:44+00:00`.
- Timestamps are in **UTC** (`+00:00`) and can be converted to any time zone.
- Empty strings (`""`) may appear if a sensor did not report at that timestamp.

## Data dictionary

Column definitions, units and sensor notes are available in:

- `DATA_DICTIONARY.md`

## Important notes (RAW != concentration)

Several columns are **raw signals** (e.g. `*_raw_counts`, `ozone_adc_counts`, `voc_raw_ticks`).
These signals are **not** concentrations (no ppm/ppb/µg/m³) and typically require calibration/modelling.

## Quick use

### Load in Python

```python
import pandas as pd

df = pd.read_csv("data/raw/node_1_AllRawData_...csv")
df["time"] = pd.to_datetime(df["time"], utc=True)
```

### Key variable columns

- `co_raw_counts`, `no2_raw_counts`
- `ozone_adc_counts`, `ozone_voltage_V`
- `temperature_degC`, `humidity_rh_percent`
- `voc_raw_ticks`, `voc_index`
- `particles_pm2_5_ug_m3`, `particles_pm10_ug_m3`

Exact definitions (sensor, unit, meaning) are available in `DATA_DICTIONARY.md`.

### Node metadata columns (tags)

- `node_id`, `location`, `specific_location`, `location_type`, `environment`, `latitude`, `longitude`

## How these CSV files were generated (summary)

- Raspberry Pi based nodes read sensors via I2C/ADC.
- Each reading is stored in InfluxDB with UTC timestamps.
- This repository contains CSV exports (one per node).

## Limitations

- Several columns are **RAW** signals: they do not represent concentrations without calibration.
- Missing values may occur due to sensor retries, faults, or connectivity issues.
