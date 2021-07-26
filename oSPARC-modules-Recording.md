# Extracellular Recording Simulator

This module combines the generated axon population with the extracellular sensitivity fields computed in EIDORS to simulate recordings of naturally-occurring activity





## Population activity specification
The default is to simulate 3 replicates at a population coherence setting of "1" (i.e. the degree to which different axons within the population deviate from the population average). If no input is supplied, a default simulation of time-stationary (Poisson) spiking at 0.2 and 2 imp/s/axon is conducted. 

- `flat[r1, ...]` : simulate time-stationary (Poisson) spiking, in imp/s/axon. 
- `burst[b1,p1,w1, ...]` : simulate one or more epochs of bursts of spikes. `b1` is the 'maintained' rate, `p1` is the spike-rate at the peak of the burst, and `w1` is the width (FWHM) of the time-course of the activity burst. 
- `[]_r#` : simulate a specified number of replicates instead of the default 3
- `[]_c#` : simulate a specified intra-population spike-rate variation

More fine-grained control of the simulated population activity can be obtained by using an XML file to specify the spike-times and unit ids as follows: 

## Spike-time XML files

An input spike-time file specifies the identity of each spike to an axon in a population. 
The following is the most 'efficient' schema for storing spike-times:
```xml
<spiketimes>
  <configuration file="filename">
    <parameter name="z_ref" value="0"/> <!-- where along axons are spike-times measured? -->
    <parameter name="time_unit" value="ms"/>
  </configuration>
  <epoch ...>    
    <population id="..." ...>
      <unit id="1">
        -36.7667 -36.0667 -35.0000 -33.5333 ... 
      </unit>
      <unit id="2">
      ...
    </population>
    <population id="..." ...>
    ...
  </epoch>
  <epoch ...>    
    <population id="..." ...>
      <unit id="1">
        ...
</spiketimes>
```

The following additional schemas are defined:
```xml
<!-- population_ID as attribute of each unit -->
<epoch ...>
  <unit id=... [type="{1|2|3|4}"]>
    -36.7667 -36.0667 -35.0000 -33.5333 ... 
  </unit>
</epoch>
... 
<!-- population_ID embedded in unit_id -->
<epoch ...>
  <unit id="index.pop_id">
    -36.7667 -36.0667 -35.0000 -33.5333 ... 
  </unit>
</epoch>
...
<!-- No explicit population_ID, units numbered continuously -->
<epoch ...>
  <unit id="index">
    -36.7667 -36.0667 -35.0000 -33.5333 ... 
  </unit>
</epoch>
...
<!--  No grouping of spikes by unit 
      (also compatible with the above 2 pop_id embedding schemes) -->
<epoch>
  <spike u=id t="-36.7667" [p="2"]/>
  <spike u=id t="-36.0667" [p="2"]/>
</epoch>
```
The division of data into epochs is optional. 

In addition to the spike-time data, 
