## Format-related information
File used to set the points in space which the camera will use in its path (like the file name denotes, it's a rail camera). The points are always relative to the world's origin, so setting all entries with the same coordinate would make a fixed-position camera (it would still rotate to follow the player).
## Conversion-related information
* Block sections have been observed to always contain 5 positions entries, therefore at reimport, the JSON parser expects to always encounter 5 entries.