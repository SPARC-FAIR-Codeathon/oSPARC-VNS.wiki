# Outcomes from the 2021 SPARC FAIR Codeathon

Prior to the scope of the codeathon, we had developed a large MATLAB-based model for visceral nerve stimulation and recording [ViNERS](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS). 

During the codeathon, we developed (from scratch) a web-based front-end to visualise model inputs and outputs using [Dash](https://plotly.com/dash/), a python-based web framework for data apps. We deployed 4 new modules to oSPARC which provide an oSPARC-based implementation for three of the 'base' modules from ViNERS (the [nerve mesher module](oSPARC-modules/mesher), the [EIDORS field computational module](oSPARC-modules/fields), and the [axon population generation module](oSPARC-modules/axon-population)). We also deployed one module which combines the output of these modules into a simulated output file 



Each model deployment consisted of writing a Matlab-based wrapper to translate from the fixed-input command-line interface used by oSPARC to the [flexible command-line-style](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Tools/opts_to_args.m) interface used by ViNERS and compiling the modules using the Matlab compiler. 

Within the scope of the codeathon, we made the following additional upgrades to the model itself: 
- added support for rectangular and cylindrical nerve cuff electrode arrays in module mesher
- added support for nerve epineurium in addition to fascicle geometry in module mesher. 
- the [axon population module](oSPARC-modules/axon-population) was completely redesigned: in ViNERS, [axon populations](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Models/axon_population.m) are generated from measurements from the literature and input nerve anatomy, and then [membrane currents](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/wikis/Models/membrane_currents.m) are simulated for a set of representative axons from the axon population. 

we have provided three axon populations: one dataset for axons in rat pelvic nerve, one dataset for axons from measurements in rat cervical vagus based on measurements by [Soltanpour and Santer (1996)](https://pubmed.ncbi.nlm.nih.gov/8884701/), and finally a dataset for axons from measurements in human infant cervical vagus by [Pereyra et al (1992)](https://pubmed.ncbi.nlm.nih.gov/1506849/). This final dataset was discovered during the codeathon and model input data was simulated using the existing ViNERS pipeline. 


In most cases, this second calculation is 




