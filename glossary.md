_Subject to change as the program evolves_


+ **blob**: a section of continuous pixels as found by opencv using a blob filter. Will be counted as one vehicle by the program. Represented by a keypoint.
+ **cluster**: a selection of continuous pixels from the subtracted image that may contain 0 or more vehicles in it
+ **image**: an opencv representatino of a bitmap that is able to be manipulated by the opencv library of functions
+ **keypoint**: opencv object used to define a blob. Each blob is defined by a keypoint
+ **log file**: a set of packets
+ **log controller**: a class that manages writing to the log file, and posting it to Team 1's cloudera server every minute
+ **noise**: the pixels that are shown in the subtracted image which do not represent a moving vehicle
+ **packet**: a JSON object that represents traffic over a 10 second period. Contains the timestamp of the first frame, and the average vehicle count over all the frames in that 10 second period. Internally processed as a python dictionary but can write itself as a json object
+ **server data**: a dictionary containing all the required information to establish a secure connection to Team 1's server
+ **subtracted image**: a frame from the video that has had the moving pixels isolated. May contain noise.
**vehicle**: coordinates of a bounding box that tightly surround a blob. Can be drawn on top of a frame.
+ **frame**: a single image from the traffic camera video opened as an opencv Image object
+ **video**: an opened video file using opencv VideoCapture.
+ **video controller**: the primary class that manages the video file and sends information to the log controller
+ **vehicle list**: a set of bounding boxes that surround the vehicles detectable in the frame. The cardinality of this list is the equal to the reported vehicle count in a packet.
