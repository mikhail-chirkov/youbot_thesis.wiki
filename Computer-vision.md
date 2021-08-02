## **Overview**
Robot should be able to detect a set of different objects from [RoboCup@Work rulebook](https://github.com/robocup-at-work/rulebook). The pipeline consists of 3 steps. 1 - object detection and postprocessing, 2 - point cloud processing, 3 - transformations using ROS TF2 libraries. Finally, there is a ROS message with a list of detected objects. The pipeline functions are combined in 3 custom C++ libraries for more convenient use.

<img src="https://user-images.githubusercontent.com/68658068/127799856-8f373e12-0bb6-4928-abbb-edb6dc1ab4fd.png" width="60%" height="60%">



## **Object detection**

YOLOv4 is used for object detection tasks with C++ wrapper [tkDNN](https://github.com/ceccocats/tkDNN). On the first step of the computer vision pipeline, objects are detected by YOLOv4 with the following result:

![aa2](https://user-images.githubusercontent.com/68658068/117140079-4300b780-adad-11eb-95e9-bdcd4c561ae2.png)

Sometimes it is not possible to distinguish between objects using their class only, then additional filters for height and size are used to unambiguously define the object. The example of that is represented in the video below, there are two gray objects which have the same features but different size.

[![maxresdefault (4) (1)](https://user-images.githubusercontent.com/68658068/117088966-56cbff80-ad54-11eb-87f8-2639c00be7b4.jpg)](https://www.youtube.com/watch?v=T_WpEOI2F4U&ab_channel=MikhailChirkov)

## **OpenCV**

After the objects are detected, OpenCV is used for postprocessing. A combination of filtering, edge detection and pricipal component analysis is used to find key pixels of each object representing its center, orientation, width, size within its bounding box. In the following steps these 2D pixels are used to estimate 6D pose of the object.

![image](https://user-images.githubusercontent.com/68658068/117140713-01244100-adae-11eb-8bf1-e58a8fd08b48.png)

## **PCL and TF**

Point Cloud Library is used to find a distance to the object and to the service area, segmented with RANSAC algorithm. Then, PCL in combination with TF libraries is used to find a pose
of the object relative to the robot. The picture shows the segmented ground plane of the same frame from the previous section:

<img src="https://user-images.githubusercontent.com/68658068/117140747-08e3e580-adae-11eb-9f23-303e052115da.png" width="50%" height="50%">

## **Topic**

Finally, the detected parameters of every object are published on a ROS topic with the following structure:
*	string **name** – name of a detected object from the rulebook notation
*	uint32 **state** – state of the object (standing vertically - 0 or lying horizontally - 1)
*	float32 **x** – x coordinate of an object in the robot frame
*	float32 **y** - y coordinate of an object in the robot frame
*	float32 **h** - height of an object
*	float32 **angle** - orientation of an object in the robot frame
*	float32 **plane_h** – a height of a service area
