# Point and Click Mechanics
## Hidden Map Duplicate
"Hidden Map Duplicate" is a straightforward approach to develop a point and click mechanics in Processing. This approach consists in duplicating each scene in two images: the first visible to the player retains its visual characteristics, the second one works as a kind of mask in which everything but the interactive elements is removed and each interactive area is defined with a different colour. It is good practice to use PNG format to keep the colours exact instead of a JPEG which due to compression might add colour noise. 

In Processing the two images are loaded and  only the first visual is shown to the player. The second is analysed by using the GET function to pick a pixel from it corresponding to the mouse position. The colour extracted from the image is than compared to a map and the consequent action is applied using for example a switch-case.



