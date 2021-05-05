## Navigation

To build a map [gmapping](http://wiki.ros.org/gmapping) and [explore_lite](http://wiki.ros.org/explore_lite) packages are used. Then, to navigate on the prepared map, [move_base](http://wiki.ros.org/move_base) and [AMCL](http://wiki.ros.org/amcl) are used. Sometimes blue, red and yellow danger tapes may appear on the floor. Robot detects their positions by using OpenCV, then these points are added to the map to avoid them. The example of red line detection is represted in the following video.

[![maxresdefault (6)](https://user-images.githubusercontent.com/68658068/117089678-72d0a080-ad56-11eb-8a38-d7307db1262d.jpg)](https://www.youtube.com/watch?v=Qk4FWbUZ-5A&ab_channel=AlexT)

## Precise motion 

To precisely approach working areas, laser scan data is used. Firstly, scans are converted to a point cloud and the longest line in that cloud (service area) is segmented by applying RANSAC algorithm. Then, the distance and angle to that line are calculated. Finally, P controllers for x,y and angle are used to precisely approach the service area. The demonstration of this algorithm:

[![maxresdefault (5)](https://user-images.githubusercontent.com/68658068/117089002-7a8f4580-ad54-11eb-9ccf-c3806212b81c.jpg)](https://www.youtube.com/watch?v=LqqoYtwYDlA&ab_channel=MikhailChirkov)