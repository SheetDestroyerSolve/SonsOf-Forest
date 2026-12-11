# SonsOf-Forest

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-dc2626?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0f766e?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-e11d48?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-b45309?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

SonsOf-Forest is a high‑performance, cross‑platform simulation engine designed to model forest ecosystems and their dynamic interactions. It provides a comprehensive suite of tools for researchers, ecologists, game developers, and environmental planners who need accurate, scalable, and reproducible forest models. The repository contains the core engine, a modular plugin system, a suite of example scenarios, and a robust set of unit tests that validate every component of the simulation pipeline.

---

## Overview

The forest ecosystem is a complex web of biotic and abiotic processes. SonsOf‑Forest captures these processes through a physics‑based approach that integrates:

- **Plant growth dynamics** – photosynthetic rates, respiration, allocation of resources, and seasonal phenology.
- **Carbon and nitrogen cycling** – soil organic matter decomposition, litterfall, root exudation, and atmospheric fluxes.
- **Disturbance regimes** – fire, windthrow, pest outbreaks, and anthropogenic interventions such as logging or afforestation.
- **Landscape connectivity** – spatially explicit representation of terrain, topography, and hydrology that influence seed dispersal and water balance.
- **Climate interactions** – coupling with climate models to account for temperature, precipitation, and CO₂ concentration changes over time.

The engine is written in C++17 for performance-critical core routines, while the high‑level orchestration, configuration, and visualization layers are implemented in Python 3.10+. This combination delivers both speed and ease of use. A RESTful API is exposed for integration with external GIS tools and web services. All code is open‑source under the MIT license, encouraging collaboration and extension.

---

## Key Features

- **Modular architecture** – plug in new vegetation types, disturbance modules, or soil models without touching the core.
- **Spatially explicit simulation** – raster‑based grids, vector‑based layers, and adaptive mesh refinement for large landscapes.
- **Multi‑scale temporal integration** – daily, monthly, or annual time steps with adaptive sub‑cycling for rapid processes.
- **Realistic disturbance modules** – fire spread algorithms based on fuel moisture and wind, windthrow probability maps, and pest outbreak dynamics.
- **Carbon accounting** – net ecosystem exchange (NEE), gross primary productivity (GPP), and ecosystem respiration (ER) computed per pixel.
- **Extensive validation** – benchmark datasets from MODIS, FLUXNET, and LiDAR campaigns included in the tests.
- **User‑friendly configuration** – YAML files with schema validation and auto‑completion in IDEs.
- **Interactive visualisation** – built‑in web dashboard using Plotly Dash, supporting 3D terrain rendering and time‑series exploration.
- **Cross‑platform support** – binaries for Windows, macOS, and Linux; Docker images for reproducible deployments.
- **Continuous integration** – GitHub Actions run unit, integration, and performance tests on every push.
- **Documentation generator** – Sphinx‑based docs that include API references, tutorials, and a troubleshooting guide.

---

## Configuration

### 1. Global Settings

Create a `config.yaml` file in the project root. The file is parsed by the `ConfigParser` module, which validates against the provided JSON schema (`config_schema.json`). Example:

```yaml
simulation:
 start_date: "2025-01-01"
 end_date: "2025-12-31"
 time_step: "daily"

environment:
 climate_file: "data/climate/ERA5_2025.nc"
 soil_file: "data/soil/soil_map.tif"
 terrain_file: "data/terrain/elevation.tif"

output:
 directory: "results/2025"
 format: "netcdf"
 variables:
    - "biomass"
    - "carbon_flux"
    - "soil_moisture"
```

### 2. Vegetation Parameters

Under `vegetation/`, place a separate YAML file for each species or functional group. Example for a coniferous stand:

```yaml
species: "Picea_abies"
parameters:
 max_height: 40.0 # meters
 leaf_area_index: 5.0
 photosynthesis:
    Vcmax: 55.0
    Jmax: 120.0
 phenology:
    leaf_out: 60          # day of year
    leaf_fall: 300
```

### 3. Disturbance Modules

Each disturbance type has its own configuration block. For fire:

```yaml
disturbance:
 fire:
    ignition_probability: 0.02
    spread_speed: 0.5         # km/h
    fuel_moisture_threshold: 0.3
```

### 4. Advanced Settings

Optional advanced settings include:

- **Adaptive time‑stepping** – enable `adaptive_time_step: true` to allow the engine to automatically refine the step size during rapid events.
- **Parallel execution** – set `threads: 8` to leverage multi‑core CPUs.
- **Logging** – `log_level: DEBUG` for verbose output; `log_file: logs/run.log`.

---

## Usage Steps

### 1. Install Dependencies

```bash
# Python dependencies
pip install -r requirements.txt

# C++ build tools
# On Debian/Ubuntu
sudo apt-get update && sudo apt-get install -y build-essential cmake libboost-all-dev

# On macOS
brew install cmake boost
```

### 2. Build the Engine

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

The executable `sons_of_forest` will appear in `build/bin`.

### 3. Prepare Data

Place all spatial datasets (climate, soil, terrain) in the `data/` directory following the paths specified in `config.yaml`. Ensure files are in NetCDF or GeoTIFF format and share the same coordinate reference system (CRS 4326 or 3857).

### 4. Run the Simulation

```bash
./sons_of_forest --config ../config.yaml
```

The engine will output NetCDF files in the directory specified under `output.directory`. Each file contains the variables listed in the config.

### 5. Visualise Results

```bash
python scripts/dashboard.py --data results/2025
```

This launches a local web server at `http://localhost:8050`. Use the interactive widgets to explore spatial layers, time‑series plots, and summary statistics.

### 6. Extend with Plugins

To add a new disturbance module, create a folder under `plugins/` with the following structure:

```
plugins/
└── my_fire_module/
    ├── __init__.py
    ├── fire_module.cpp
    └── fire_module.h
```

Compile the plugin with:

```bash
cmake -Bbuild_plugin -Hplugins/my_fire_module -DCMAKE_BUILD_TYPE=Release
make -C build_plugin
```

Then add the plugin path in `config.yaml`:

```yaml
plugins:
 - "plugins/my_fire_module/libfire_module.so"
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Engine crashes on startup** | Missing or corrupted data files | Verify file paths in `config.yaml`; run `gdalinfo` on each file to confirm integrity. |
| **Unexpected zero biomass values** | Phenology parameters set incorrectly | Check `leaf_out` and `leaf_fall` dates; ensure they are within the simulation period. |
| **High memory usage** | Adaptive time‑stepping enabled on a very large grid | Disable `adaptive_time_step` or reduce grid resolution. |
| **Missing output variables** | Variables not listed under `output.variables` | Add the desired variable name or ensure the module producing it is enabled. |
| **Docker image fails to start** | Incompatible base image or missing libraries | Use the provided `Dockerfile` and rebuild: `docker build -t sons_of_forest .` |

### Common Log Messages

- `INFO: Simulation started for 2025-01-01 to 2025-12-31`
- `WARN: Fuel moisture below threshold at cell (12, 34); fire not ignited`
- `ERROR: Cannot open climate file 'data/climate/ERA5_2025.nc'` – check permissions and file existence.

If you encounter an unlisted issue, open a GitHub issue with the full log output and a minimal reproducible example.

---
