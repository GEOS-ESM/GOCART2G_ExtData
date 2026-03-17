# GOCART2G_ExtData

## Overview

This repository contains the ExtData (External Data) configuration YAML files for the **GOCART2G** (Goddard Chemistry Aerosol Radiation and Transport, 2nd Generation) model components. 

These configuration files define the file paths, variables, and properties for external emissions, climatologies, and other data dependencies required by the various GOCART aerosol subcomponents within the GEOS modeling system.

Previously hosted directly alongside the source code in the main `GOCART` repository, these configurations are now maintained here independently. This decoupling makes it easier to update file paths and parameters without needing to modify and track the core model source code.

## Directory Structure

The YAML configurations are organized by experiment type:

- **`OPS/`**: Standard/Operational configurations. These are the default configurations used for forward-processing and typical data-assimilation runs.
- **`AMIP/`**: Configurations tailored specifically for AMIP (Atmospheric Model Intercomparison Project) simulations.

*Included subcomponents:*
- `CA2G`: Carbonaceous Aerosols
- `DU2G`: Dust
- `NI2G`: Nitrates
- `SS2G`: Sea Salt
- `SU2G`: Sulfates

## Installation

This repository utilizes CMake to install the configurations alongside the GEOS model build. During the `make install` phase, the YAML files are distributed as follows:

- Files in `OPS/` are installed to `<install_prefix>/etc/`
- Files in `AMIP/` are installed to `<install_prefix>/etc/AMIP/`
