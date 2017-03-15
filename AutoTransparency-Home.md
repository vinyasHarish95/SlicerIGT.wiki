# AutoTransparency
Last Edited: March 14th 2017 by Vinyas Harish

![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/AutoTransparency/Resources/Icons/AutoTransparency.png)

A project for CISC472 W17 at Queen's University using 3D Slicer and SlicerIGT.

## Purpose
AutoTransparency offers a way to keep a model of interest continuously in view even when other models are present in the scene by adaptively changing the transparency of other models.

## How does it work?
AutoTransparency works by drawing a cone around the target model (the one that will always remain visible) based on drawing a cone around that model based on the dimensions of the target model's polydata and the position of the camera. In essence, the target model is always 'bounded' by the cone and the cone is redrawn whenever the target model's position or camera's position changes. 

The [vtkbioeng](http://www.bioengineering-research.com/software/vtkbioeng) collision detection filter is used to check if models intersect the cone surrounding the target, sending a signal to the program to change the transparency of the intersecting models. This ensures that the target model is never occluded from view. 

## Getting Started
1. Install the latest nightly version of 3D Slicer for your platform from the official 3D Slicer [downloads](http://download.slicer.org/) page.
2. Open the Extension Manager (shown in the red rectangle below).
![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/Screenshots/ExtensionInstaller.png)
3. Download SlicerIGT and SlicerRT, found in the extension manager.  SlicerIGT has support for model creation while SlicerRT has support for collision detection. 

![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/Screenshots/InstallIGT.png)
![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/Screenshots/InstallRT.png)

4. Check out the AutoTransparency repository on GitHub to a location on your computer.
5. Open the 3D Slicer 'Settings', select 'Modules' in the side bar, click on the '>>' button, and then the 'Add' button. A file browser window will open, allowing you to specify the location of where you checked out the AutoTransparency module. 
![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/Screenshots/AccessAddButton.png)

![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/Screenshots/AddAdditionalModulePath.png)

6. The AutoTransparency module can be found under the 'Modules' dropdown and under the 'IGT' category. 
![](https://github.com/vinyasHarish95/SlicerIGT/blob/master/AutoTransparency/Screenshots/AccessAutoTransparencyModule.png) 
