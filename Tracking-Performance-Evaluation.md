- Updated at August.2020.

Abstract
=======
Our goal is to implement Multiple-Object-Tracker. 
For implementing Multiple-Object-Tracker, two main features should be considered.
One is detecting Objects from input data such as pictures or videos, and the other is tracking detected objects by using information of the detected objects.

We have used built-in open-source Object-Detection Feature that has already implemented by [ayooshkathuria](https://github.com/ayooshkathuria/pytorch-yolo-v3) as a Skeleton Code, and added Tracking Feature to it.

We have added evaluation feature in this Update. It Measures Detection Accuracy and Tracking Accuracy. Since we use the same built-in Detection Feature in version 01 and version 02, there are no difference in Detection Accuracy. However, for Tracking Accuracy, each version has it own Tracking Algorithm, so that their Tracking Accuracies are different from each other. 

For Measuring Tracking Accuracy, we compare Tracker's output with Ground Truth, apply our new Algorithm for Tracking Accuracy.   

Keywords
========
- ```Object ID``` : Unique Object ID Granted to all detected objects. Unique Object ID is needed to Match those objects which are identical but in different locations by Frames. We can Track objects by comparing Object ID. 
- ```GT``` : The Ground Truth of Multiple-Object-Tracking data set. When Measuring Accuracy, the Result of Tracker(Tracker's Output) is compared with ```GT```.
- ```Tracker Output``` :
- ```GT Object ID``` : In ```GT```, Every object has its own unique object ID and it is  

- ```Tracker Object ID``` :
- ```IoU``` :
- ```Frame-by-Frame Accuracy``` :
- ```Frames-Interval Accuracy``` :
- ```Whole-Frames Accuracy``` : 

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


Algorithm for Measuring Detection Accuracy 
=======

Algorithm for Measuring Tracking Accuracy
======