_Subject to change as the program evolves_

+ **subtracted image**: a frame from the video that has had the moving pixels isolated
+ **cluster**: a selection of continuous pixels from the subtracted image that may contain 0 or more vehicles in it
+ **noise cluster**: a set of pixels in the subtracted image that are found to not contain a vehicle
+ **vehicle**: a bounding box surrounding a subset of a cluster that is found by the analyzer function to look like a motor vehicle in traffic
+ **vehicle list**: a set of bounding boxes that surround the vehicles detectable in the frame
+ **packet**: output as a string to the specifications outlined by Team 1 that compose the Log File
+ **log file**: a set of written packets to a text file that can write itself to a local text document or to Team 1's cloudbera server