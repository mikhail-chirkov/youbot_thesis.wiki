## MATLAB

The state machine works in MATLAB with Simulink, ROS toolbox and Stateflow exstensions. Tasks from [referee box](https://github.com/robocup-at-work/atwork-commander) are parsed and composed to the set of subtasks. The subtasks are commanded to the robot via ROS action server. Based on the feedback and the result, different behavioral strategies are applied. The simplified version of the statemachine is represented below:

![Screenshot from 2021-04-11 16-14-33 (1)](https://user-images.githubusercontent.com/68658068/117091095-8978f680-ad5a-11eb-8bb7-c9729c2dcfe5.png)