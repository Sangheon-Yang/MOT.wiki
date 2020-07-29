- Updated at July.2020.

Abstract
=========
Our goal is to implement Multiple-Object-Tracker. 
For implementing Multiple-Object-Tracker, two main features should be considered.
One is detecting Objects from input data such as pictures or videos, and the other is tracking detected objects by using information of the detected objects.

We have used built-in open-source Object-Detection Feature that has already implemented by [ayooshkathuria](https://github.com/ayooshkathuria/pytorch-yolo-v3) as a Skeleton Code, and added Tracking Feature to it.

We have reformed Object-Tracking Algorithm in this Update, that is, referencing not only One Previous frame's detection but the Last Locations of Detected Objects. It grants unique Object IDs to detected Objects, save the latest Locations of Detected Objects, and match Object IDs to newly detected object in New Frame.
 
Keywords
======= 

- ```Object ID``` : Unique Object ID Granted to all detected objects. Unique Object ID is needed to Match those objects which are identical but in different locations by Frames. We can Track objects by comparing Object ID. 
- ```Class``` : Class is for classifying detected Objects. ```coco.names``` is used for Class, and it can classify total 80 classes such as 'person', 'bicycle', 'car', 'motorbike' ... etc. We consider Class of Object when granting Object ID. 
- ```Mid-point Representation``` : Since the output of built-in detection feature has ```(X_left, Y_top, X_right, Y_bottom)``` representation, convert it to ```(X_mid, Y_mid, Width, Height)``` representation in order to compute euclidean distance between two locations more easily and accurately.
- ```Euclidean Distance```: The location of detected object would be represented by pixel coordinate point such as ```(X, Y)```. Euclidean Distance between Two Points ```(x_1, y_1)```, ```(x_2, y_2)``` is ```Sqrt((x_2-x_1)^2 + (y_2-y_1)^2)```. We Calculate Distance between two Objects' MidPoints.
- ```Object ID Cache``` : It Holds the Object IDs and Latest Locations of Detected Objects, the Mid-Point-represented Pixel Coordinate Point.
- ```Distance Threshold```: Range of Euclidean Distance that limits distance between objects in Matching.


Built-in Detection Feature
============

[Network Model]
- Network : ```yolov3.cfg```
- Weights : ```yolov3.weights```
- classes : ```coco.names``` (total 80 classes exist : 'person', 'bicycle', 'car', 'motorbike' ... etc)

[Output of Network]
- Pytorch Tensor with dimension of (```n```, 8)
- ```n``` is the number of Detected Objects in current Frame
- location info ```(x_left, y_top, x_right, _y_bottom)``` and Class info is included in Tensor(1, 8) per Object.


Algorithm
=========
Brief Explanation of Algorithm for Tracking Multiple Objects
-------------
- 1. Use ```Object ID Cache``` as reference for Matching Object ID. 
- 2. For all Object detected in New frame(Current frame), find the Object in ```Object ID Cache``` that has same class and minimum distance between them, and Grant same Object ID to Object detected in New Frame. This is What we call "Matching".
- 2. 1. When Finding the minimum distance, We consider a Distance Threshold so that we can Match Objects that are Located nearly enough.
- 2. 2. When Matching Object IDs, in order to prevent duplicate Object ID Matching, Matched Objects are ignored in minimum distance finding.
- 2. 3. If an Object detected in Current Frames does not have any Matching Object detected in ```Object ID Cache```, Grant a new Object ID. 
- 3. When Matching is Done, add granted Object IDs to Current Frame's Detection, and write the Output result of detection to Source Image, and Update ```Object ID Cache```.
- 4. repeat  i. -> iii. 
  

Pseudo Code for Matching Object ID
------------------
<img width="1280" alt="psuedo_matching_v1 1" src="https://user-images.githubusercontent.com/65670424/88817035-07223b80-d1f8-11ea-85b6-50268d21e218.png">

Distance threshold 
-----------------
DistanceThreshold v1.1
![DistanceThreshold v1 1](https://user-images.githubusercontent.com/65670424/88816928-e528b900-d1f7-11ea-8b06-3454569e513a.gif)


Matching Object ID
------------------
![Matching_simulation v1 1](https://user-images.githubusercontent.com/65670424/88816935-e78b1300-d1f7-11ea-83f7-e0bd49040337.gif)

Tracking Simulation
------------
![basic simulation v1 1](https://user-images.githubusercontent.com/65670424/88816915-e22dc880-d1f7-11ea-8035-e45c7a0b75c0.gif)

Tracking Simulation with Position & Object ID Cache
------------

- positions
![simulation with position v1 1](https://user-images.githubusercontent.com/65670424/88816958-ed80f400-d1f7-11ea-88f2-35608cfd76a4.gif)

- Cache
![simulation with cache v1 1](https://user-images.githubusercontent.com/65670424/88816943-ea860380-d1f7-11ea-9905-2ec16883293f.gif)


Improvement
----------

- 1. Since we consider not One Previous Frame's detection but the Latest Locations of detected Objects, We can prevent "Object-Missing" better comparing to Version 01.

Downside
--------

- 1. In case of "Object-Missing", It is not perfectly avoidable.

- 2. Vulnerability of "Miss-Matching" still exists.

- 3. Though some Objects detected in earlier Frames are no longer existing in the input data and no longer needed, Object ID Cache contains all of the Latest Locations of Objects detected from First Frame to Previous Frame(Last Frame), so that the Spatial Complexity has been increased.


Result
=======

GIF Sample
----
- data: MOT17-03-DPM 0000001.jpg ~ 000100.jpg


**Ground Truth**

![GT](https://user-images.githubusercontent.com/16132822/87034399-bdf75100-c222-11ea-9842-37280310f51a.gif)

**Tracker Version 01**  

![1번](https://user-images.githubusercontent.com/16132822/87040808-3adaf880-c22c-11ea-89fa-640eb66e9e78.gif)

**Tracker Version 01 + Ground Truth**

![GT+1번](https://user-images.githubusercontent.com/16132822/87047058-ec7e2780-c234-11ea-96e2-82bdf1bc248c.gif)

**Tracker Version 01.1**

[gif]

**Tracker Version 01.1 + Ground Truth**

[gif]