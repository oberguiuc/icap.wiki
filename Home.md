Welcome to the ICAP wiki!

![](https://raw.githubusercontent.com/obergshavefun/icap/master/web/icap.png)

![](https://raw.githubusercontent.com/obergshavefun/icap/master/web/drawing.png)

# Versions

Currently version 2.0 is in progress and is represented by the Github repository.  Version 1.6 is available in binary form from https://github.com/obergshavefun/icap/raw/master/Releases/ICAP-1.6.zip

# Examples

Tutorial data for version 1.6 is available from https://github.com/obergshavefun/icap/raw/master/Releases/tutorial.zip

Contained within the zip file is a PDF file that provides a detailed walk-through of the program.  To run the program, simply open the example input file and press the run button.

In addition, an example conveyance analysis with comparison to HEC-RAS and hand calculations was performed.  The report is available at https://github.com/obergshavefun/icap/raw/master/Releases/ICAP_conveyance_analysis.pdf

# Building ICAP

## Clone the Git repository

## Download Boost

Download a binary distribution or build Boost (http://www.boost.org/).  Place it in the icap/deps/boost directory (make sure that the contents of the Boost distribution are in that directory, not a subdirectory).  Alternatively, if it is located elsewhere you can make hard link (Linux) or junction point (Windows) to the icap/deps/boost directory.
