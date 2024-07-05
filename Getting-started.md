# Getting started with OpenGHG Inversions

Here is an overview of what OpenGHG Inversions does, and how to use it.

## Table of Contents

1.  [First steps](#orgf3238fd)
2.  [What do you need to run an inversion?](#org4510696)
    1.  [Data stored in OpenGHG](#orge9dc720)
    2.  [Data not stored in OpenGHG](#org35e2355)
3.  [How do you run an inversion?](#orgb430906)
    1.  [Method 1: python script or notebook](#org42edfde)
    2.  [Method 2: ini file](#org6a59239)
    3.  [Method 3: as a job on Blue Pebble](#org11c7799)
4.  [Getting set up on Blue Pebble](#org16ffe70)
    1.  [Virtual environment](#orgc7be83e)
    2.  [Example batch job script](#orgc73302c)
    3.  [Work vs. Home directory](#orgd09b62d)


<a id="orgf3238fd"></a>

# First steps

OpenGHG inversions aims to estimate emissions of atmospheric gases using an inverse modelling framework.
This is not a black box implementation. It requires the user to make choices on how best to set up their estimation method for the application. OpenGHG inversions facilitates the chosen set up and allows parameters to be changes with relative ease.

To get started, you will first have to make sure that openGHG inversion is [installed and set up](https://github.com/openghg/openghg_inversions?tab=readme-ov-file#installation-and-setup) properly. This also requires an [installation of the OpenGHG package](https://github.com/openghg/openghg?tab=readme-ov-file#install-locally). It is recommended that you first install OpenGHG before installing OpenGHG inversions.

See [the conceptual workflow](https://github.com/openghg/openghg_inversions/wiki/A-Conceptual-Introduction#conceptual-workflow) that describes a high level description of what steps are taken to run an inversion using openGHG inversions. It is also recommended that you familiarise yourself with the basic concepts involved with inverse modelling.

Once comfortable with the concepts, and the installation is complete and working, it's time to start getting the inputs ready for the inversion method.


<a id="org4510696"></a>

# What do you need to run an inversion?

See the [section on the input files](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#overview-of-inputs-needed-for-openghg-inversions) needed to run the inversion as a starting point to become familiar with what is needed to run the inversion.

Many of the input files needed will already have been created by somebody and, to get started, collaboration and file sharing is likely an easier approach than trying to start from scratch. Members of the [ACRG at the University of Bristol](https://www.bristol.ac.uk/chemistry/research/acrg/) and the [contributors to the OpenGHG inversions](https://github.com/openghg/openghg_inversions/graphs/contributors) package will be happy to help where they can.

Once the files have been created or acquired, the next step will be to prepare them for use with OpenGHG inversions.

<a id="orge9dc720"></a>

## Data standardised by OpenGHG

The [OpenGHG](https://openghg.org/) package will be used to standardise many of the inputs into a common format. The following inputs must be standardised by OpenGHG and placed in an object store for the inversion to run. Click on the link for each input to learn a little more about it:

-   [Observation data](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#atmospheric-measurements): these files are stored using the `standardise_surface` in OpenGHG. You can search to see if the data you need is already available using the `search_surface` function in OpenGHG. 
-   [Flux data](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#a-priori-fluxemissions): these files are stored using the `standardise_flux` function in OpenGHG.  You can search to see if the data you need is already available using the `search_flux` function in OpenGHG.
-   [Boundary condition data](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#boundary-conditions): these files are stored using the `standardise_bc` function in OpenGHG. You can search to see if the data you need is already available using the `search_bc` function in OpenGHG.
-   [Footprints data](https://github.com/openghg/openghg_inversions/wiki/Description-of-inputs#footprints): these files are stored using the `standardise_footprint` function in OpenGHG; You can search to see if the data you need is already available using the `search_footprints` function in OpenGHG (NOTE: footprint(s) is plural for search, singular for standardise). 

Flux and boundary conditions data usually has a specific *domain*, but it is not specific to any one measurement site, so for multiple sites, you will usually use the same flux and boundary conditions.


<a id="org35e2355"></a>

## Data not stored in OpenGHG

-   countries file
    -   e.g. `country_EUROPE.nc`
    -   default location is `openghg_inversions/countries`
-   basis functions
    -   &ldquo;basis function&rdquo; usually means a netCDF file with latitude and longitude coordinates, with integer values. So all of the coordinates with value 1 are in region 1, and so on.
    -   basis functions for fluxes are created on the fly by a &ldquo;quadtree basis&rdquo; algorithm. You can also read in pre-defined basis functions. Default location: `openghg_inversions/basis_functions`
    -   basis functions for the boundary conditions have a similar format. Defaul location `openghg_inversions/bc_basis_functions`

Summary

-   basis functions (for flux) are created on the fly, or you can provide them; you need to provide a country file and `bc_basis_functions` files.
-   all of these files can be found in `/group/chemistry/acrg/LPDM`.


<a id="orgb430906"></a>

# How do you run an inversion?


<a id="org42edfde"></a>

## Method 1: python script or notebook

Assuming you have the necessary data, you just need to run the `fixedbasisMCMC` function from `hbmcmc.py` in `openghg_inversions.hbmbmc`.


<a id="org6a59239"></a>

## Method 2: ini file

-   Create a `.ini` file based on the templates in `openghg_inversions/config/templates`. (NOTE: these need to be updated.)
-   Activate a conda or venv environment with inversions installed, and call `python <path to openghg_inversions>/openghg_inversions/hbmcmc/run_hbmcmc.py -c somefile.ini`
-   A sample `.ini` script is at the bottom of this document.


<a id="org11c7799"></a>

## Method 3: as a job on Blue Pebble

-   Create a `.sh` file to run a [batch job using SLURM](https://www.acrc.bris.ac.uk/protected/hpc-docs/job_types/serial.html) using `sbatch`.
-   This file will specify:
    -   the name of the job
    -   resources required (number of nodes, number of tasks per node, number of cpus per task, memory required, compute time required). Typically, you need 1 node, 1 task, and as many cpus per task as chains in your inversion (each chain is an indepedent MCMC process; using 4 is best for checking convergence)
    -   where terminal output and errors should be written
    -   shell commands to run on the compute node:
        -   commands to activate your virtual environment
        -   commands to run an inversion (usually method 2, but you could use method 1 in a python script)
-   On the blue pebble login node, run `sbatch my_inversion_script.sh` (replace `'my_inversion_script'` with whatever your script is called).
-   Use the command `sacct` to see what batch jobs you have running.


<a id="org16ffe70"></a>

# Getting set up on Blue Pebble

This is assuming you can ssh into blue pebble, and are able to modify files and run commands there (either on the terminal or through VS code or similar).

(This section is specific to the ACRG group at Bristol, but the parts about running jobs on SLURM could apply elsewhere.)


<a id="orgc7be83e"></a>

## Virtual environment

-   Blue pebble has pre-installed software called &ldquo;modules&rdquo;.
    -   `module avail` shows available modules
    -   `module load ...` will load a module
-   Typically you will use the latest anaconda module: `module load lang/python/anaconda`.
-   To make your own environment for `openghg_inversions`, you should:
    1.  make a conda env `conda create --name inv_env numpy` (note: installing `numpy` from `conda` will install `openblas`, which is a fast linear algebra library; these libraries are in non-standard locations on Blue Pebble, and `pip install numpy` will not find them.)
    2.  clone openghg<sub>inversions</sub>: `git clone https://github.com/openghg/openghg_inversions.git`
    3.  `pip install openghg_inversions` (in the same directory where you just cloned `openghg_inversions`)


<a id="orgc73302c"></a>

## Example batch job script

This script assumes that you have already created a conda env called `pymc_env` and you have an `.ini` file in a folder called `my_inversions`.

```bash
#!/bin/sh
# ****************************************************************************
# Wrapper script for submitting jobs on ACRC HPC
# docs: https://www.acrc.bris.ac.uk/protected/hpc-docs/index.html
# ****************************************************************************
#SBATCH --job-name=my_inv
#SBATCH --output=openghg_inversions.out
#SBATCH --error=openghg_inversions.err
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=4
#SBATCH --time=04:00:00
#SBATCH --mem=30gb
#SBATCH --account=dept123456


# Set up Python environment
module load lang/python/anaconda
eval "$(conda shell.bash hook)"
conda activate pymc_env

#conda info

# run inversion script
INI_FILE=/user/home/bm13805/my_inversions/my_hbmcmc_inputs.ini
python /user/home/bm13805/openghg_inversions/openghg_inversions/hbmcmc/run_hbmcmc.py -c $INI_FILE

# check numpy config
# python -c "import numpy as np; np.show_config()"
# python -c "import pymc"
```

If this script is saved as `my_inversions_script.sh`, you would run it with `sbatch my_inversion_script.sh`.

If you comment out the lines under `# run inversion script` and uncomment the lines under `# check numpy config`, you can check if numpy is using a fast linear algebra library. If you are **not** using a fast linear algebra library, then in the `.err` output file you will see the warning:

    WARNING (pytensor): Using NumPy C-API based implementation for BLAS functions.

Your inversion will run much slower if this is the case; try using conda to install numpy before installing `openghg_inversions`, as mentioned above.


<a id="orgd09b62d"></a>

## Work vs. Home directory

-   Your home directory `/user/home/ab12345` (replace ab12345 with your using name) has a storage quota of 25GB.
-   Check you usage with command `user-quota`.
-   Your work directory `/user/work/ab12345` has a storage quota of 1000GB.
-   Conda environments and the inversion output files can be quite large, so if you are doing many inversions, you should put the output directory in your work directory. (And if you are making multiple conda environments, you should put them in your work directory as well.)


