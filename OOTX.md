# OOTX

OOTX (Omnidirectional Optical Transmitter) is the name of the IR-LED array that can be found on all modern base stations.
It is used to signalize the tracked objects that a laser sweep is about to start.
Each time one of the two rotors reaches its 0° mark the LED array is turned on for a fraction of a second.
The length of this synchronization pulse encodes 3 bits of data of which 2 bits are used by the receiver to identify the laser axis and base station (in TDM mode), and the remaining bit is used to send a bigger data structure called OOTX Frame bit-by-bit over multiple sync pulses.

## Hardware

TODO

## OOTX Pulse Length

There currently are 8 possible pulse lengths:

Name | base | rotor | payload | length (ticks) | length (µs)
-----|------|-------|---------|----------------|------------
j0   | 0    | 0     | 0       | 3000           | 62.5
j1   | 0    | 0     | 1       | 4000           | 83.3
k0   | 0    | 1     | 0       | 3500           | 72.9
k1   | 0    | 1     | 1       | 4500           | 93.8
j2   | 1    | 0     | 0       | 5000           | 104
j3   | 1    | 0     | 1       | 6000           | 125
k2   | 1    | 1     | 0       | 5500           | 115
k3   | 1    | 1     | 1       | 6500           | 135

Given a measured pulse length the best match can be chosen from the table above.  
The *base* bit determines which base station sent this sync pulse. The exact meaning is currently unknown and has to be investigated further.  
The *rotor* bit determines which rotor axis caused this sync pulse.  
The *payload* bits of consecutive sync pulses of a base station concatenated together form the OOTX Frame.

Conversion of the 3 bits to pulse length: length = 3000 + rotor\*500 + payload\*1000 + base\*2000


## Distinguishing Sync Pulse and Laser Sweep

TODO
[Probably different length ranges. Sync pulse also hits all photodiodes at the same time, laser doesn't...]



## OOTX Frame

TODO
