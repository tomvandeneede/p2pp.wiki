# P2PP Wiki

## P2PP Purpose
P2PP is a Prusa Slicer Post processing script that has been originally developed for the Palette 2 to offer seamless integration into the Prusa Slicer Gcode generation workflow, hens the maybe somewhat weid name P2PP - P(alette)2 P(ost)P(rocessor).   P2PP is installed on the same PC where PS is running as a separate program that Prusa Slicer will all at the very end of its processing cycle during the gcode export.

**BEFORE YOU START:**

p2pp is an independently developed post processing script designed to allow Palette+/2(S)(Pro)/P3(pro) users the ability to use Prusaslicer's advanced features natively directly from Prusaslicer. We test features before releasing but please understand you use this script at your own risk. We are not responsible for any damage caused.

## Upgrading P2PP

### From the current distribution way (dmg and zip files)

Just download the new version and unzip it over the version you want to upgrade.   No further action is needed.

### From an old installation method (using the Github master/dev code zips)

You will have to perform a download and installation as per new installation instructions.  There is no need to go through the full configuration again, you sill only need perform the steps in the chapter on "script configuration in PrusaSlicer"

## New installation...getting started
Thought the idea is to create a seamless experience the installation requires a fair bit of attention.   These pages are here to help you move towards a successful installation.    Remember that P2PP is community effort.   Keep that in mind when reaching out for help and in turn, when you feel you can contribute to solving other people's problems, please don't hesitate.

## Downloading P2PP

Starting with version 6.0.0 P2PP has undergone significant changes.  The tool is now available as a windows' application ZIP file or, a macOS' DMG file. from the [following location](https://www.dropbox.com/sh/q0vhg6u90a8wbox/AAB2jEGWGZBYlqXnTCLkojCla?dl=0) (under development/macOS of development/Windows folder)
You have to download the file with the latest version onto your computer and either unzip it to the location of your choice on a Windows machine or open the DMG and move the application over to the Applications folder on macOS.

As we speak, P2PP has been tested with PS2.3.   P2PP has been adapted to work with PS2.4 Beta 1 BUT keep in mind that PS2.4 is ongoing development and ongoing changes may impact P2PP compatibility.  We will do out best to get these issues ironed out as quickly as possible.

Support is only offered on the latest version.   If you encounter software incompatibilities, try to update to the latest version to see if your problem has been fixed in later release

## *** P2PP installations should now be downloaded from following locations ***

   
Versions as of 8.0.0 support PS2.4


Type | MacOS | Windows
----|---|---
CURRENT RELEASE |[DropBox Share ](https://www.dropbox.com/sh/81pvsrvrq6tvdkn/AAB1S9UDWx9yjB4C__nU-3Xca?dl=0) | [DropBox Share ](https://www.dropbox.com/sh/sb9tj3ct53vtrxm/AACRoFVT9nxTa--8SWFYFkWpa?dl=0)
OLDER RELEASES  | [DropBox Share ](https://www.dropbox.com/sh/prmlxam3hleyqny/AAC7gcW9MF7AbeWTEkJgXu-ma?dl=0)| [DropBox Share ](https://www.dropbox.com/sh/eqr3aw20ucm4c85/AADe2k8ngeoRNlJQOAYUB3Ofa?dl=0)

The new file comes with a python version, including all required libraries in a single distribution.   This should make P2PP immune for changes to the Python environment on your computer or installation of other versions of the needed libraries

Downside is that the new files have grown quite a bit bigger...


## Basic Installation instructions:

* [ Reference Configurations ](https://github.com/tomvandeneede/p2pp/wiki/Reference-Configurations) (Quick Start)
* [ P3 Setup Manual ](https://github.com/tomvandeneede/p2pp/blob/master/docs/P2PP%20P3%20Setup.pdf) [software install / config]
* [ P2 Setup Information ](https://github.com/tomvandeneede/p2pp/blob/master/docs/P2PP.user.manual.pdf) [configuration only / install see P3 docs]
* [ FIrst Print Calibration for P2](https://github.com/tomvandeneede/p2pp/wiki/First-Print-Calibration-%5BP2%5D)
* [ Uploading files to P3](https://github.com/tomvandeneede/p2pp/wiki/Uploading-files-to-P3)
* [ Purge Length Calculation ](https://github.com/tomvandeneede/p2pp/wiki/Purge-length-calculation)
* [ Generating GCODE for the BLOBSTER attachment](https://github.com/tomvandeneede/p2pp/wiki/BLOBSTER)



## If you need assistance

* [ P2PP Community help ](https://www.facebook.com/groups/591271211347189/) on facebook for P2PP related issues
* [ Mosaic Palette Users ](https://www.facebook.com/groups/mosaic.users) on facebook Hardware related issues
* [ P2PP Github Discussion Forum](https://github.com/tomvandeneede/p2pp/discussions/117)

## Acknowledgements

Thanks to.....
Tim Brookman for the co-development of this post processing script.
Klaus, Khalil ,Casey, Jermaul, Paul, Gideon,   (and all others) for the endless testing and valuable feedback and the ongoing P2PP support to the community...it's them driving the improvements...


## Make a donation...

If you like this software and want to support its development you can make a small donation to support further development of P2PP.

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=t.vandeneede@pandora.be&lc=EU&item_name=Donation+to+P2PP+Developer&no_note=0&cn=&currency_code=EUR&bn=PP-DonationsBF:btn_donateCC_LG.gif:NonHosted)



## **Good luck & happy printing !!!**





