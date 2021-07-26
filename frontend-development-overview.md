# Front-end

The web front-end is written in python, using [Dash](https://plotly.com/dash/) as the underlying web framework. This framework is a lightweight framework for specifying single-page apps in Python using a small amount of code: HTML layout, CSS, and component callbacks (written in Python and interpreted by React.js under the hood) can all be written in Python in a small number of 

The [git repository](https://github.com/SPARC-FAIR-Codeathon/oSPARC-VNS) has two key folders: `/frontend` and `/backend`. The backend folder contains all of the code and example model inputs and outputs for the modules deployed on oSPARC, and is not needed for the front-end to function. Inside of `/frontend` are two folders: `/app` (containing all of the python code for the Dash deployment) and `/data` (containing all of the 'common' data and user-uploaded data, as well as generated model outputs). The web-app uses the `data` directory and will create folders within this directory as needed. 

## `/frontend/app/app`

This folder contains the following python files which contain the app:
- `webpage.py` : 'main' python module defining routing and starting the server with the appropriate settings.
- `page_setup.py` : defines layout and callbacks for the page where users can set up a model. Chained callbacks are used to update the UI when the user changes selection. `dcc.Store` elements are used to store 'working' copies of the nerve geometry and array configuration. Also contains placeholders which we hope to eventually replace with a proper lightweight database for correctly implementing multi-user and auth (not currently implemented). 
- `page_results.py` : (still under construction) defines layout and callbacks for interactive viewing of results. 
- `graphics.py` : defines matplotlib figures to visualise device and nerve configuration and (eventually) plotly graphics for visualising model outputs.
- `user_files.py` : defines IO functions to interact with filesystem, including getting / setting model files. 

- `middle_layer.py` : defines services which are supposed to run in the background when a user presses 'run' 

The website can be run in -debug mode (`python page_setup.py` instead of `python webpage.py`) to view the callback graph. 




## `/frontend/app/data`

- `/data/share/array` - pre-generated array geometries. The 'select a device' and 'select a device family' dropdowns are populated from the json files in this directory. See `index.json`. 
- `/data/share/axons` - pre-simulated axon membrane current files for [module axon population](oSPARC-modules-Axon-Populations) and `index.json` from which the drop-down in the web app is populated. 
- `/data/u/{{user.id}}/{{session.id}}` - user- and session-specific data. This is where user data is uploaded: when the user saves or uploads a device json file, that device is saved to this directory. 

The architecture that we have implemented uses the server filesystem to save the model input files which are used by oSPARC. 

The 'core' 