OpenGHG inversions uses an input script to specify how the inversion framework should be run and which paths and which object stores to use. This means that, unless developing the codebase itself, no parts of the code should have to be edited to get it working on your system.

You don't need to make the input file from scratch, and templates can [be found here](https://github.com/openghg/openghg_inversions/tree/devel/openghg_inversions/hbmcmc/config).

Below is a walkthrough of an example .ini inputs file to run the Regional Hierarchical Inverse Modelling Environment (RHIME) inversion framework in OpenGHG inversions. Each section of inputs will be explained in small chunks.  

```ini
; =======================================================================================
; Regional Hierarchical Inverse Modelling Environment Configuration File
; =======================================================================================
; RHIME configuration file template. Please check through variable paths and 
; names before running.
; Required inputs are marked as such.
; All other inputs are optional (defaults will be used)
; ======================================================================================= 
```

This is just a header, which you are free to edit as fit for your project. Note that, as stated here, required inputs are marked with "; (required)". Although other inputs may default to some value, it is important that you do not rely on the 'defaults' for your own application. For example, probability distributions assigned are essentially a placeholder and will likely not be suitable to your application. Note that unneeded inputs can be removed from the inputs script.

```ini
[INPUT.MEASUREMENTS]
; Input values for extracting observations
; species (str): Species name (check object store for options) e.g. "ch4"
; use_tracer (bool): Option to use tracer method for inversions
; sites (list): Site codes as a list (check object store for options) e.g. ["MHD"]
; averaging_period (list): Averaged time periods for measurements as a list (must match length of sites)
; start_date (str): Start of observations to extract (format YYYY-MM-DD)
; end_date (str): End of observations to extract (format YYYY-MM-DD) (non-inclusive)

species = "ch4"           ; (required)
use_tracer = False     ; (required)
sites = ["MHD","TAC","JFJ"]             ; (required)
averaging_period = ["1h","1h","1h"]  ; (required)
start_date = "2020-01-01"       ; (required - but can be specified on command line instead)
end_date = "2020-02-01"         ; (required - but can be specified on command line instead)
```
This section details some of the most overarching details about the inversion. 

