# Vision
Turbulent flows dominate many flows of engineering interest, regulating mixing, heat transfer and drag on vehicles. While hard to concisely define, turbulence is noisy, stochastic, and contains eddies of a wide range of scales that combine to create a chaotic set of movements that are difficult to decipher. Relatively recently, however, it has been discovered that turbulent flows can be decomposed into sets of coherent structures that can explain many previous statistical observations. While such structures can be identified by eye this identification can be subjective, and new measurement and simulation techniques now produce such significant quantities of data that manual methods are impractical. New methods of automated detection and analysis of turbulent structure are desperately needed to enable more in-depth statistical analysis. Many other important questions about the nature of coherent structures also still remain to be answered, with the full range of structure geometries, their prevalence and the interactions between them poorly understood.
 
We aim to develop a new tool for automated detection and analysis of turbulent structures through the application of established machine learning (ML) techniques. Leveraging advances in machine learning for the study of turbulent boundary layer structure will standardize the recognition of turbulent structures and allow for significantly greater yield from the largest and most modern computational and experimental datasets, some of which can require a terabyte of storage just to describe a single snapshot of the flow.

# Objectives

The primary objective of this project will be to establish the most appropriate ML tool for the study of turbulent vector fields and then to apply it to sets of experimental turbulent boundary layer data. 

Over the course of the incubator we will implement ML routines to satisfy the following criteria:

* A major difficulty will be the identification of structures across a wide range of physical scales and flow velocities since turbulent structures may be topologically similar but convect at different speeds and have a range of sizes. As such, preference will be given to routines that offer some form of scale invariance. 
* Dimensional reduction techniques such as PCA (POD) or LLE can be leveraged to identify a set of topological modes that may separate different structures into groups that can be used for the training of a ML algorithm. These methods may identify/classify a range of interesting structures on their own, as well. 
* Datasets o 

# Success Criteria


# Deliverable Schedule 

First Half - Data exploration with unsupervised learning
Week 3: POD on small snapshots of data localized on potential hairpins or randomized

Week 4: LLE on same data as week 3 and play with different options. 

Week 5: Explore multi-scale features and weather it is relevant. Scale independent feature representation - re-interpolation, fourier modes or wavelets.

Second Half- Data classification pipeline

Weeks 6-10 - Learn what we have learned about feature identification to set up a classification pipeline to compute statistics of identified structures. 

