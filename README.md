# ENSO Niño 3.4 Index from CESM2 Climate Model Data

This repository contains a Python/Google Colab workflow to compute and visualize the **Niño 3.4 Index** using **sea surface temperature (SST)** data from the **CESM2 climate model**.

## Overview

The notebook:
- loads CESM2 SST and grid-cell area data
- selects the Niño 3.4 region in the equatorial Pacific
- computes monthly climatology and SST anomalies using Xarray
- calculates the area-weighted Niño 3.4 index
- applies a rolling mean to smooth the signal
- visualizes El Niño and La Niña phases in a time-series plot

## Tools Used

- Python
- Xarray
- Matplotlib
- Google Colab

## Dataset

- CESM2 sea surface temperature data
- CESM2 grid-cell area data

## Purpose

This repository was created as part of a computational climate science teaching demonstration on calculating the Niño 3.4 Index from climate model output.
