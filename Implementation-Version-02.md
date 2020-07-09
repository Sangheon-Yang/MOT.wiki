- Updated at July.2020.

Abstract
=======
Our goal is to implement Multiple-Object-Tracker. 
For implementing Multiple-Object-Tracker, two main features should be considered.
One is detecting Objects from input data such as pictures or videos, and the other is tracking detected objects by using information of the detected objects.

We have used built-in open-source Object-Detection Feature that has already implemented by [ayooshkathuria](https://github.com/ayooshkathuria/pytorch-yolo-v3) as a Skeleton Code, and added Tracking Feature to it.

We have improved Object-Tracking Algorithm in this Update. It was referencing only One Previous frame's detection and granted Object IDs and Matched object in the first Update, Now it is referencing maximum 6 previous Positions of an objects and estimate direction and desired Location using maximum 6 previous Positions.  

Keywords
========
- ```Object ID``` : Unique Object ID Granted to all detected objects. Unique Object ID is needed to Match those objects which are identical but in different locations by Frames. We can Track objects by comparing Object ID. 
- ```Mid-point Representation``` : Since the output of built-in detection feature has ```(X_left, Y_top, X_right, Y_bottom)``` representation, convert it to ```(X_mid, Y_mid, Width, Height)``` representation in order to compute euclidean distance between two locations more easily and accurately.
- ```Euclidean Distance```: The location of detected object would be represented by pixel coordinate point such as ```(X, Y)```. Euclidean Distance between Two Points ```(x_1, y_1)```, ```(x_2, y_2)``` is ```Sqrt((x_2-x_1)^2 + (y_2-y_1)^2)```. We Calculate Distance between two Objects' MidPoints.
- ```Distance Threshold```: Range of Euclidean Distance that limits distance between objects in Matching.
- ```Direction Vector```: Direction vector calculated by referencing maximum 6 Previous Positions of an object. 
- ```Desired Position```: Estimated Position of an object which is calculated by using ```Euclidean Distance``` and ```Direction Vector```.
- ```Last Position```: Most Recent Position of and Object. It is used for starting point when calculating ```Desired Position```.
- ```Score```: Standard measurement that distinguishes optimal solution for Object ID Matching. The ```score``` is computed by using ```Euclidean Distance``` between ```Currently detected position``` and ```Last Position```, and Euclidean Distance between ```Currently detected Position``` and ```Desired Position```. 
- ```Object database```: It contains information of all Detected Objects from First Frame to Last Frame(Previous Frame). It contains Maximum 6 Previous Positions of Objects in a sequence, recently detected frame number, estimated Direction Vector, and Object ID. We use this ```Object database``` for Computing ```Score```s.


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
======

Brief Explanation of Algorithm for Tracking Multiple Objects
-------------
- 1. Use Object Database that contains Maximum 6 Previous Positions of all objects detected form first frame to Previous Frame as reference for Computing Score and Matching Object IDs. 
- 2. For all Object detected in New frame(Current frame), find the appropriate Object in Object Database that has minimum Score, and Grant same Object ID to Object detected in New Frame. This is What we call "Matching".
- 2. 1. When Finding minimum Score, First of all, We consider Distance Threshold so that we can Match Objects that are Located nearly enough. Distance Threshold is ```0.5 * max(BBox_width, BBox_height)```. Since every Object has its own size of Boundary Box and an Object has different Boundary Box size Frame by Frame, Distance Threshold is not fixed value, but variable.
- 2. 2. Among Those Objects(in Object Database) which are located inside of the Range Circle(Radius = Distance Threshold), We should find the appropriate Object that has minimum Score.
- 2. 3. Score = 8 * ```(Distance between Currently detected Position and Last Position)^2``` + 2 * ```(Distance between Currently detected Positions and Desired Position)^2```  
- 2. 4. When Matching Object IDs, in order to prevent duplicate Object ID Matching, Matched Objects are ignored in minimum Score finding.
- 2. 5. If an Object detected in Current Frames does not have any Matching Object in Object Database, Grant a new Object ID.
- 3. When Matching is Done, add granted Object IDs to Current Frame's Detection, and write the Output result of detection to Source Image, and Update Object Database.
- 4. repeat i -> iii.

Pseudo Code for Matching Object ID
----------------
<img width="1280" alt="02-2" src="https://user-images.githubusercontent.com/65670424/86788447-24ecfc80-c0a1-11ea-9e7e-dc02c2612ddf.png">

Distance threshold in Matching Object ID
-----------
![Distance Threshold in matching Version 2](https://user-images.githubusercontent.com/65670424/86986638-1866c200-c1cf-11ea-8afc-51c6d0fc72a5.gif)

Matching Object ID
------------
![Matching rules for version 02 ](https://user-images.githubusercontent.com/65670424/86986632-143aa480-c1cf-11ea-97ba-d54d8718df79.gif)


Tracking Simulation
-----------
![Simulation version 02](https://user-images.githubusercontent.com/65670424/86986620-0edd5a00-c1cf-11ea-8e21-510b9d5af466.gif)


Simulation with Specific Positions and Status of Database
------------------------------------
**Positions**
![Simulation with Positions version 02](https://user-images.githubusercontent.com/65670424/86986650-1ef53980-c1cf-11ea-9290-59e4ee2a9a30.gif)

**Status of Object Database**
![simulataion with database version 02](https://user-images.githubusercontent.com/65670424/86986658-2288c080-c1cf-11ea-8e79-c234ce3858ee.gif)

- Object Database is a form of Pytorch Tensor with dimension of (```n```+1, 19).
- ```n``` is the number of objects that has been detected from the first Frame to Most Recent Frame.
- In order to access by index(same with Object ID), We use (```n```+1, 19) dimension.
- Database contains maximum 6 recent Positions in a sequence, the Direction vector, and the Most Recently detected Frame number.
 

Improvement
----------

- 1. Since we consider not only One Previous Frame's detection but also maximum 5 more Frame's detection, We can prevent "Object-Missing" much better comparing to Version 01.

- 2. Since we consider not only the Distance but also Direction, We can avoid "Miss-matching" much better than Version 01.

Downside
--------

- 1. In case of "Object-Missing", It is not perfectly avoidable.

- 2. Though we consider not only the Distance but also Direction, We can not perfectly avoid "Miss-Matching".

- 3. Though some Objects detected in earlier Frames are no longer existing in the input data and no longer needed, Object Database contains all of the Objects detected from First Frame to Previous Frame(Last Frame), so that the Spatial Complexity has been increased.


Result 
=========

gif Result
----

- data: MOT17-03-DPM 0000001.jpg ~ 000100.jpg


**Ground Truth**

![GT](https://user-images.githubusercontent.com/16132822/87034399-bdf75100-c222-11ea-9842-37280310f51a.gif)

**Tracker Version 01**  

![1번](https://user-images.githubusercontent.com/16132822/87040808-3adaf880-c22c-11ea-89fa-640eb66e9e78.gif)

**Tracker Version 02**

![2번](https://user-images.githubusercontent.com/16132822/87042917-44199480-c22f-11ea-8d1c-32d8d7e5ba4b.gif)

**Tracker Version 01 + Ground Truth**

![GT+1번](https://user-images.githubusercontent.com/16132822/87047058-ec7e2780-c234-11ea-96e2-82bdf1bc248c.gif)

**Tracker Version 02 + Ground Truth**
![GT+2번](https://user-images.githubusercontent.com/16132822/87058395-ff97f400-c242-11ea-9c92-b53c5f1cae8a.gif)