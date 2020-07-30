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

![01 GT-Tracker Result Matching](https://user-images.githubusercontent.com/65670424/88815653-8adb2880-d1f6-11ea-95e2-ff72366206a5.gif)

- Build ```Matching-Table```.

![02 building MAtching Table](https://user-images.githubusercontent.com/65670424/88815669-8e6eaf80-d1f6-11ea-8c71-6f974eb17cc8.gif)

![03 MAtching table explanation](https://user-images.githubusercontent.com/65670424/88815691-94649080-d1f6-11ea-8130-f28bc3606012.gif)



Algorithm for Measuring Detection Accuracy 
=======
Average Detection Rate
-----------
Detection Rate 는 개선불가. 성능이 한정된 feature라고 가정.
전체 Detection 된 Object중 GT와 매칭이 되는 것만 계산.

- **Detection Rate in One Frame**

![04 Detection Rate](https://user-images.githubusercontent.com/65670424/88815744-a34b4300-d1f6-11ea-9ecd-e13950d6e6e2.gif)

- **Average Detection Rate**

<img width="1280" alt="05 Average Detection Rate" src="https://user-images.githubusercontent.com/65670424/88815729-9d556200-d1f6-11ea-8605-57ea771c691a.png">

Overall Average IoU Precision
-----------
IoU 역시 한정된 성능의 Detection Feature의 결과로 계산되기에 성능 개선 불가.
단순 Detection Precision을 측정하기 위해 계산.

- **Average IoU Precision in One Frame**

![06 Average IoU](https://user-images.githubusercontent.com/65670424/88815763-ab0ae780-d1f6-11ea-980f-f9fff9c96190.gif)

- **Overall Average IoU Precision**

<img width="1280" alt="07 Overall Average IoU" src="https://user-images.githubusercontent.com/65670424/88815780-afcf9b80-d1f6-11ea-8a66-dd04987c63a2.png">


Algorithm for Measuring Tracking Accuracy
======


Missed-Object-ID-Granting-Error
---------------
생성된 Object ID 갯수 비교 
<img width="1280" alt="12 Missed-object-id-error" src="https://user-images.githubusercontent.com/65670424/88915323-098ba080-d29f-11ea-960b-35112914f7df.png">

simul
![Missed-Object-ID-Error](https://user-images.githubusercontent.com/65670424/88915332-0c869100-d29f-11ea-8cee-11e29275a2d5.gif)

Average Frame-by-Frame Accuracy
--------------
프레임단위의 Tracking Accuracy 측정은 평균적으로 얼마나 직전 프레임 혹은 직전 detection 정보를 다음 프레임에서 잘 유지하는지를 측정
GT_ID_Cache 사용.
 
- **Frame-by-Frame Accuracy**

<img width="1280" alt="08 1 Frame-by-Frame" src="https://user-images.githubusercontent.com/65670424/88815823-be1db780-d1f6-11ea-8852-4d0298049b0c.png">

- **Average Frame-by-Frame Accuracy**

<img width="1280" alt="08 2 Average Frame-by-Frame" src="https://user-images.githubusercontent.com/65670424/88815809-b9590380-d1f6-11ea-8aec-2653963ac06f.png">

- simul

![08 3 Method Frame-by-Frame](https://user-images.githubusercontent.com/65670424/88815866-c70e8900-d1f6-11ea-8eb9-813e25c232bd.gif)

![08 4 simulation Frame-by-Frame](https://user-images.githubusercontent.com/65670424/88815880-cbd33d00-d1f6-11ea-9154-372fb35d7130.gif)


Average Initial-ID-Keeping Rate
-----------

특정 Object를 Tracker가 실행되며 처음 부여된 Object ID를 얼마나 오랬동안, 혹은 얼마나 많은 비율로 끝까지 유지하는지를 계산.
범위 내에서 처음 Id를 얼마나 잘 유지하며 트래킹 하는지 확인 가능.

- **Initial-Id-Keeping Rate**

<img width="1280" alt="09 1 Initial-ID-Kepping" src="https://user-images.githubusercontent.com/65670424/88816473-692e7100-d1f7-11ea-8748-4601401e11cb.png">

<img width="1280" alt="09 2 Initial-ID-Keeping" src="https://user-images.githubusercontent.com/65670424/88816494-6df32500-d1f7-11ea-9a03-3141ee57a628.png">


- **Average Initial-ID-Keeping Rate** 

![09 3 Initial-ID-Keeping Rate](https://user-images.githubusercontent.com/65670424/88815909-d1308780-d1f6-11ea-87b1-0eb6088b91aa.gif)


Average Majority-ID-Keeping Rate
---------

특정 Object를 Tracking을 하며 한 Object가 매칭된 GT ID 중 가장 많이 매칭된 ID의 비율.
범위 내에서 중간에 ID가 바뀌더라도 바뀐 Id로 트래킹이 잘 이뤄지는지 판단 가능.


Average Majority-ID-Keeping Rate shows how the Tracker keeps it Tracking on certain Object that 

- **Majority-ID-Keeping Rate**

<img width="1280" alt="10 1 Majority-ID-keeping" src="https://user-images.githubusercontent.com/65670424/88816524-75b2c980-d1f7-11ea-91dc-cfcb1e55abca.png">


- **Average Majority-ID-Keeping Rate**

<img width="1280" alt="10 2 Majority-ID-keeping" src="https://user-images.githubusercontent.com/65670424/88816545-7b101400-d1f7-11ea-96e9-a0a23161e6e1.png">


- simul

![10 3 Majority-ID-keeping](https://user-images.githubusercontent.com/65670424/88815935-d5f53b80-d1f6-11ea-876a-4e920e3e8470.gif)


Average Top-to-Bottom-ID-Keeping Accuracy
----------

단순히 범위내에서 첫 dEtection시의 GT ID와 마지막 detection 시의 GT ID가 같은지 다른지만 비교.
범위 내에서 처음과 끝의 GT ID만 비교하여 범위내에서 트래킹이 잘 이뤄졌는지 어림하여 판단.

We check the Corresponding ```GT Object ID``` of each Object in 

- **Top-to-Bottom-ID-Keeping Accuracy**

<img width="1280" alt="11 1 top-to-bottom" src="https://user-images.githubusercontent.com/65670424/88816588-83684f00-d1f7-11ea-999d-39ec6bb74a04.png">

- **Average Top-to-Bottom-ID-Keeping Accuracy**

<img width="1280" alt="11 2 top-to-bottom" src="https://user-images.githubusercontent.com/65670424/88816601-85caa900-d1f7-11ea-9d08-4ab4d1ad2fe4.png">


![11 3 top-to-bottom](https://user-images.githubusercontent.com/65670424/88815951-dab9ef80-d1f6-11ea-83f0-749ef410f075.gif)

Result
======

[버젼 별 결과 GIF들]

[성능 표 첨부]