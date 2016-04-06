In the command line, 2 arguments are required.
-v: A full path to the video file as a string including the extension

-w: The geohashes of the traffic camera according to an angle range inclusive min, exclusive max.
     eg:
        "AngleRange1Min;AngleRange1Max=geohash1;geohash2,AngleRange2Min;AngleRange2Max=geohash2;geohash1"

Command line args do not assume anything about opposite angle ranges and they must be specified. Ranges should be integers including 0 as a min, and 360 as a max without overlap, and without gaps.There may be as many ranges as desired, though 2-4 are likely most typical.