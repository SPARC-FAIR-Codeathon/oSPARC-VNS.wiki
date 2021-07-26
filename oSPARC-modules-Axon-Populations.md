# Axon population generator module

This module generates an axon population arranged in the supplied fascicle geometry. 

## Inputs
1. `axons.mat`: axon population. This
2. `nerve_anatomy.xml` (as input #2 

## Outputs


## Input axons.mat

This v7 mat-file contains population distributions and simulated membrane currents for propagating action potentials generated using [ViNERS](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Models/membrane_currents.m). Specifically, this mat-file contains:
- `nerve (scalar struct)` : placeholder nerve geometry (unit square)
- `axon_population ( struct array, n=4 )` : randomly generated sample of axon diameters, fibre diameters, g-ratios, and grouping of axons into 24 clusters for simulation purposes. Each struct describes a different axon population: in order, myelinated afferents, myelinated efferents, unmyelinated afferents, and unmyelinated efferents. 
- `Gaines`, `MRG`, and `Sundt`: Simulation results for the three [axon models](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Models/axon_model.m) implemented in ViNERS. Each of these scalar structs has 2 fields: `simulation (24 x 1 struct array)` and `summary (24 x 1 struct array)`. The summary has the threshold (in intracellular nA), spike velocity (in m/s), and spiketime (relative to the initiating stimulus) for each representative propagating action potential. The simulation data field contains the processed NEURON output, including simulated membrane potential profiles for a node and adjacent internodal segments and the input simulation parameters. 



