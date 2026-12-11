# Met Council Network Wrangler

> **NOTE:** This repository is currently under development and is not yet in a fully functional state. Please check back for future updates.

## Overview

Met Council Wrangler is a Python package developed to assist with Met Council network creation and management. The Council's network approach uses the following open-source packages:

- **[Ranch](https://github.com/wsp-sag/ranch):** Creates travel model-ready networks from OpenStreetMap and GTFS feeds.
- **[Network Wrangler](https://github.com/network-wrangler/network_wrangler):** Provides network and scenario management and defines edits through Project Cards.
- **[Project Card](https://github.com/network-wrangler/projectcard):** Defines the project card standard, schema, and validation.
- **[Cube Wrangler](https://github.com/network-wrangler/cube_wrangler):** Converts Network Wrangler networks to and from Cube format.
- **Met Council Wrangler (this repository):** Council-specific parameters and variables, centroid connector integration, and other network utilities.
- **[Project Card Registry](https://github.com/Metropolitan-Council/project_card_registry):** Council-specific web database for reconciling new node-numbering conflicts across concurrent project coding.

## Structure

The repository contains the Python package `met_council_wrangler`, with Council-specific roadway and transit parameters and methods:

- `met_council_wrangler/metcouncil_parameters.py`: Parameters (projection, county lookups, etc.) specific to the Council model.
- `met_council_wrangler/metcouncil_roadway.py`: Methods for creating roadway network variables.
- `met_council_wrangler/metcouncil_transit.py`: Methods for creating transit network variables.
- `metcouncil_data/`: Reference data (area types, counts, counties, lookups, TAZs, etc.) used to build Council networks.
- `examples/`: Example Cube and GTFS-based inputs that demonstrate workflows.
- `notebooks/`: Notebooks that illustrate project card creation and version workflows.
- `tests/`: Unit tests.

## Installation

Met Council Wrangler uses [uv](https://docs.astral.sh/uv/) to manage the Python version,
virtual environment, and package dependencies. Python 3.10 or newer is required.

### Install uv

If uv is not installed, run the official installer in PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify the installation with `uv --version`. If PowerShell cannot find uv, restart the
terminal. On macOS or Linux, follow the
[official uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/).

### User installation from an official release

Once Met Council Wrangler is available as an official release on PyPI, create a uv project:

```powershell
mkdir met_council_wrangler_env
cd met_council_wrangler_env
uv init --python 3.10
```

Then install Met Council Wrangler and its dependencies with one command:

```powershell
uv add met-council-wrangler
# if network-wrangler is a prerelease
# uv add met-council-wrangler --prerelease=allow
```

### Developer installation from source

To work on Met Council Wrangler, clone the repository and synchronize its locked
environment:

```powershell
git clone https://github.com/Metropolitan-Council/met_council_wrangler.git
cd C:\path\to\met_council_wrangler
uv sync
```

The project and its dependencies are installed in the repository's `.venv`. Because the
project is installed in editable mode, changes in the cloned source are immediately available.

Either installation option also installs the Met Council Wrangler dependencies, including:

* Network Wrangler
* Project Card
* Cube Wrangler
* Additional dependencies required by these packages

## Typical Usage

Flowcharts and notebooks in [docs/index.md](docs/index.md) illustrate the following typical use cases:

1. Network Creation
2. Creating a Cube Network
3. Creating a Project Card from a Cube Log File
4. Creating a Project Card from Two Cube LIN Files

## More Information

Contact Rachel Wiken with Network Wrangler questions (rachel.wiken@metc.state.mn.us). 

Contact Dennis Farmer (dennis.farmer@metc.state.mn.us) at the Metropolitan Council for questions regarding the overall model.

Cube Voyager can be purchased from [Bentley](https://www.bentley.com/en/products/product-line/mobility-simulation-and-analytics/cube-voyager).

More information about ActivitySim can be found on the [ActivitySim website](https://activitysim.github.io/).

<img role="img" aria-label="Metropolitan Council logo" src="main-logo.png" alt="Metropolitan Council logo" style="max-width: 50%; display: block; margin: 0 auto; box-sizing: content-box;background-color: transparent;">