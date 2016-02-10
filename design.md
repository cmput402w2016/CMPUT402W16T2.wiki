#Requirements Specification

## Use Cases:

### 1- Run With Command Line Interface
1. User specifies video file of traffic camera footage
2. System captures the number of vehicles currently in view of the camera.
3. System posts the data to the server set up by Team 1 which will input the data to their database.
4. System writes the posted data and a success flag to a local log file
5. System repeats steps 2-5 every 10 seconds until the video reaches the end of the file or the user terminates the program

### 2- Run With Graphic User Interface
1. User clicks icon to select video file
2. User chooses video file stored locally on computer
3. User clicks "Analyze" button
4. System plays the video in half of the window
5. System posts log file on other half of the window
6. System captures the number of vehicles currently in view of the camera.
7. System writes the posted data and a success flag to a local log file
8. System updates the log file frame with the updated content
9. System repeats steps 6-9 every 10 seconds until the video is stopped or reaches the end of the file.

##Optional specifications
In addition to these required specifications, the following are additional features that would like to be implemented if time allows.
* In addition to volume, calculate and report average velocity of the vehicles over the 5 second period
* Analyze video from a live RTP feed instead of a locally stored file.

##Mockup
### Running From Command Line
![](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T2/master/doc/CLI.png)
### Running From GUI
![](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T2/master/doc/mockup_setup.png)
![](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T2/master/doc/mockup_file_selection.png)
![](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T2/master/doc/mockup_live.png)

## Component Diagram
![](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T2/master/doc/ComponentDiagram.png)