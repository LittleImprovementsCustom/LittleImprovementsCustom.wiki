> Note: This guide assumes you know how to use GitHub. If not, read [this](https://github.com/LittleImprovementsCustom/LittleImprovementsCustom/wiki/Using-GitHub) first.

This is a step-by-step walkthrough on adding modules to LIC.  
If you would like an example commit, check out [this](https://github.com/LittleImprovementsCustom/LittleImprovementsCustom/commit/17adbb8aae2087412ccb56d867b3018c6ea7b5e5).

## Deciding on an ID

Decide on an ID for your module, which is normally very similar to the name.  
For example, if my module's name was `Animated Campfire Items`, my ID would be `animatedCampfireItems`.  
Be sure to use [`lowerCamelCase`](http://wiki.c2.com/?LowerCamelCase).

## Adding the module files

Add the files for the resource pack into `/storage/modules/[moduleID]/`.  
Imagine the folder with the ID of your pack is the `/assets/minecraft/` folder of a normal resource pack.

## Adding the module icon

> Note: If this is a hidden (merged for incompatibilies) pack, this stage is not necessary. 

How to add the icon for the module. Usually this is just an upscaled version of a texture included.

Upscale the texture [here](https://lospec.com/pixel-art-scaler/) to a max size of 300 pixels tall or wide. Save as a `png` or `gif` file.  
Then, if it is a PNG, optimise it [here](https://tinypng.com/).

Once the icon is made, upload it to `/public/icons/` and name it the ID of your module, with the relevant file extension. For example, `honeyJar.png`

## Updating `modules.json`

Next, you need to add the data from your pack to [`/storage/data/modules.json`](https://github.com/LittleImprovementsCustom/LittleImprovementsCustom/blob/master/storage/data/modules.json).  
Open the file, create a new object to the array, and see [here](https://github.com/LittleImprovementsCustom/LittleImprovementsCustom/blob/master/CONTRIBUTING.md#modulesjson-layout) for the layout.

## Committing your changes

Commit and push your changes.  
If you're not confident using GitHub, check out [this guide](https://github.com/LittleImprovementsCustom/LittleImprovementsCustom/wiki/Using-GitHub).