
## Inputs

The nerve-mesh module uses three input files: `array.json, nerve.xml, nerve-config.json`

These files specify the array geometry, the source nerve anatomy, and any translation / rotation / manipulation of the nerve geometry (e.g. to center the nerve within the array). The syntax of these files is given below.

[/data/share/array/](https://github.com/SPARC-FAIR-Codeathon/oSPARC-VNS/tree/main/frontend/data/share/array) has several example files for different array designs, and users can use the front-end to compose new array files. 

## Limitations

One major limitation of the current iteration of the mesher is that it will (probably) fail for nerves which have multiple fascicle interiors within a single fascicle exterior; this is a current limitation of ViNERS which has not yet been fixed. 

## Outputs

this oSPARC module generates one output, `eidors-mesh.mat`, which is used by [module EIDORS EM solver](oSPARC-module-fields). 

This -v7 matfile contains an EIDORs object composed of the following variables: 

- `nodes [n_nodes x 3 double]` : XYZ coordinates of each mesh node
- `elems [n_elems x 4 uint32]` : node indices of each tetrahedral element of the mesh
- `boundary [n_BT x 3 uint32]` : node indices of each triangular surface element of the mesh
- `boundary_numbers [n_BT x 1 double], all ones`
- `gnd_node [1]` : ignored as revised later.
- `electrode [1 x n_electrodes struct]` : name, node indices, and contact impedance for each electrode
- `solve, jacobian, system_mat, type` : `eidors_default` (ignored)
- `object_name {n_objects x 1 cell of string}` : list of names for each mesh object (electrode, fascicle, domain, etc).
- `object_id {n_objects x 1 cell of uint32}` : list of element indices for each mesh object, i.e. which elements make up this object? (see eidors mat_name, mat_indices)


## Array JSON syntax

The array json is specified using the following syntax: 
```js
{'array':{
    'Name': '{{array-name}}', // array name
    'DOI': '{{reference-doi}}', // whence this design?
    'Template': '~/input/cuff', // or ~/input/planar-array
    'ElectrodePositions': [[ x1, 0, z1 ], [x2, 0, z2], ... ], // in mm, nElectrodes x 3
   ('ElectrodeAngle':[0,180, ...],) // in deg, nElectrodes x 1
    'ElectrodeTypeIndex': [1,1 ... ], // if some electrodes are different shapes/sizes? 
    'ElectrodeDimensions': [[ w1, t1, h1]], // in mm, nTypes x 1
   ('ElectrodeKind':['rectangle'],) // or 'circumference' or 'circle', nTypes x 1
   ('ElectrodeRadius': [r1, ...],) // for the nth circular electrode, what is the radius?
    'InsetDepth': y1, // in mm

    'carrier':{ // properties of electrode array (for input/cuff):
      'cuff_IDx': x0, // width of cuff in mm
      'cuff_IDy': y0, // height of the cuff in mm
      'cuff_IDr': r0, // radius of the ID corners in mm
      'cuff_length': z0, // length of the cuff along the electrodes 
      'cuff_thickness': t0, // thickness of the insulator wall, should be >= insetDepth + max(ElectrodeDimensions[:,2])
    },

    'carrier':{ // properties of electrode array (for input/planar-array):
      'c_len': x0 // length along nerve
      'c_wid': y0 // width perpendicular to nerve
      'c_thickness': t0, // thickness of the insulator wall
      'c_radius': r0 // radius of the carrier corners 
   }
 },
 'mesh':{ // mesh properties
    'MeshLengthMax': 0.2, // target size of mesh elements far from the nerve
    'DomainSize': [x0+2,y0+2,y0+2] // length, width, and height of simulation domain in mm
 }
}
```

For `ElectrodePosition`, X specifies position along the nerve, Y should be 0, and Z specifies position perpendicular to the nerve. For cylindrical cuff electrodes, 'ElectrodeAngle' should be used instead of the 'Z' parameter of ElectrodePosition. 

`InsetDepth` specifies how deep into the insulated electrode carrier each electrode is placed. The web interface uses this value as a scalar but this value can also be supplied as a nTypes x 1 list. For rectangular cuff electrodes, half of the internal height (`carrier:cuff_IDy`) must be added to this to correctly position the electrodes. Negative InsetDepth will result in electrodes protruding from the carrier. 

To specify a traditional cylindrical nerve cuff electrode with diameter `cuff_IDx`, set `cuff_IDy` = `cuff_IDz` and `cuff_IDr` = `cuff_IDx/2 - 0.01`

The oSPARC-based parser will ignore comments indicated with `//` until end-of-line but the web-based front-end will treat these as invalid json. 

Getting an array with a mix of different kinds of electrodes may take some experimentation. 


## Nerve JSON syntax

```js
{ "nerve": {
    "xRotate": -5, // degrees
    "xMove": [-1000,  -700], // µm (example)
    "zRange": 12, // mm, should match {'mesh':DomainSize[1]}
    "meshList": [ "Fascicle", "Epineurium" ], // remove 'Epineurium' to compute a mesh with fascicles only
    "MeshLengthFascicle": 0.05, // target size of mesh near nerve, mm
  }
}
```

These values can be set up via the web interface. If the nerve or epineurium clips through the array, the meshing process will fail in unpredictable ways so if the meshing process produces an error, this should be the first thing you check. 


