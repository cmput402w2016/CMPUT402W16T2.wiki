#Requirements Specification

## Use Cases:

### 1- Run With Command Line Interface
1. User specifies video file of traffic camera footage and the world coordinates in the specially formatted string.
2. System captures a frame and isolates the moving blobs as a set of keypoints
3. System compares each keypoint to the previous frame's keypoints by finding the closest matching target and then calculating the angle between the points.
4. System uses the calculated angle to group the sum of the counts.
5. System repeats over the interval
6. After the interval the system averages the vehicle counts over the number of frames
7. System posts the packet, along with the any of the 5 most recently created packets that have a failed return code from being posted, to the server set up by Team 1 
8. System writes the posted data with success flag 1 to a local log file 
9. System repeats steps 2-7 until terminated, or end of file is reached.

3.1 No keypoints stored
    The system does not compute an angle for the vehicle. All keypoints that cannot be sorted are evenly distrubuted among the possible groups so that the overall volume remains the same, even though the final counts are not perfectly true representations, overall, the general weights are accurate.

3.2 No keypoint can be found nearby
    A minimum distance threshold ensures angles are only computed between related points. If no such point exists, it is just logged as a keypoint for the next iteration.

4.1 No cars are detected
    The log records 0 vehicles and posts it as before; no traffic is still useful data

6.1 Packet fails to send
    The packet is written to the logfile with a -1 flag indicating fail so it will attempt to be rewritten 5 more times
