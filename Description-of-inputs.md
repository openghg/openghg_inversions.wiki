# Overview of inputs needed for OpenGHG inversions

Once OpenGHG inversions [is installed](https://github.com/openghg/openghg_inversions?tab=readme-ov-file#installation-and-setup) we need to prepare the required inputs to the model. If running an inversion in a new domain, there may be additional steps required to do this. 

## Atmospheric measurements

The first thing we need to get ready is the measurements of the gas of interest. It is these measurements that will inform the inversion framework.

The measurements should be prepared using [OpenGHG](https://openghg.org/). This will ensure that they are in the correct format to be read by OpenGHG inversion. Once the measurement data has been sourced, it can be prepared in the correct fashion using the tutorial [here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_observation_data.html).

## Footprints, boundary conditions and _a priori_ flux

If unfamiliar with the terms footprints, boundary conditions and _a priori_ flux, it may be best to first read the [conceptual introduction](https://github.com/openghg/openghg_inversions/wiki/A-Conceptual-Introduction) to OpenGHG inversions.
These inputs will be standardised using OpenGHG for use in OpenGHG inversions. The standardised input data is added to an [object store](https://en.wikipedia.org/wiki/Object_storage). General information on standardising spatial data using OpenGHG can be found [here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html).

All these files must be on the same spatial domain, with consistent latitude and longitude coordinates. These generally correspond to the NAME domains on which the footprints are run. Inversions can currently be carried out on the domains listed in [openghg_defs](https://github.com/openghg/openghg_defs), which are (as of October 2025):

`EUROPE`
`EASTASIA`
`USA`
`ARCTIC`
`SOUTHAFRICA`
`WESTUSA`
`CENTRALASIA`
`PACIFIC`

Occasionally, it will be necessary to set up a new domain for your inversions. Instructions for that process are here. 

### Footprints

Footprints must be generated using some form of atmospheric transport model (usually a Lagrangian Particle Dispersion Model, LPDM). OpenGHG and OpenGHG inversions do not facilitate the generation of the footprints themselves but allows the standardisation of footprints into a common format. If you are do not currently have footprints available, some commonly used LPDMs that have been used are [NAME](https://www.metoffice.gov.uk/research/approach/modelling-systems/dispersion-model), [FLEXPART](https://www.flexpart.eu/) and [STILT](https://stilt-model.org/). 

Information about standardising footprints for OpenGHG and OpenGHG inversion is available [here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#footprints).

Your own output file will have to contain certain variables which will follow a [certain format](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#input-format-for-footprints) for OpenGHG to successfully place them in an object store.

### Boundary conditions

Boundary conditions contain _a priori_ estimates of the atmospheric mole fraction at the edges of the spatial domain. These are currently estimated as part of the inversion framework.

The boundary conditions are curtains, spanning the vertical and horizontal boundaries of the domain. They can be taken from other assimilation models (e.g., the [CAMS product from ECMWF](https://www.ecmwf.int/en/research/climate-reanalysis/cams-reanalysis)) or some other prediction model or method.

The boundary conditions must also be [standardised using OpenGHG](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#boundary-conditions) for use in OpenGHG inversions.
The documentation on OpenGHG is currently not complete on structuring boundary condition files to be standardised and placed in an object store.
The ACRG at the University of Bristol currently have [in house code](https://github.com/ACRG-Bristol/acrg/tree/develop/acrg/BC) that can create some of these files, and may be useful to use and adapt for your own purposes.

###  _A priori_ Flux/Emissions

The _a priori_ flux, or _a priori_ emissions, are generally our best estimate of emissions in space before the inversion has been carried out. 
The initial flux file must [follow the formatting](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#input-format-for-flux-data) recognised by OpenGHG, which will be [standardised and added to an object store](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#flux-emissions). 

The original data can come from a variety of places, e.g. the [EDGAR inventory](https://edgar.jrc.ec.europa.eu/), which contains spatially resolved emissions for many UNFCCC reported gases.

## Country mask

For a given domain, a country mask is needed (in netcdf format). This country mask defines the countries (or regions) that emissions will be quantified for and will be included in the output from OpenGHG inversions.
If a country mask is not available it may be easiest to 1) contact someone in ACRG at the University of Bristol to see if it already exists and can be shared and, failing that, 2) use preexisting [code from the ACRG](https://github.com/ACRG-Bristol/acrg/blob/develop/acrg/countrymask.py) to generate the country mask.

The country mask can be used between all inversions that you do.

## Boundary condition basis function

A boundary conditions basis function is needed to tell the inversion how to treat the atmospheric mole fraction at the boundaries of the domain. For example, it may be split into only the four cardinal directions, or also into vertical chunks, or as some form of gradient. 

Again, it may be easiest to use the [preexisting code from the ACRG](https://github.com/ACRG-Bristol/acrg/blob/develop/acrg/name/basis_functions.py) to create these files. It is likely that only one file will be needed for all inversions that you do.
