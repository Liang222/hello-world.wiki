<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/sysurobotics/sysu_baxter/wiki/mainpage_en)

EN | 中文

#Demo 9 - Hybrid Position and Force Controller (unfinished)
***
***

>#####Navigation
1. <a href="#Summary">Summary</a>
2. <a href="#Video">Video</a>
3. <a href="#Quickstart">Quickstart</a>
4. <a href="#Structure">Structure</a>
5. <a href="#FAQ">FAQ</a>

<br /><br /><br />


<a name="Summary"></a>
###Summary
***
This work is divided into 3 steps.<br />
#####Step 1 : design a torque controller to control the velocity in joint space<br />
#######step 1.1: control a joint at one time (the work where we are) <br />
First we trun off the gravity compensations. And we get the informations(actual velocities) we want from the topic /robot/limb/right/gravity_compensation_torques, and then use the PID algrithm to control it(S0 joint). <br />
Phenominon:<br />
The joint can move in desired speed but vibrate. This is because the actual velocity is not so accurate. So we may need to have a filter.
<br />
#######step 1.2: control seven joints at one time<br />
#####Step 2 : design a torque controller to control the position in Cartesian space<br />
#####Step 3 : combine a torque controller to control the force in Cartesian space<br />


#####Files Location:
- ./demos/demos_sysu_baxter/src/HPFC
<br /><br /><br />


<a name="Video"></a>
###Video
***
Wait
<br /><br /><br />


<a name="Quickstart"></a>
###Quickstart
***
Beofore you run this node, please make sure your computer have been connected to the baxter. Then move baxter's hands to keep a ball. It would be better if we place baxter's arm symmetrically. Next we need to start the joint trajectory actionlib server:

    $ rosrun baxter_interface joint_trajectory_action_server.py 2>&1 &
    
To start the hand control, we just next to run the baxter_dq_control node:

    $ rosrun dq_robotics baxter_dq_control

The last thing we should do is to press the itb button in left arm to define an original relative pose. Now we can move the right arm and the left arm will keep tracking to hold the  ball.<br />
what's more, you can also run the rqt_gui node:
     
     $ rosrun rqt_gui rqt_gui -s reconfigure

In there you can reset the PID parameters and stop the arm control, reset the original relative pose and start tracking without killing the baxter_dq_control node.<br /> 
To read more detail or find the solutions to some problems, please refer to <a href="#FAQ">**FAQ**</a> part below.
<br /><br /><br />


<a name="Structure"></a>
###Structure
***

When you run the baxter_dq_control node, it will do the next two things<br />
**The first thing** is to define an original relative pose. Actuall baxter is keeping relative pose of it's two arms not changed When it holds a ball. It means we can't hold the ball without original relative pose.<br />
**The second thing** is  tracking. The node will get the pose of both arms and caculates the reference pose of left arm using the pose of right arm and original relative pose. Then get the error of reference pose and actual pose and caculates the velocity of left arm's joint using PID Algorithm. 
<br /><br /><br />

<a name="FAQ"></a>
###FAQ
***