# Vision
The temporal and spatial occurrence of predator-prey interactions, and the associated biomass change across the food chain, are of central importance in the marine ecosystem. Compared to net-based sampling methods, sonar systems (echosounders) offer promising potentials for quantifying such interactions, by delivering synoptic observation of the whole water column at each ensonification (echogram; Fig. 1). The Ocean Observatories Initiative (OOI) recently deployed numerous such systems, with an ambitious goal of cross-trophic observation at a significantly longer time scale than previously possible. However, there are imminent challenges, since the traditional subjective and non-adaptive echo analysis methods are not effective for analyzing the continuous ocean observatories sonar data flow with limited biological ground truth information (e.g., species composition) at the majority of locations.

To overcome these challenges, we will develop a suite of data-driven machine learning and inverse methods for objective segmentation and interpretation of OOI sonar echo time series. This is a crucial step toward delivering foundational biological information to understand the marine ecosystems under the changing climate – a highlight of the OOI program. We will use multi-dimensional echo features, including the mean echo strengths, distribution of echo fluctuation, and their joint variation across frequency as data descriptors. Since these features are strong functions of the size and identity of marine organism aggregations, by learning patterns based on echo features, we parse the incoming sonar data stream into biologically meaningful groups (e.g., fish-zooplankton foraging assemblage) useful for ecological research. The analysis framework will be structured such that the data parsing rules are updated adaptively based on the temporal evolution of echoes in the data stream.



# Objectives
The overall goal of this project is to develop a suite of objective, automated processing methods to interpret water-column echosounder data for biological information. The specific goal during the Incubator is a proof-of-concept study using a more confined set of data (e.g., one season) and use the results as basis of future development and continuing collaboration. The key objectives are:

- Construct a pipeline to query and download data from the [OOI data repository] (http://oceanobservatories.org/data-portal/). This will facilitate getting data for any later analysis. We will contact the OOI data management team and see if that may be of use to them. The current target data set(s) are echosounder data collected from the [OOI Cabled Array nodes off Oregon Coast] (http://oceanobservatories.org/wp-content/uploads/2014/12/Cabled_Array_Map_2014-12-021.jpg).

- Convert a set of existing sonar echo feature extraction code from Matlab into Python and use them to process the target data set. The features include the absolute values and the statistical distribution of echo amplitudes received from the same ensonified water volume at different frequencies. _(put in an example here)_

- Identify and test a few library methods that may be useful for parsing echogram, compare performance, and identify areas that require algorithm improvements or implementation of new algorithms.

- Formulate the problem using structured deconvolution with dynamic constraints, make necessary changes and apply existing algorithms with help from Prof. Sasha Aravkin, and test and compare with results from library methods.


The longer term goals after the Incubator include:

- Interpret the parsed echogram into compositions of marine organisms. This will be pursued in collaboration with scientists from the [NOAA Northwest Fisheries Science Center] (https://www.nwfsc.noaa.gov/) who are familiar with the local fauna.

- Enable cloud computing for established processing algorithms and make the code available to a wider user base in the fisheries and biological oceanography community.




# Success Criteria





# Deliverable Schedule

