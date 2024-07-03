# Overview of inputs needed for OpenGHG inversions

Once OpenGHG inversions [is installed](https://github.com/openghg/openghg_inversions?tab=readme-ov-file#installation-and-setup) we need to prepare the required inputs to the model.

## Atmospheric measurements

The first thing we need to get ready is the measurements of the gas of interest. It is these measurements that will inform the inversion framework.

The measurements should be prepared using [OpenGHG](https://openghg.org/). This will ensure that they are in the correct format to be read by OpenGHG inversion. Once the measurement data has been sourced, it can be prepared in the correct fashion using the tutorial [here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_observation_data.html).

## Footprints, boundary conditions and _a priori_ flux

If unfamiliar with the terms footprints, boundary conditions and _a priori_ flux, it may be best to first read the [conceptual introduction](https://github.com/openghg/openghg_inversions/wiki/A-Conceptual-Introduction) to OpenGHG inversions.

These inputs will be standardised using OpenGHG for use in OpenGHG inversions. General information on standardising spatial data using OpenGHG can be found [here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html).

### Footprints

Footprints must be generated using some form of atmospheric transport model (usually a Lagrangian Particle Dispersion Model, LPDM). OpenGHG and OpenGHG inversions do not facilitate the generation of the footprints themselves but allows the standardisation of footprints into a common format. If you are do not currently have footprints available, some commonly used LPDMs that have been used are [NAME](https://www.metoffice.gov.uk/research/approach/modelling-systems/dispersion-model), [FLEXPART](https://www.flexpart.eu/) and [STILT](https://stilt-model.org/). 

Information about standardising footprints for OpenGHG and OpenGHG inversion is available [here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#footprints).

### Boundary conditions

Boundary conditions contain _a priori_ estimates of the atmospheric mole fraction at the edges of the spatial domain. These are currently estimated as part of the inversion framework.

The boundary conditions are curtains, spanning the vertical and horizontal boundaries of the domain. They can be taken from other assimilation models (e.g., the [CAMS product from ECMWF](https://www.ecmwf.int/en/research/climate-reanalysis/cams-reanalysis)) or some other prediction model or method.

The boundary conditions must also be [standardised using OpenGHG](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#boundary-conditions) for use in OpenGHG inversions.

###  _A priori_ Flux/Emissions



