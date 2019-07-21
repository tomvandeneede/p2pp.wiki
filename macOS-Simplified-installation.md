# Introduction

The Simplified MAC OSX installation attempts to do away with the need to do terminal actions to make scripts executable.  It has been tested on macOS Mojave 10.14.5 but should work with other versions of the OS equally well

# Download

Instead of downloading using the `Clone and Download` button on the github page, browse through the list of files and click on a file named `p2pp_mac.zip`   

This should open a new page where you are able to download this zip-file to your local system.

# Installation

Double click the downloaded file.   It will generate a new folder with the p2pp installation.  This folder will be named **p2pp_dist**.  You can now move this folder to the destination where you want it installed (or you just leave it in the downloads folder as many do...).

Now go into the p2pp_dist folder.   Double click the file **p2pp.command **that you find in this folder to execute it.

> As this is a downloaded application, macOS may prevent you from executing it.   You can also grant an exception for a blocked app by clicking the “Open Anyway” button in the General pane of Security & Privacy preferences. This button is available for about an hour after you try to open the app. (You will only need to do this one time after installation)
To open this pane, choose **Apple menu > System Preferences, click Security & Privacy**, then click **General**.

On startup of this file two things will happen.
1. A p2pp status window will pop up and it contains the exact information you need to enter in the Slic3r/PrusaSlicer post processing command window. Just copy the text shown in bold characters. 
2. A terminal window will pop up. There is no need to do anything in this terminal windows. Just close it when you are done.

If you need to, you can always repeat the above step, should you forget the information provided or maybe moved the installation to another folder.

The step above is a proof p2pp was installed correctly and you can move to the slicer configuration.

# PrusaSlicer/Slic3r configuration


Complete the steps in the [Readme file](https://github.com/tomvandeneede/p2pp) to complete the configuration in Slic3r/PrusaSlicer.  

Happy printing