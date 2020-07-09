- Updated at May.31.2020.

Abstract
=========
Our goal is to implement Multiple-Object-Tracker. 
For implementing Multiple-Object-Tracker, two main features should be considered.
One is detecting Objects from input data such as pictures or videos, and the other is tracking detected objects by using information of the detected objects.

We have used built-in detection feature that has already implemented by [ayooshkathuria](https://github.com/ayooshkathuria/pytorch-yolo-v3)
 
Since building network model 

(by adding Tracking-feature to built-in Object-Detection Module. )



Keywords
======= 

- ```Object ID``` : 
- ```Class``` : 
- ```Mid-point Coordinate``` : 

Detection Tool
============

Darknet Yolov3 

Algorithm
=========

[Simulation]
------------
![Simulation Version 01](https://user-images.githubusercontent.com/65670424/86986601-0553f200-c1cf-11ea-9c56-d929b4046360.gif)

[Rules of Matching Object ID]
------------------
![MSV1](https://user-images.githubusercontent.com/65670424/86986609-09800f80-c1cf-11ea-8966-8e93445efc86.gif)

[Pseudo Code of Matching Object ID]
------------------
<img width="1280" alt="01-2" src="https://user-images.githubusercontent.com/65670424/86788287-f707b800-c0a0-11ea-8c19-31f62649d870.png">

Modules
=======