- `species` is the gas of interest. Species names must be given in a way that OpenGHG will understand. Information on how these are named can be found in the [openghg_defs](https://github.com/openghg/openghg_defs) repository. 

- `use_tracer` must be a bool (`True` or `False`). For RHIME, this must always be `False` as a tracer method is not currently implemented. This will be set to `True` if using [a method that uses a tracer species](https://doi.org/10.5194/acp-22-3911-2022) to quantify emissions within OpenGHG inversion. 

- `sites` is defined list containing all the measurement sites used in the inversion over the inversion period. Each site is defined by a three letter code (e.g., "MHD") and would look something like `["MHD","TAC","JFJ"]`. Note that the ordering of the sites may be important for other inputs later in the inputs file, so try to remember what order you have written them in! If measurements from a certain site are not available  over the inversion period, that site will be ignored in the inversion. If no measurements are available, the inversion will fail. 

- `averaging_period` is a list that defines whether the measurements should be averaged into coarser time periods. For example, measurements may be made at a high frequency of every few minutes or so. The meteorology used to produce the footprints will likely have a temporal resolution on the order of hourly, and therefore will not be able to resolve the high frequency fluctuation seen in the measurements. Along with other reasons, we can average the measurements in to a coarser resolution. The time will be defined in the same way as [pandas time frequencies](https://pandas.pydata.org/docs/user_guide/timeseries.html#timeseries-offset-aliases), for example "1h" for one hour. For no averaging, set that list entry to `None`. If we wanted to average our sites `sites = ["MHD","TAC","JFJ"]` to 1, 2, and 3 hours respectively, we would have `averaging_period = ["1h","2h","3h"]`. The list length must be the same length as `sites`. Note that this averaging will be done on the measurements stored in your object store and not the native measurements. If there is some preprocessing step that has already averaged the data in some way, this will not be known to OpenGHG inversions.

- `start_date` is the start date of when emissions will be quantified in the inversion, and from when measurements will first be used. The date format is "YYYY-mm-dd".

- `end_date` is the end date of when emissions will be quantified and when measurements will no longer be used. The date format is "YYYY-mm-dd". Note that `end_date` is not inclusive, e.g., an end date of `"2020-02-01"` will only use measurements up until, and including, 31st January 2020.

```ini
[MCMC.OUTPUT]
; Details of where to write the output
; outputpath (str): Directory to write output
; outputname (str): Unique identifier for output/run name.
; country_unit_prefix (str/None): Units to output country emissions.

outputpath = "/path/to/output/folder"  ; (required)
outputname = "example_outputs"  ; (required)

country_unit_prefix = None
```
These inputs set the location of where the output files from the inversion will be written, and also your inputs file will be copied to this location.

- `outputpath` is the path to the directory to which you would like to write the outputs.

- `outputname` is the identifier tag that you would like to give the output. The final output filename will be have the format `{species}_{domain}_{outputname}_{start_date}.nc`.

- `country_unit_prefix` tells OpenGHG inversions which unit to use for the output emissions for countries/regions. Current options are: 'T' will scale to Tg, 'G' to Gg, 'M' to Mg, 'P' to Pg. The default is `None` which will output in g.

```ini
; save_merged_data (bool): If True, saves merged data object
; reload_merged_data (bool): If True, reads merged data object rather than rerunning get_data
; merged_data_name (str): Identifier for loading merged data file. Defaults to None.
; merged_data_dir (str): Path to directory with merged data objects.
; merged_data_only (bool): If True, save merged data, and do nothing else.
; verbose (bool): If True, runs in verbose mode.

save_merged_data = False
reload_merged_data = False
merged_data_name = None
merged_data_dir = "path/to/merged/dir/"
merged_data_only = False
verbose = False
```
- `save_merged_data` is a bool to tell the framework whether it should save a copy of the data required for the inversion once the [various input files](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#overview-of-inputs-needed-for-openghg-inversions) have been read. Reading lots of input files can add a lot of overhead to the run and so this may save time if the same inversion will be run many times without manipulating the input files (e.g., when changing probability distributions in the statistical model).

- `reload_merged_data` is a bool that tells OpenGHG inversions whether to read a merged data file from a previous run where `save_merged_data` was set to `True`. 

- `merged_data_name` is a string to identify the merged data file to load.

- `merged_data_dir` is the directory to which the merged data file should be saved if `save_merged_data = True`. If `save_merged_data = False`, this input has no purpose.  

- `merged_data_only`, if set to `True` will saved the merged data and not continue any further with the inversion code to estimate emissions.

- `verbose` is a bool (defaulting to `False`) of whether to run in verbose mode (useful for error checking).

```ini
; inlet (list/None): Specific measurements inlet height for the site (list - must match number of sites)
; instrument (list/None): Specific instrument for the site (list - must match number of sites)
; calibration_scale (str): Measurement calibration scale to use
; obs_data_level (list/str): Measurement data quality level 
; filters (str): Data filtering approach to apply

inlet = None
instrument = None
calibration_scale = None
obs_data_level = None
filters = []
```
- `inlet` is the inlet height of the measurement site (see [openghg_defs](https://github.com/openghg/openghg_defs)). This has to be a list in the same order as `sites` and can have the entry `None` if the default inlet height is to be used, or if there is only one inlet height. Each entry is given as a string in metres, e.g., ["10m"]. To keep everything as the defaults just set `inlet = None`.

- `instrument` is the choice of instrument, which is needed is there is more than one instrument that makes a measurement of the same species at a particular site and in your chosen object store. The instrument will be that as defined in your object store. It will be easiest to use the [openGHG search functions](https://docs.openghg.org/api/devapi_retrieve.html#search-functions) if you are unsure what you have in your object store. To stick with the defaults, set `instrument = None`.

- `calibration_scale` is used in the situation where there are multiple measurements in the same object store made at the same measurement sites and the same instrument but on different calibration scales. This is most likely unneeded for most situations, but this can be explored using the [openGHG search functions](https://docs.openghg.org/api/devapi_retrieve.html#search-functions). Defaults to `None` (i.e., just use whatever is there).

- `obs_data_level` is another way to differentiate conflicting data sets if there are multiple levels of data quality in the same object store. Likely not needed. This must be given as a list the same length of `sites` and with the same ordering for each site as in the `sites` input. Defaults to `None`.

- `filters` specify ways to remove measurement data that may be difficult to model and cause issues in the inversion. This can either be a list or dictionary with sites as the keys. A different filter, or multiple filters, can be applied to different sites. For example, you could use `filters = {"MHD": ["pblh_inlet_diff", "pblh_min"], "JFJ": None}` to use two different filters at MHD and no filter at JFJ. There is currently not useful documentation for this. The most informative place will be to look at the docstring of the [filtering function](https://github.com/openghg/openghg_inversions/blob/devel/openghg_inversions/utils.py) in the code, or running `from openghg_inversions import utils` and then `?utils.filtering`. If using a list, it must be in the same order as the `sites` input.

```ini
[INPUT.STORES]
; OpenGHG object stores for various data. NB. All data may come from the same 
;   object store. This facilitates using multiple object stores.
; bc_store (str): Name of object store with Boundary Conditions data
; obs_store (str): Name of object store with measurements data
; footprint_store (str): Name of object store with footprints data
; emissions_store (str): Name of flux emissions object store

bc_store = "example_objectstore"            ; (required)
obs_store = "example_objectstore"           ; (required)
footprint_store = "example_objectstore"     ; (required)
emissions_store = "example_objectstore"     ; (required)
```
The input stores are the object stores where the various input data sets to the inversion are location. If you have not set up your object stores, or the term object store is unfamiliar to you, see the [openGHG tutorials](https://docs.openghg.org/tutorials/index.html). You will have to make sure that openGHG is aware of your object stores, which you can [configure by following these instructions](https://docs.openghg.org/install.html#configuration).

- `bc_store` is the name of the object store containing the [boundary conditions](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#boundary-conditions).

- `obs_store` is the name of the object store containing the [atmospheric measurements](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#atmospheric-measurements).

- `footprint_store` is the name of the object store containing the [footprints](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#footprints).

- `emissions_store` is the name of the object store containing the [a priori emissions/flux](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#a-priori-fluxemissions).

```ini
[INPUT.PRIORS]
; Input values for extracting footprints, emissions and boundary conditions files (also uses values from INPUT.MEASUREMENTS)
; domain (str): Name of inversion spatial domain e.g. "EUROPE"
; met_model (str/None):  e.g., 'UKV' or None if applies to all sites
; fp_model (str): Name of LPDM footprints e.g. "NAME"
; fp_height (list/str): List of footprint inlet heights used in model.
; fp_species (str): Species name associated with footprints in the object store  (can be "inert")
; emissions_name (list): Name of emissions sources as used when adding flux files to the object store
; bc_input (list/str): Name of boundary conditions data to use from object store

domain = "EUROPE"               ; (required)
met_model = None       
fp_model = None
fp_height = None
fp_species = None
emissions_name = [None]   ; (required)
bc_input = None
```
The section heading `[INPUT.PRIORS]` is a bit of a misnomer here, but this section describes which [input files](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#overview-of-inputs-needed-for-openghg-inversions) to read from the object stores.

- `domain` is the spatial extend of the emissions will be estimated. For more information on domains [see here](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#data-domains). The domain is defined by a capitalised region, e.g., "EUROPE".

- `met_model` is used when a footprint is produced using multiple meteorological fields, e.g. one using an ECMWF product and one using a product from the UK Met Office. This can be `None` if only one type of meteorological driver is used for all footprints, or else if defined as a list of the same length as, and corresponding to the entries in, the `sites` input.

- `fp_model` is used when a footprint is produced using multiple transport models, e.g. both NAME and FLEXPART. This applies to all sites. Defaults to `None` if only one exists in an object store.

- `fp_height` is a list of the height at which the sample height is assumed in the model. This may sometimes differ to those defined in the `inlet` variable. This can default to `None` if multiple heights do not exist in the same object store. This list must be in the same order as `sites` and will be written as metres above ground levels as a string, e.g., `["180magl"]`.

- `fp_species` describes when a certain footprints has been used for a particular species. E.g., some footprints are associated with the particular atmospheric lifetime of a species. This must be given here. Else, it will default to `None`. Those footprints described by the species `inert` are inert in the atmosphere, and have no loss. This is suitable for most long-lived species.

- `emissions_name` is an indicator to search for the [a priori emissions/flux](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#a-priori-fluxemissions) that is needed. This name can be searched for using [openGHG functionality.](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#reviewing-what-is-in-the-object-store).

- `bc_input`, as above, is an indicator to search for the [boundary conditions](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#boundary-conditions) that are needed in the inversion. This name, if not known, can be searched for using [openGHG functionality.](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#reviewing-what-is-in-the-object-store)


```ini
[INPUT.BASIS_CASE]
; Input values to extract the basis cases to use within the inversion for boundary conditions and emissions
; basis_algorithm (str): Choice of basis function algorithm to use. One of "quadtree" or "weighted"
; bc_basis_case (str): Boundary conditions basis, defaults to "NESW" (looks for file format {bc_basis_case}_{domain}_*.nc)
; bc_basis_directory (str/None): Directory for bc_basis functions. If None provided, creates new folder in openghg_inversions
;                                expecting to find bc_basis_funciton files there. 
; fp_basis_case (str/None): Emissions bases:
; - if specified, looks for file format {fp_basis_case}_{domain}_*.nc
; - if None, creates basis function using algorithm specified and associated parameters
; nbasis: Number of basis functions to use for algorithm-specified basis function (rounded to %4) in domain
; basis_directory (str/None): Directory containing the basis functions (with domain name as subdirectories)
; basis_output_path (str/None): Directory to save the basis functions.
; country_file (str/None): Directory with filename  containing the indices of country boundaries in domain

basis_algorithm = "weighted"
nbasis = 200
bc_basis_case = "NESW"
fp_basis_case = None
basis_directory = None
bc_basis_directory = None
basis_output_path = None
country_file = "EUROPE"
```
The basis functions are the representation of the underlying footprints and emissions grid at a lower spatial resolution that their native resolution, and how the boundary conditions are represented in the model. This can either be determined on-the-fly in openGHG inversions (for the spatial resolution), or can be defined before using a netcdf file. 

- `basis_algorithm` is the choice of algorithm used to calculate a predetermined number of basis function on-the-fly, based on the _a priori_ contribution to the mole fraction in space. Currently there are two choices: `quadtree` or `weighted`. Higher resolution should ideally be given to those areas with a higher contribution (based on the mean footprints over the inversion period) but also may consider other factors, such as _a priori_ spatial variability. A [quadtree algorithm](https://en.wikipedia.org/wiki/Quadtree) aims to continuously split the domain into four until a desired number of basis functions is reached, while remaining most similar to the original high resolution image. There will always be 3n+1 basis functions using the quadtree algorithm. The weighted algorithm aims to split the domain, ensuring differentiation in basis functions between land and sea, and attempting to make sure that each basis functions has approximately equal contributions to the _a priori_ mole fraction.

- `nbasis` is the number of basis functions to use if calculating the basis functions on-the-fly.

- `bc_basis_case` defines how the boundary conditions are represented in space, as defined in the [boundary condition basis functions](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#boundary-condition-basis-function) file. Currently the default is "NESW", which represents a boundary condition at the North, East, South and West edges of the domain. 

- `fp_basis_case` is the naming (see format above in input file text) of a netcdf file that defines the spatial basis functions for the footprints and emissions if chosen to do this, rather than calculate them on-the-fly. `None` if calculating on-the-fly. 

- `basis_directory` is the directory where the file described by `fp_basis_case` is located, if using basis function definitions contained in a netcdf file.  `None` if calculating on-the-fly.

- `bc_basis_directory` is the directory where the netcdf file containing the boundary condition basis description is located, and as defined by `bc_basis_case`.

- `basis_output_path` saves the basis functions to a separate file to the given path when generating them on the fly. Usually the basis function file is removed at the end of the run. 

- `country_file` is the netcdf file containing the [country mask](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#country-mask), which defines the locations of countries or regions for which emissions are to be quantified. This must be the full path to the file.

```ini
[MCMC.TYPE]
; Which MCMC setup to use. This defines the function which will be called and the expected inputs.
; Options include:
; - "fixed_basis"

mcmc_type = "fixed_basis"
```
Currently there is only one option here, but in future it will hopefully be that there will be multiple MCMC implementations.

`mcmc_type` defaults to and must be `mcmc_type = "fixed_basis"`.


```ini
[MCMC.PDF]
; Definitions of PDF shape and parameters for inputs
; xprior (dict of dict): Emissions scale factor pdfs for each emissions_name source
;                        Each key should be either a dictionary of form: {"pdf":"normal","mu":1,"sigma":1}
; bcprior (dict): Boundary conditions pdf
; sigprior (dict): Model error pdf
; add_offset (bool): Set as True to include offsetprior parameter
; offsetprior (dict): Model-data bias pdf 
;
; Each of these prior inputs should be dictionary with the name of probability distribution and shape parameters.
; See https://docs.pymc.io/api/distributions/continuous.html
; Current options for the "pdf" parameter include:
;
;  - "truncatednormal" : Truncated-normal likelihood.
;  - "mu" (float) : Location parameter
;  - "sigma" (float) : Standard deviation (> 0)
;  - "lower" (float) : Lower bound 
; e.g. {"pdf" : "truncatednormal", "mu" : 1, "sigma" : 1, "lower" : 0}
;
;  - "uniform" : Continuous uniform log-likelihood.
;  - "lower" (float) : Lower limit
;  - "upper" (float) : Upper limit
; e.g. {"pdf" : "uniform", "lower" : 0.5, "upper" : 3}
;
; - "halfflat" : Improper flat prior over the positive reals. (no additional parameters necessary)
; e.g. {"pdf" : "halfflat"}

;  - "truncatednormal" : Truncated-normal likelihood.
;  - "mu" (float) : Location parameter
;  - "sigma" (float) : Standard deviation (> 0)
;  - "lower" (float) : Lower bound 
; e.g. {"pdf" : "truncatednormal", "mu" : 1, "sigma" : 1, "lower" : 0}

;  - "uniform" : Continuous uniform log-likelihood.
;  - "lower" (float) : Lower limit
;  - "upper" (float) : Upper limit
; e.g. {"pdf" : "uniform", "lower" : 0.5, "upper" : 3}

; - "halfflat" : Improper flat prior over the positive reals. (no additional parameters necessary)
; e.g. {"pdf" : "halfflat"}

xprior = {"pdf" : "normal", "mu" : 1.0, "sigma" : 1}
bcprior = {"pdf" : "normal", "mu" : 1.0, "sigma" : 0.5}
sigprior = {"pdf" : "uniform", "lower" : 0.5, "upper" : 3}
add_offset = False
offsetprior = {}
```
This section defines the probability distributions for the various parameters estimated in the inversion. See the description above or the [pymc documentation](https://www.pymc.io/projects/docs/en/latest/api/distributions/continuous.html) on how to describe the probability distributions.

- `xprior` is the prior distribution of the scaling of the _a priori_ emissions applied to each basis function. E.g., a normal distribution with mean 1 and standard deviation of 1 will have a prior mean of the _a priori_ flux at each basis function, and 100% uncertainty on each basis function.

- `bcprior` is the same as `xprior` but for the boundary condition mole fractions at the edges of the domain.

- `sigprior` is the distribution describing to error due to transport simulations and regridding, and is added in quadrature to the measurement errors. This error terms, after adding in quadrature, is contained in an iid (no off-diagonal elements) covariance matrix within the multivariate normal distribution applied to the likelihood.

- `add_offset` is a bool. If `True` there is an additive bias term that can be applied between the sites, which is estimated in the inversion. The first site in the input list `sites` will not have any bias term added to it, but all others in the list will have their own bias term added in relation to the first site in the list.

- `offsetprior` is the distribution describing the additive offset if `add_offset=True`. This distribution is in the same units as the measurements, e.g., ppb.

```ini
[MCMC.BC_SPLIT]
; Boundary conditions setup
; bc_freq (str/optional): The period over which the baseline is estimated. e.g.
;  - None - one scaling for the whole inversion period
;  - "monthly" - per calendar monthly
;  - "*D" (e.g. "30D") - per number of days (e.g. 30 days)
; sigma_freq (str/optional): Same as bc_freq but for model
; sigma_per_site (bool): Whether a model sigma value is calculated for each site (True) or all together (False) 

bc_freq = None
sigma_freq = None
sigma_per_site = True
```
- `bc_freq` is the frequency for which to estimate the boundary conditions. E.g., if your inversion period is over one year but you would like to adjust the boundary conditions each month, you can set `bc_freq="monthly"` or to some other time period following [pandas time frequencies](https://pandas.pydata.org/docs/user_guide/timeseries.html#timeseries-offset-aliases). If set to `None`, a single scaling is applied to each 
boundary condition basis function over the entire inversion period.

- `sigma_freq` is the frequency for which to estimate the model error, described by the `sigprior` input. This behaves, and is defined, in the same way as `bc_freq`.

- `sigma_per_site` defines whether a separate model error, described by the `sigprior` input, will be estimated for each measurement site, or a single model error will be applied to all sites. This is a bool, with `True` defining a model error for each site.

```ini
[MCMC.ITERATIONS]
; Iteration parameters
; nit (int): Number of iterations for MCMC
; burn (int): Number of iterations to burn/discard in MCMC
; tune (int): Number of iterations to use to tune step size

nit = 100000    ; (required)
burn =  2000  ; (required)
tune =  10000  ; (required)
```
An MCMC algorithm samples the posterior distribution many times, gradually building a distribution of samples that reflect the full posterior. There are multiple sources that offer [a brief introduction to MCMC sampling.](https://hschuett.github.io/BayesForAccountingResearch/mcmc.html#:~:text=The%20length%20of%20each%20chain,1%2C000%20iterations%20of%20each%20chain.). The number of iterations needed for convergence can be difficult to know before running, so it's best to err on the side of caution and run more samples than you think you'll need. Samplers like NUTS are much more efficient at sampling most models than Metropolis-Hastings samplers, and NUTS would likely need fewer samples for convergence. However, more complex models will likely need more samples.

- `nit` is the number of samples, or iteration, that the MCMC sampler will sample in total after tuning. It may take some experimenting to discover how many are needed for convergence as every problem is likely to differ. If in doubt, sample more. 

- `burn` is the number of samples that should be discarded at the start of the sampling. This is generally needed for random walk samplers (such as Metropolis-Hastings samplers) as it takes a long time for the samplers to reach the ['typical set'](https://arxiv.org/pdf/1701.02434) from its starting point, and may skew the distribution. For Hamiltonian-based samplers, like HMC and NUTS, it's generally not needed to discard or 'burn' many samples as they very quickly find this 'typical set'.

- `tune` is the number of iterations that will be used to tune the sampler prior to sampling. There is no hard and fast rule for how many sampling steps to use, but a more complex problem may require more sampling steps. 

```ini
[MCMC.NCHAIN]
; nchain (int): Number of chains to run simultaneously. Must be >=2 to allow convergence to be checked.

nchain = 2
```
The only reliable way to test for convergence (or at least test for a lack of convergence) of MCMC samples is to perform the sampling multiple times and compare them. 

- `nchain` is the number of times to perform the MCMC sampling, mainly for convergence checks.

```ini
[MCMC.OPTIONS]
; averaging_error (bool): Add variability in averaging period to the measurement error (Note: currently this
;                         doesn't work correctly)
; min_error (float): value specifying a lower bound for the model-measurement mismatch error (i.e. the error on
;                    (y - y_mod)). Ignored if compute_min_error = True.
; fix_basis_outer_regions (bool): If True, the "outer regions" of the domain use basis regions specified by a
;                                 file provided by the Met Office (from their "InTem" model), and the "inner
;                                 region", which includes the UK, is fit using our basis algorithms.
; use_bc (bool): defaults to True. If False, no boundary conditions will be used in the inversion. This
;                implicitly assumes that contributions from the boundary have been subtracted from the
;                observations.
; nuts_sampler (str): defaults to "pymc". The other option is "numpyro", which will the JAX accelerated sampler
;                     from Numpyro; this tends to be significantly faster than the NUTS sampler built into PyMC.
; save_trace (bool): If True, the arviz InferenceData output from sampling will be saved to the output path of
;                    the inversion, with a file name of the form f"{outputname}{start_data}_trace.nc.
;                    Alternatively, you can pass a path (including filename), and that path will be used.
; calculate_min_error (bool): computes min_error on the fly using the "residual error method"
; pollution_events_from_obs (bool): Determines whether the model error is calculated as a fraction of:
;                                   - the measured enhancement above the modelled baseline (if True)
;                                   - the prior modelled enhancement (if False)
; skip_postprocessing (bool): Whether or not to skip post processing and output MCMC output directly

averaging_error = True
min_error = 0.0
fix_basis_outer_regions = False
use_bc = True                    
nuts_sampler = "numpyro"
save_trace = True
calculate_min_error = True
pollution_events_from_obs = True
no_model_error = False
min_error_options = None
skip_postprocessing = False
```
Finally, this section contains some additional options for the inversion framework. The above comments generally explain this but additional information is given below for completeness.

- `averaging_error` will add the variability of the measurements within the averaging period defined in the input `averaging_period` to the measurement error if set to `True`. The same caveats apply to `averaging_error` as those in `averaging_period`. The bool will be applies to all sites.

- `min_error` is the a lower bound for the model-measurement mismatch error in the likelihood. Essentially, this is a value added to all measurement errors. This cannot be set and `calculate_min_error` set to `True`.

- `fix_basis_outer_regions` sets fixed 'outer regions' of the domain, far from the region of interest, that are not divided into new basis functions if basis functions are made on the fly using the `basis_algorithm` input. This is a bool. See the above description for more details. 

- `use_bc` defines whether or not boundary conditions will be used in the inversion. If set to `False`, the inversion system assumes that there is no background, or any background will have been subtracted from the measurements contained in the relevant object store.

- `nuts_sampler` is the backend sampling method for the MCMC to run. The options are "numpyro" or "pymc". The default is "pymc" (the standard in the pymc package) and "numpyro" will the JAX accelerated sampler, which can be [faster than the default](https://www.pymc.io/projects/examples/en/latest/samplers/fast_sampling_with_jax_and_numba.html).

- `save_trace` is a bool that, when set to `True` will write the trace (all of the MCMC samples) to a separate file. See the above for more description.

- `calculate_min_error` will compute the equivalent of `min_error` but on-the-fly using the data. There's not currently good documentation for this, so it's best to check out the [code itself](https://github.com/openghg/openghg_inversions/blob/devel/openghg_inversions/hbmcmc/inversion_pymc.py) to learn about this approach and whether it is something you want to implement.

- `pollution_events_from_obs` determines whether the model error is calculated as a fraction of the measured enhancement above the modelled baseline (if `True`) or the prior modelled enhancement (if `False`). This applies only if `calculate_min_error=True`.

- `no_model_error` sets whether to exclude any model error, and only have error from the measurements in the likelihood if set to `True`. This will render all other inputs controlling the model error redundant.

- `min_error_options` allows the user to pass a dictionary of additional arguments the function used to calculate the minimum model error (as specified by `calculate_min_error`). This is redundant if not run using `calculate_min_error`.

- `skip_postprocessing` is a bool which, if set to `True` will skip the post processing step and output the MCMC output directly to a netcdf file.
