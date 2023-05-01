## Navigation

[gmapping](http://wiki.ros.org/gmapping) and [explore_lite](http://wiki.ros.org/explore_lite) packages are used to build a map. To navigate on the prepared map, [move_base](http://wiki.ros.org/move_base) and [AMCL](http://wiki.ros.org/amcl) packages are used. There are blue, red and yellow danger tapes that may appear on the floor. Their positions are detected via OpenCV and then added to the map. Red line detection:

[![maxresdefault (6)](https://user-images.githubusercontent.com/68658068/117089678-72d0a080-ad56-11eb-8a38-d7307db1262d.jpg)](https://www.youtube.com/watch?v=Qk4FWbUZ-5A&ab_channel=AlexT)

## Precise motion 

To precisely approach working areas, the data flow of the LIDAR is used. Firstly, PCL library converts raw scans to a point cloud and applies RANSAC algorithm for wall detection. Finally, proportional controllers are used to minimize the error between current the desired approach pose and the current AMR pose. The demonstration of this algorithm:

[![maxresdefault (5)](https://user-images.githubusercontent.com/68658068/117089002-7a8f4580-ad54-11eb-9ccf-c3806212b81c.jpg)](https://www.youtube.com/watch?v=LqqoYtwYDlA&ab_channel=MikhailChirkov)