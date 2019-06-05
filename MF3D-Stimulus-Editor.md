We provide a graphical user interface (GUI) programmed in Matlab ([`MF3D_StimEditor.m`]()) to help users of the MF3D  R1 stimulus set select, load, edit, analyse and save the images that they wish to use in their experiments. The GUI is intended to provide an easy way for users to select subsets of the 14,000 images and apply simple image manipulations without requiring them to write their own code. However, the code can easily be adapted by users who wish to perform other operations that are not currently implemented in the GUI.

## Getting started
After the MF3D R1 stimulus set has been downloaded from Figshare, the folders must be unzipped and reorganized into the directory structure that the GUI expects. To simplify this process, we've provided a script ([`MF3D_Reorganize.m`]()) that will perform these steps for you, which only needs to be run the first time you use the GUI and accompanying code. Follow these steps:
* Download the MF3D R1 stimulus set from Figshare by selecting the 'Download All' button
* Download or clone this GitHub repository
* Open Matlab, navigate to the 'MF3D' folder and run [`MF3D_Reorganize.m`]()
* The script requires permissions to move the code and image files around

The parameters used to generate each image in the MF3D R1 stimulus set are provided in the accompanying spreadsheets (.csv files) - one for the expression set and another for the identity set. When the GUI is initialized it first reads these data into Matlab. 

## Stimulus selection
The stimulus set contains 14,000 images, which is more than a single experiment is likely to need. In order to simplify the selection of a subset of the stimuli, the top panel of the GUI allows the selection by stimuli by a variety of parameters. 

## Image masking

## Cropping and rescaling

## Image analysis