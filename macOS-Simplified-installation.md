# Introduction

The Simplified MAC OSX installation attempts to do away with the need to do terminal actions to make scripts executable.  It has been tested on macOS Mojave 10.14.5 but should work with other versions of the OS equally well

# Download

Instead of downloading using the `**Clone and Download**` button on the github page, browse through the list of files and click on a file named **p2pp_mac.zip**   

This should open a new page where you are able to download this zip-file to your local PC.

# Installation

Double click the downloaded file.   It will generate a new folder with the p2pp installation.  This folder will be named **p2pp_dist**

If you look in the folder you will notice that the p2pp.sh has disappeared but a new file called p2pp.command is there to replace it

If you double click on this file, 2 windows will open, one is a terminal window and the other is a p2pp status window that contains the exact information you need to enter in the Slic3r/PrusaSlicer post processing command.  Is includes the correct complete reference to the post processing script.  There is a second terminal window that you will have to click away after the p2pp window closes.

# PrusaSlicer/Slic3r configuration


Complete the steps in the [Readme file](https://github.com/tomvandeneede/p2pp) to complete the configuration in Slic3r/PrusaSlicer.

Happy printing