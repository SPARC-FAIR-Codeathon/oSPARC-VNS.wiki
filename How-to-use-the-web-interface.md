# How to use the web interface

This shows the fundamentals for how to use the web interface. If you have any issues or experience buggy behaviour, please [submit an issue](https://github.com/SPARC-FAIR-Codeathon/oSPARC-VNS/issues/new/choose)

## Set up your simulation

[[/images/frontend-setup.png|front end set up (screen capture)]]

1. Select a device from the "select a device" drop-down menus at the top left.
2. Upload the nerve anatomy to simulate using the drag-and-drop on the top right.
3. Use the x, y, and rotation sliders below the nerve anatomy drag-and-drop to position the nerve inside the array.
4. Customise the array using the electrode configuration and/or electrode carrier menus on the bottom left.
5. Select an axon population type from the menu on the right below the nerve position sliders
6. Save your device configuration and nerve configuration.
7. Select a simulation type (currently the viewer is only implemented for the "fields only" simulation result). 
8. Optionally, enter an email address for your results to be emailed to (still to be implemented)
9. Run model. This transfers the model configuration and nerve anatomy to oSPARC, where a mesh will be generated and solved for the electrical fields, an axon population for this nerve geometry will be generated, and (if selected) extracellular recordings will be generated. 


## View your simulation results

Demo coming "soon".



## setting up a localhost for the web interface

#### First-time set-up:
The web interface is build using Python and Dash. If you have not already done so, we recommend you download a package manager such as [Anaconda](https://www.anaconda.com/). This will install a number of Python utilities, including Anaconda Prompt, an enhanced command-line shell. You will also need to download [this git repository](https://github.com/SPARC-FAIR-Codeathon/oSPARC-VNS). 

In the anaconda prompt, navigate to the location from which you will run oSPARC-VNS using `cd`. Here, run `conda create --name oSPARC-vns --file requirements.txt` to install the python libraries needed for Dash and oSPARC-VNS. You will also need an oSPARC API key to use the run button (see the [oSPARC API documentation](https://itisfoundation.github.io/osparc-simcore-python-client/#/)). 

#### To launch the web-server:
If you have not already done so, in the anaconda prompt, navigate to the location from which you will run oSPARC-VNS using `cd`.  The command `conda activate oSPARC-vns` will 'turn on' the packages needed to launch the oSPARC-VNS webpage, and `python webpage.py` will start the server. From there, navigate to [http://127.0.0.1:8050/](http://127.0.0.1:8050/) to see the web interface hosted on your local machine. 



