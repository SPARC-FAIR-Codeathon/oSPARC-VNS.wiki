# Axon population generator module

This module generates an axon population arranged in the supplied fascicle geometry. 

## Inputs
1. `axons.mat`: axon population. This
2. `nerve_anatomy.xml` (as input 2, [module mesher](oSPARC-modules-mesher). The same uploaded file ID should be used for both this and [module mesher](oSPARC-modules-mesher) input 2, see API documentation). 
3. `nerve_anatomy.json` (as input 3, [module mesher](oSPARC-modules-mesher). The same uploaded file ID should be used for both this and [module mesher](oSPARC-modules-mesher) input 3, see API documentation). 
4. `units` : one of `'per_mm2'`,`'count'`,or `'ignore'`. how are the specified axon counts (inputs 5 and 6) interpreted? (count could also be labelled per_nerve in the dropdown) (this parameter is not exposed through the web UI)
5. `# myelinated axons` : how many myelinated axons are there per unit area or in the whole nerve? This parameter is not exposed through the web UI, default 29,140 axons / mm².
6. `# unmyelinated axons` : how many myelinated axons are there per unit area or in the whole nerve? This parameter is not exposed through the web UI, default 128,000 axons / mm².
7. `Afferent/efferent ratio` : how many afferent (sensory) axons are there for every efferent (motor) axon? This parameter is not exposed through the web UI, default 4 afferents / efferent (80% afferent).


## Outputs

1. `axon-population.mat` : -v7 matfile containing three variables: `axons` (generated axon populations for myelinated afferent, myelinated efferent, unmyelinated afferent, and unmyelinated efferent axons), `nerve` (processed nerve contour data), and `axon_models` (passed forward from input data). 
2. `axon-population.svg` : SVG graphic of the axon positions generated within the fascicles. 


## Axons.mat variable definitions. 

This v7 mat-file contains population distributions and simulated membrane currents for propagating action potentials generated using [ViNERS](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Models/membrane_currents.m). Specifically, this mat-file contains:
- `nerve (scalar struct)` : placeholder nerve geometry (unit square)
- `axon_population ( struct array, n=4 )` : randomly generated sample of axon diameters, fibre diameters, g-ratios, and grouping of axons into 24 clusters for simulation purposes. Each struct describes a different axon population: in order, myelinated afferents, myelinated efferents, unmyelinated afferents, and unmyelinated efferents. 
- `Gaines`, `MRG`, and `Sundt`: Simulation results for the three [axon models](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Models/axon_model.m) implemented in ViNERS. Each of these scalar structs has 2 fields: `simulation (24 x 1 struct array)` and `summary (24 x 1 struct array)`. The summary has the threshold (in intracellular nA), spike velocity (in m/s), and spiketime (relative to the initiating stimulus) for each representative propagating action potential. The simulation data field contains the processed NEURON output, including simulated membrane potential profiles for a node and adjacent internodal segments and the input simulation parameters. 



