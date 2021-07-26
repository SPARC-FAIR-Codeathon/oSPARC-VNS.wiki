# Axon models

oSPARC-vns uses customised models based on observed distributions of axon populations, such as the following:

[[images/Pereyra_fig1.png]]

[[images/Pereyra_fig3.png]]

reference: [Pereyra, Zhang, Schmidt, & Becker (1992)](https://pubmed.ncbi.nlm.nih.gov/1506849/). 

These were digitised and used to generate axon populations whose axon diameters and g-ratios followed this distribution. This are also where the default axons densities came from. 

## Myelinated axon model for afferent and efferent axons, adapted from [Gaines 2016](https://senselab.med.yale.edu/ModelDB/ShowModel?model=243841)

Visceral myelinated axons can have smaller diameters than somatic myelinated axons, outside the range for the ultrastructural relationships presented in ([McIntyre et al., 2002](https://doi.org/10.1152/jn.00353.2001)). The published interpolations ([McIntyre et al., 2002](https://doi.org/10.1152/jn.00353.2001)) fail to extrapolate to these small myelinated axon diameters. To model the distribution of fiber diameters and g-ratios measured for myelinated axons in visceral nerve, we related the axon diameter and compartment length at each of the node of Ranvier (NODE), paranode (MYSA), juxtaparanode (FLUT) and stereotypical internode (STIN). This work is currently under review. 


## Myelinated axon model for afferent and efferent axons, adapted from [Sundt 2015](https://senselab.med.yale.edu/ModelDB/ShowModel?model=187473)

The axon model was derived from the peripheral axon segment model and did not contain KCNQ or Ca2+-dependent K+ channels. All channel kinetics were adjusted using Q10 factors to simulate body temperature. The unmyelinated axon model did not contain detailed representations of the axon ultrastructure and was modelled as a multi-segment single-cable model (20 µm per segment).


 
