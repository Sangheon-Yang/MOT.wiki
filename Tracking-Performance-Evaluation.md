- Updated at August.2020.

Abstract
=======
Our goal is to implement Multiple-Object-Tracker. 
For implementing Multiple-Object-Tracker, two main features should be considered.
One is detecting Objects from input data such as pictures or videos, and the other is tracking detected objects by using information of the detected objects.

We have used built-in open-source Object-Detection Feature that has already implemented by [ayooshkathuria](https://github.com/ayooshkathuria/pytorch-yolo-v3) as a Skeleton Code, and added Tracking Feature to it.

We have added evaluation feature in this Update. It Measures Detection Accuracy and Tracking Accuracy. Since we use the same built-in Detection Feature in version 01 and version 02, there are no difference in Detection Accuracy. However, for Tracking Accuracy, each version has it own Tracking Algorithm, so that their Tracking Accuracies are different from each other. 

For Measuring Tracking Accuracy, we compare Tracker's output with Ground Truth, apply our new Algorithm for Measuring Accuracy.   

Keywords
========

- ```Object ID``` : Unique Object ID Granted to all detected objects. Unique Object ID is needed to Match those objects which are identical but in different locations by Frames. We can Track objects by comparing Object ID. 
- ```GT``` : The Ground Truth of Multiple-Object-Tracking data set. When Measuring Accuracy, the Result of Tracker(Tracker's Output) is compared with ```GT```.
- ```Tracker Output``` : The Result of Tracker that contains Frame number, Detected Objects and their Object ID, Location and Boundary Box of the Object. It has almost Identical format with ```GT``` 
- ```GT Object ID``` : In ```GT```, Every object has its own unique object ID and its Location and BBox are changed Frame by Frame. ```GT Object ID``` represent the Object ID in ```GT``` at particular Frame. 
- ```Tracker Object ID``` : In ```Tracker Output```, Every object has its own unique Object ID granted by Tracker. ```Tracker Object ID``` represent the Object Id in ```Tracker Output``` at particular Frame.
- ```GT-Tracker Object ID Matching``` : We compare ```Tracker Output``` with ```GT```, find ```GT Object ID```s corresponding ```Tracker Object ID```s Frame by Frame, make a ```Matching-Table``` that contains information of Frame number, ```Tracker Object ID```, and ```GT Object ID```.
- ```IoU``` : It it widely used Method for Measuring Detection Accuracy, in this update, we used ```IoU``` in ```GT-Tracker Object ID Matching```. We compute ```IoU``` for all Objects in ```Tracker Output``` comparing with ```GT```.
- ```Matching-Table``` : The Result of ```GT-Tracker Object ID Matching```. It contains information of Frame number, ```Tracker Object ID```, and Corresponding ```GT Object ID```.


[Evaluation Methods]
- ```Average Detection Rate```  
- ```Average IoU Precision```  
- ```Frame-by-Frame Accuracy```  
- ```Initial-ID-Keeping Rate```  
- ```Majority-ID-Keeping Rate``` 
- ```Top-to-Bottom-ID-Keeping Accuracy```  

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


Algorithm for GT-Tracker Object ID Matching
============

- Compute ```IoU``` of ```Tracker Output``` and ```GT```, and Find ID-Matching Pairs.

- Build ```Matching-Table```.



Algorithm for Measuring Detection Accuracy 
=======
Average Detection Rate
-----------
- **Detection Rate in One Frame**

- **Average Detection Rate**

Overall Average IoU Precision
-----------

- **Average IoU Precision in One Frame**

- **Overall Average IoU Precision**

Algorithm for Measuring Tracking Accuracy
======
Average Frame-by-Frame Accuracy
--------------

- **Frame-by-Frame Accuracy**

- **Average Frame-by-Frame Accuracy**

Average Initial-ID-Keeping Rate
-----------

- **Initial-Id-Keeping Rate**

- **Average Initial-ID-Keeping Rate** 

Average Majority-ID-Keeping Rate
---------

Average Majority-ID-Keeping Rate shows how the Tracker keeps it Tracking on certain Object that 

- **Majority-ID-Keeping Rate**

- **Average Majority-ID-Keeping Rate**

Average Top-to-Bottom-ID-Keeping Accuracy
----------

We check the Corresponding ```GT Object ID``` of each Object in 


- **Top-to-Bottom-ID-Keeping Accuracy**

- **Average Top-to-Bottom-ID-Keeping Accuracy**

Result
======