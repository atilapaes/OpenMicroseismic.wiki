# Welcome to the OpenMicroseismic wiki!

Software Structure is presented as following. 

## 0. Loading of project info and store in database.

0.1 Loading geometrical and geoposition info.

0.2 Loading of Well logs and pre process as mentioned in papers.

0.3 Perfshot event detection and quality control. Plot waveforms, timeline, and geometry.

0.4 Calculate the geophone orientation and store in the database.


## 1. Signal pre-processing.

1.1 DC removal.

1.2 Bandpass filter (cut culture noise, high frequencies and harmonicas.

1.3 Use of geophone orientation to rotate data.


## 2. Event detection.

2.1 Use energy stacking for event detection.

2.2 Split the full waveform of Potential Events from the dataset.

2.3 Individual event analysis.

2.3.1 (Implement in the future a script to classification of events).

## 3. Arrival-time picking.

3.1 P and S-arrival time picking (implement simplest algorithms for that).


## 4. Magnitude Estimation (Look for projects in Obspy for this step).

## 5. Source mechanisms.

##[[Installation| Installation]]##
##[[Python Code Tips| Python-tips]]##