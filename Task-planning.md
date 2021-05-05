## MATLAB

As a statemachine, MATLAB with Simulink, ROS toolbox and Stateflow exstensions is used. Tasks from [referee box](https://github.com/robocup-at-work/atwork-commander) are parsed, then a set of subtasks is composed. These subtasks are sent successively to the robot via ROS action server. Based on the feedback and the result, different strategies are applied. In case of an error, the full set of subtasks may be aborted, or a recovery strategy may be applied. The overview of the statemachine is represented below:

![Screenshot from 2021-04-11 16-14-33 (1)](https://user-images.githubusercontent.com/68658068/117091095-8978f680-ad5a-11eb-8bb7-c9729c2dcfe5.png)