# How to use the web interface

This shows the fundamentals for how to use the web interface. If you have any issues or experience buggy behaviour, please [submit an issue](https://github.com/SPARC-FAIR-Codeathon/oSPARC-VNS/issues/new/choose)

## Set up your simulation

[[/images/frontend-setup.png|front end set up (screen capture)]]






## View your simulation results

Demo 1 here, 

others coming "soon"



## setting up a localhost for the web interface

#### First-time set-up:
The web interface is build using Python and Dash. If you have not already done so, we recommend you download a package manager such as [Anaconda](https://www.anaconda.com/). This will install a number of Python utilities, including Anaconda Prompt, an enhanced command-line shell. You will also need to download [this git repository](https://github.com/SPARC-FAIR-Codeathon/oSPARC-VNS). 

In the anaconda prompt, navigate to the location from which you will run oSPARC-VNS using `cd`. Here, run `conda create --name oSPARC-vns --file requirements.txt` to install the python libraries needed for Dash and oSPARC-VNS. You will also need an oSPARC API key to use the run button (see the [oSPARC API documentation](https://itisfoundation.github.io/osparc-simcore-python-client/#/)). 

#### To launch the web-server:
If you have not already done so, in the anaconda prompt, navigate to the location from which you will run oSPARC-VNS using `cd`.  The command `conda activate oSPARC-vns` will 'turn on' the packages needed to launch the oSPARC-VNS webpage, and `python webpage.py` will start the server. From there, navigate to [http://127.0.0.1:8050/](http://127.0.0.1:8050/) to see the web interface hosted on your local machine. 



