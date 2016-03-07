_Subject to change as the program evolves_


+ **blob**: a section of continuous pixels as found by opencv using a blob filter. Will be counted as one vehicle by the program.
+ **cluster**: a selection of continuous pixels from the subtracted image that may contain 0 or more vehicles in it
+ **log file**: a set of packets that is written to a local text document and to Team 1's cloudera server
+ **noise**: the pixels that are shown in the subtracted image which do not represent a moving vehicle
+ **packet**: a JSON object that represents a vehicle count and a date/time stamp
+ **vehicle**: coordinates of a bounding box that tightly surround a blob. Can be drawn on top of a frame.
+ **frame**: a single image from the traffic camera video opened as an opencv object and can be manipulated and drawn on.
+ **vehicle list**: a set of bounding boxes that surround the vehicles detectable in the frame. The cardinality of this list is the equal to the reported vehicle count in a packet.
+ **subtracted image**: a frame from the video that has had the moving pixels isolated. May contain noise.