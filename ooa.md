# Object Oriented Analysis
![](https://github.com/cmput402w2016/CMPUT402W16T2/blob/master/doc/UML_2.PNG)


## Program
The functionality of the program is fundamentally a two part algorithm. Part 1 consists of the parsing of the video content, Part 2 consists of posting it to the cloudbera server from Team 1.

### Part 1
* Perform Background Subtraction on the image to isolate the moving parts
* Analyze each moving cluster and use color detection and other possible strategies to decompose the cluster into all the separate vehicles within it
* Return the number of total vehicles in the frame

### Part 2
* Format the number into a packet compatible with Team 1's interface
* Post the packet to the server
* Confirm the packet was sent
* Log the data