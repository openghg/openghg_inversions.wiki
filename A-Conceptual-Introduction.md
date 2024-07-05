# Introduction

Take a set of atmospheric trace gas measurements. These could be of carbon dioxide (CO<sub>2</sub>), methane (CH<sub>4</sub>), nitrous oxide (N<sub>2</sub>O), or some ozone-depleting substance (ODS). How can we use these atmospheric measurements to understand the emissions, or loss processes, that lead to observed changes in atmospheric composition? Can we distinguish the impact of global-scale natural variability from regional anthropogenic emissions? Crucially, how can we interpret and use atmospheric trace gas measurements to understand what is going on at the surface. 

Atmospheric inverse methods play an important role in understanding the spatiotemporal patterns of emissions and loss processes that give rise to changes in the atmospheric composition of our planet Earth. Without such methods we are limited in what we can learn from atmospheric trace gas measurements alone. 

Inverse models have been long-used to inform on greenhouse gas emissions (and loss processes) at global and regional scales. If you are unfamiliar with inverse modelling and statistical inference, you can read the [primer on statistical inference](https://github.com/openghg/openghg_inversions/wiki/Primer-on-Statistical-Inference). Computational advances, the availability of continuous atmospheric measurements from an ever growing number of stations, and improvements in inverse modelling frameworks have all contributed towards inverse models becoming a powerful tool for understanding the processes that change our atmosphere's chemical composition.

OpenGHG inversions is a direct result of merging the data processing capabilities of the OpenGHG project [OpenGHG project](https://openghg.org) with the RHIME inverse model (previously referred to as 'Bristol-MCMC' or 'HBMCMC') that was initially developed by the Atmospheric Chemistry Research Group (ACRG) at the University of Bristol. The aim OpenGHG inversion is to provide a Bayesian inverse framework that can be used for performing inversions of atmospheric trace gases with OpenGHG used for the underlying data processing and forward modelling. 

OpenGHG inversions is primarily written in Python, which seems to be the prevalent choice in Atmospheric Science as well as being one of the more intuitive programming languages to learn and debug. We have designed Openghg inversions to be an accessible tool that can be used with only some familiarity with Python. Most of the inverse framework and post-processing has been designed to be as automated as possible with a model input file used for setting up the inverse model input parameters. Familiarity with the OpenGHG Python library is highly recommended as you will need to use OpenGHG to set up an object store for your data. 


# Conceptual workflow

Let’s suppose that we are interested in running an inversion using atmospheric measurements of methane (CH<sub>4</sub>) to estimate CH<sub>4</sub> emissions for the UK for the year 2018. We’ve decided that we are going to use atmospheric CH<sub>4</sub> measurements from three stations: Mace Head (on the west coast of Ireland), Tacolneston (in East Anglia in England) and Bilsdale (in the North York moors in England) to evaluate the bottom-up reported CH<sub>4</sub> emissions for the UK. 

For each of these stations we need the corresponding “footprints” datafiles. When creating the footprints, we map the modelling region of interest to a grid with cells of a specified resolution. Footprints describe the sensitivity of atmospheric measurements to emissions at a certain time across a region of interest. Atmospheric measurements will, for example, be much more sensitive to a source emitting 1 g CH<sub>4</sub> s<sup>-1</sup> located 1 m south of the station compared to the same source located 1 km south of the station (under identical meteorological conditions). Crucially, however, the meteorology needs to also be considered when using atmospheric measurements of mole fraction (the ratio of moles of the gas to moles of air) to infer the surface emissions. In short, footprints relate the surface emissions to atmospheric measurements by using a simulation of atmospheric transport that is driven by meteorological fields. 

In the general set up using OpenGHG inversions, we will want to quantify emissions with a spatial domain. A domain may span a single country or span multiple continents.  In the example of quantifying emissions CH<sub>4</sub> from the UK, we will be using the footprints designed for quantify emissions in 'EUROPE'. This domain should be large enough that it also encapsulates large sources of pollution that may be recorded by the measurements. The domain defined as 'EUROPE' in OpenGHG has an approximate spatial resolution of 25 km and span from central North America to Eastern Europe in longitude and from North Africa to mid-Greenland in latitude. 

Footprints are combined with surface emissions estimates to simulate the mole fractions perturbed from the background at each of the measurement stations. To directly compare the simulated mole fractions with the observed mole fractions, we need to define the background/boundary condition mole fractions, which is the contribution to the measurement from sources of emissions from outside the domain, including that in the well-mixed part of the atmosphere. For atmospheric methane, the background mole fractions will be lower at times when air is coming from southerly latitudes in comparison to times when it is arriving from continental Europe. We therefore need to specify the corresponding boundary conditions for each of the periods of interest. 

As the inversion framework that we are using uses Bayesian inference, we also need some a priori estimate of the emissions. For the example of emissions in the UK, we could get this estimate from a source such as the annually reported methane emissions from the UK’s National Atmospheric Emissions Inventory for the emissions in the UK, and use the global EDGAR emissions inventory for the rest of the modelling domain. 

Once we have the necessary components used as inputs, they can be put through the inversion framework to produce an estimate of emissions. This inversion framework uses statistical inference to estimate a distribution of possible emissions in space, from which we can extract metrics such as the mean, which are easier to communicate. Uncertainty must be placed on the various aspects of the inversion framework, such as those arising from errors in transport modelling and measurements or uncertainties in our a priori knowledge of emissions. We can also place uncertainties on these uncertainties to create a hierarchical framework, where all these uncertainties are propagated into the final emissions estimate.

The schematic below demonstrates how we can estimate emissions of a gas from atmospheric measurements and a model of atmospheric transport.

![Inverse_modelling_schematic](https://github.com/openghg/openghg_inversions/assets/6997875/936b1507-58fa-4eee-ba84-a629a21cc80b)


The output from OpenGHG will give us estimates of the emissions once the statistical inference is complete, along with other useful parameters for error checking and comparisons to data.

Below is an example workflow from start to finish for estimating emissions using OpenGHG inversion. Some of these terms (such as an objectstore) may be unfamiliar to you but will be explained as you continue through the documentation:

1. Decide on the input data needed for the inversion.
2. Check the data that are required are in the OpenGHG objectstore. Add these data to the objectstore if needed (see above).
3. Setup the input script. 
4. Run the inversion using the inverse model of interest.
5. Check the output and error log files for any problems that may have occurred.
6. Change any parameters if needed or analyse the output data.


