This page may serve developers from different background and with different goals on [pvlib-python](https://github.com/pvlib/pvlib-python) to define priorities and requirements for the [Roadmap](https://github.com/pvlib/pvlib-python/wiki/Roadmap).

After some time of editing, this page could be moved over to the documentation.

# Derived scope

TODO.

# Use cases for pvlib

Please add your use case along with requirements, links to issues or papers etc.

## System modelling

### Rationale

The basic task of a PV library: simulate the performance from radiation and single cell to grid connection point.

### Requirements

* Open

    * [meta: add Shading, Soiling, and Reflection Losses](https://github.com/pvlib/pvlib-python/issues/61)

### Implementation

* [Issue 84: Created a tutorial with system losses and multiple strings.](https://github.com/pvlib/pvlib-python/pull/88)

## Forecasting

### Rationale

develop open source solar power forecasting tools based on pvlib python and US weather models.

### Requirements

* [add forecasting tools to pvlib](https://github.com/pvlib/pvlib-python/issues/86)


## Comparison of design variants

### Rationale

Unlike ready-made simulation software which is great for standard task, [pvlib-python](https://github.com/pvlib/pvlib-python) offers the advantage to gain insight in each and every step of the simulation. This makes it easy to compare options (e.g. different input data), design variants (e.g. different angles), etc.

### Requirements

* [add a io module](https://github.com/pvlib/pvlib-python/issues/29) for comparison of different input data sets
* optimisation functions for tilt angle, orientation depending on demand, shadow angle, losses
* quickly draw plots [heatmaps](https://beopt.nrel.gov/sites/beopt.nrel.gov/files/images/feat_dview_dmap.png), [distributions and other plots](https://beopt.nrel.gov/downloadDView)
* parameter sensitivity plots and tables (using statsmodels & seaborn?)

## Performance evaluation

### Rationale

Validate power output and energy production of a PV plant to identify failures or under-performance.

### Requirements

## Performance evaluation

### Rationale

Validate power output and energy production of a PV plant to identify failures or under-performance.

### Requirements

* IO of monitoring system data
* Quality check (QC) of acquired data

    * radiation values
    * inverter values

* External radiation data from providers
* Calculation of radiation on module plane
* Calculation of potential energy as reference or guarantee benchmark
* Draw a balance and determine over-/under-performance
