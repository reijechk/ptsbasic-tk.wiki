# ptsbasic-tk wiki

## Introduction

This repository implements a re-creation of DEC paper-tape BASIC, in PDP-11 assembly, revised for compatibility with the PiDP-11 kit.
In the spirit of vintage computing, the project's source files and tools are paper-tape images and are intended to be run, standalone, on classic PDP-11/70 hardware, or within the SimH emulation of a PDP-11/70, such as the PiDP-11 kit. 

The need for this implementation is due to incompatibilities with the original DEC release and the more modern hardware of the PDP-11/70 which the PiDP-11 emulates. On the 11/70 system, although the original paper-tape will start (as described in the "Running PTS BASIC" reference below), use of trigonometric and logarithmic mathematical operations (SIN,COS,TAN,EXP,LOG) will encounter errors. Values returned from these functions are either wildly out of range, or will cause a halt at a trap address.
This revised implementation corrects these problems, and runs correctly on 11/70 systems. 

## References

* PDP-11 handbook, http://www.bitsavers.org/pdf/dec/pdp11/handbooks/PDP11_Handbook1979.pdf

* PTS BASIC, http://www.bitsavers.org/pdf/dec/pdp11/lang/basic/basic_pts/DEC-11-AJPB-D_PDP-11_BASIC_Programming_Manual_Dec70.pdf 

* PiDP-11, https://obsolescence.wixsite.com/obsolescence/pidp-11

* SimH, http://simh.trailing-edge.com/

* Running PDP-11 Paper Tape BASIC, https://avitech.com.au/?page_id=709


