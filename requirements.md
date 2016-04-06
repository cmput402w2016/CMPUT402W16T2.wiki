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


2- Run With Graphic User Interface
DEPRECATED IN SPRINT 3.
1. User runs main.py with no arguments
2. System displays tkinter window
1. User clicks File>Open to select video file
4. System shows a file explorer window
2. User chooses video file stored locally on computer
3. System displays path to the file the user selected
3. User clicks "Play" button
4. System runs the video in the upper left region of the window
7. System records counts of vehicles over every Interval
8. After the interval the system averages the vehicle counts over the number of frames
9. System posts the packet, and any of the most recent 5 packets that failed, to the server set up by Team 1 
10. System writes the posted data with success flag 1 to a local log file
11. System repeats steps 6-10 until the video is stopped or reaches the end of the file.

11.1 User presses Stop Button
     Video runs the remaining interval and then pauses the video until pressed again, upon which the procedure resumes from the paused location

##Optional specifications
In addition to these required specifications, the following are additional features that would like to be implemented if time allows.
* In addition to volume, calculate and report average velocity of the vehicles over the interval
* Analyze video from a live RTP feed instead or a locally stored file.
* By end of Sprint 2, we have no live feed data available. OpenCV offers cross platform support for .mp4 files which are being used for the sample data. 
***
