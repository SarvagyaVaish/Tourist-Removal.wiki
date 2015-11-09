### Files and folders
- Script called TouristRemoval.py that can be passed a folder name as an argument.
- Image sets in folders located in the same directory as the script. 
- Each folder will have one "Primary" image and at least one "Secondary-x" image, where x corresponds to the image number. 

## Steps from the user's perspective

### Step 1
The main window displays the trivial blending result (the default blend we had in the panoramas HW) in the main window. 

![](http://imgur.com/2QFgBxI.jpg)

### Step 2
Have the user highlight a region to be replaced by clicking on "Highlight Obstacle" and clicking and dragging on the primary image.
(We should start with simple rectangular regions and work on free-form regions once everything else is done.)

![](http://imgur.com/Ek87WZa.jpg)

### Step 3
The user clicks "Erase Obstacle". A Wizzard that helps them erase the obstacle is shown. Changing the secondary image updates the primary image and clicking 'OK' will finalize the replacement. Clicking 'Cancel' closes the wizzard without making any changes.
(Depending on how smart we make the wizzard, we can have it automatically select a best guess secondary image to use for the region.)

![](http://i.imgur.com/w0cnIRj.jpg)

### Step 4
Write out the final image to disk.