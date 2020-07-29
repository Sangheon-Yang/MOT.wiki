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

- ```Average Detection by Frames / Total number of Object ID```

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

[GIF 그림]

- Build ```Matching-Table```.

[GIF 그림]


Algorithm for Measuring Detection Accuracy 
=======
Average Detection Rate
-----------
Detection Rate 는 개선불가. 성능이 한정된 feature라고 가정.
전체 Detection 된 Object중 GT와 매칭이 되는 것만 계산.

- **Detection Rate in One Frame**

[GIF 그림 및 수식]

- **Average Detection Rate**

[GIF 그림 및 수식]

Overall Average IoU Precision
-----------
IoU 역시 한정된 성능의 Detection Feature의 결과로 계산되기에 성능 개선 불가.
단순 Detection Precision을 측정하기 위해 계산.

- **Average IoU Precision in One Frame**

[GIF 그림 및 수식]

- **Overall Average IoU Precision**

[GIF 그림 및 수식]

Algorithm for Measuring Tracking Accuracy
======


Missed-Object-ID-Granting-Error
---------------



Average Frame-by-Frame Accuracy
--------------
프레임단위의 Tracking Accuracy 측정은 평균적으로 얼마나 직전 프레임 혹은 직전 detection 정보를 다음 프레임에서 잘 유지하는지를 측정
GT_ID_Cache 사용.
 
- **Frame-by-Frame Accuracy**

[GIF 그림 및 수식]

- **Average Frame-by-Frame Accuracy**

[GIF 그림 및 수식]

Average Initial-ID-Keeping Rate
-----------

특정 Object를 Tracker가 실행되며 처음 부여된 Object ID를 얼마나 오랬동안, 혹은 얼마나 많은 비율로 끝까지 유지하는지를 계산.
범위 내에서 처음 Id를 얼마나 잘 유지하며 트래킹 하는지 확인 가능.

- **Initial-Id-Keeping Rate**

[GIF 그림 및 수식]

- **Average Initial-ID-Keeping Rate** 

[GIF 그림 및 수식]

Average Majority-ID-Keeping Rate
---------

특정 Object를 Tracking을 하며 한 Object가 매칭된 GT ID 중 가장 많이 매칭된 ID의 비율.
범위 내에서 중간에 ID가 바뀌더라도 바뀐 Id로 트래킹이 잘 이뤄지는지 판단 가능.


Average Majority-ID-Keeping Rate shows how the Tracker keeps it Tracking on certain Object that 

- **Majority-ID-Keeping Rate**

[GIF 그림 및 수식]

- **Average Majority-ID-Keeping Rate**

[GIF 그림 및 수식]

Average Top-to-Bottom-ID-Keeping Accuracy
----------

단순히 범위내에서 첫 dEtection시의 GT ID와 마지막 detection 시의 GT ID가 같은지 다른지만 비교.
범위 내에서 처음과 끝의 GT ID만 비교하여 범위내에서 트래킹이 잘 이뤄졌는지 어림하여 판단.

We check the Corresponding ```GT Object ID``` of each Object in 

- **Top-to-Bottom-ID-Keeping Accuracy**

[GIF 그림 및 수식]

- **Average Top-to-Bottom-ID-Keeping Accuracy**

[GIF 그림 및 수식]

Result
======

[버젼 별 결과 GIF들]

[성능 표 첨부]