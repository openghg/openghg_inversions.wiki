# How to set up a new domain for an `openghg_inversions` run

This page outlines the steps required to run inversions on a new domain. In order to start, you will need some file on the new domain - usually a footprint file, although any file on the correct NAME grid will work. You will also need access to the [openghg_defs](https://github.com/openghg/openghg_defs) repository and the [acrg](https://github.com/ACRG-Bristol/acrg) repository as well. 

### Add the domain to `openghg_defs`

The `openghg_defs` package - a dependency of `openghg` and hence of `openghg_inversions` - checks all input files against a standardised database of coordinates (namely latitude and longitude values). For a new domain, therefore, you will need to create those standardised coordinates via a PR to `openghg_defs`. In this PR you will need to:

1. Add the domain name, coordinate bounds and information to `openghg_defs/data/domain_info.json`
2. Create `<domain>_longitude.dat` and `<domain>_latitude.dat` files in `openghg_defs/data/domain`. These are simple text files, and can be created from numpy arrays. For example:

```python
import numpy as np
lats = np.arange(min_lat, max_lat+0.0001, dlat)
np.savetxt('openghg_defs/data/domain/CENTRALASIA_latitude.dat', lats)
```

### Make country masks
An inversion needs at least two versions of a country file - one with the countries for which to estimate flux, and one which simply defines regions which are land and sea. Both of these can be created using files in the ACRG repository.

- `acrg/acrg/countrymask.py` creates countryfiles from the Natural Earth database. There are options for simple land-based country files, and those that include Exclusive Economic Area (EEZ) regions (the sea around coastal countries that 'belongs' to them). These can be saved anywhere (but ideally in `/group/chem/acrg/LPDM/countries` so that other people can find them), and the filepath is passed directly into the .ini file in an inversion. 
- `acrg/acrg/make_landsea.py` creates land-sea files from existing countryfiles in the ACRG shared area. They need to be named `country-land-sea_<DOMAIN>.nc`in the shared area. Provided it has the correct name, and the `country_directory = <path/to/folder/containing/land-sea file` argument is passed in the .ini file, the inversion should be able to find the file. 
- If you are interested in fixing outer regions in the same way as InTEM, then you should also create an `outer_region_definition_<DOMAIN>.nc` file and copy this to the same directory as the land-sea files. 

### Make prior emissions files

There is a lot of code to do this in the ACRG repository (e.g. `acrg/acrg/name/flat_flux_box_model_pop.py`. These should be straightforward, since the input files should have the same lat-lon coordinates as the NAME footprints. The footprint files can therefore be used as templates for the surface emissions files.

### Make new boundary conditions and boundary conditions basis functions

Boundary conditions require the latitude and longitude coordinates from the surface files, but have a different structure. However, you can easily adapt an existing boundary condition file to fit your domain. For example, the following code makes a 'template' file with the correct coordinates. 
```python
import xarray as xr
new_domain_file = xr.open_dataset(<filepath_to_footprint_from_new_domain>)
bc_file = xr.open_dataset(<filepath_to_some_existing_boundary_conditions>).copy()
bc_file = bc_file.assign_coords({'lat': new_domain_file['lat'], 'lon': new_domain_file['lon']})
bc_file.to_netcdf(<path_to_BC_output_location.nc>)
``` 

Boundary condition files can be filled with mole fractions in a number of ways. One method is to extract zonally averaged mole fractions from the py12box model - a script to do that can be found in the ACRG repo (`acrg/acrg/BC/BC_py12box.py`), which takes a template file (like the one created above) and fills it out. 

Boundary conditions are standardised into the object store, but the inversion also requires boundary condition _basis functions_. These tell the inversion how it can scale the boundary conditions - analogous to the flux basis functions. Unlike the flux basis functions - which are calculated on-the-fly - the boundary condition basis function files need to be loaded from a file, which are usually stored in `/group/chem/acrg/LPDM/bc_basis_functions/<DOMAIN>`. To create these files, a similar approach can be used to the basis functions - namely, assigning new lat-lon coordinates to an existing boundary conditions basis function file for another domain. However, this may not work so well if the new domain is of a different size. The structure of these files is fairly simple, however, so constructing from scratch by comparison with existing files is reasonably straightforward. 

### Final steps

Once the input files have been setup, they should be standardised into the object store, passing the correct `domain=<DOMAIN>` argument into the relevant `standardise` functions. The inversion should run just fine.








