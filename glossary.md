_Subject to change as the program evolves_
+ **contour**: a region of a subtracted image that opencv detects and saves as a bounding box
+ **image**: an opencv representatino of a bitmap that is able to be manipulated by the opencv library of functions
+ **interval**: the period of time that the video will be processed for before computing and logging the average
+ **log file**: a text file containing all JSON dumps of packets
+ **log controller**: a class that manages writing to the log file, and posting it to Team 1's cloudera server every minute
+ **min area**: the minimum size of a contour to be considered a vehicle
+ **noise**: the pixels that are shown in the subtracted image which do not represent a moving vehicle
+ **packet**: a JSON object that represents traffic over a 10 second period. Contains the timestamp of the last frame, and the average vehicle count over all the frames in that 10 second period. Internally processed as a python dictionary but written to a file and Team 1's server as a json object
+ **server data**: a dictionary containing all the required information to establish a secure connection to Team 1's server
+ **subtracted image**: a frame from the video that has had the moving pixels isolated. May contain noise.
**vehicle**: coordinates of a bounding box that tightly surround a blob. Can be drawn on top of a frame.
+ **frame**: a single image from the traffic camera video opened as an opencv Image object
+ **video**: an opened video file using opencv VideoCapture.
+ **video controller**: the primary class that manages the video file and sends information to the log controller