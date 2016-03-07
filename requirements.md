#Requirements Specification

## Use Cases:

### 1- Run With Command Line Interface
1. User specifies video file of traffic camera footage
2. System captures the number of vehicles currently in the frame
3. System repeats over 10 seconds
4. System averages the vehicle counts over the 10 seconds
5. System posts the packet, and any of the most recent 3 packets that failed, to the server set up by Team 1 
6. System writes the posted data with success flag 1 to a local log file 
7. System repeats steps 2-7 until terminated, or end of file is reached.

6.1 Packet fails to send, written to log with -1 success flag

### 2- Run With Graphic User Interface
1. User clicks icon to select video file
2. User chooses video file stored locally on computer
3. User clicks "Analyze" button
4. System plays the video in half of the window
5. System posts log file on other half of the window
6. System captures the number of vehicles currently in the frame
7. System repeats over 10 seconds
8. System averages the vehicle counts over the 10 seconds
9. System posts the packet, and any of the most recent 3 packets that failed, to the server set up by Team 1 
10. System writes the posted data with success flag 1 to a local log file
11. System repeats steps 6-10 until the video is stopped or reaches the end of the file.

10.1 Packet fails to send, written to log with -1 success flag

##Optional specifications
In addition to these required specifications, the following are additional features that would like to be implemented if time allows.
* In addition to volume, calculate and report average velocity of the vehicles over the 5 second period
* Analyze video from a live RTP feed instead of a locally stored file.
