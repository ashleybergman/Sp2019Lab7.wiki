# Summary

The purpose of this lab is to learn and apply line following. We are only using light sensors to make our robot travel in a U-shaped path. There are multiple types of logical that you can use to follow the line, and it will take several attempts to perfect the rotation. In previous labs, we developed a threshold for the line sensor that differentiated between black tape and tile. We now are going to use those thresholds to determine when the right or left sensor detects the tape. Our goal is to keep the car centered over the tape with the line sensors on either side of the tape. In that case, when you detected the tape with a certain sensor, it would take the appropriate corrective action to steer it so that it is centered over the tape. Other navigation models are also possible. 

# Materials

The only materials used were the robot and its' parts, the Arduino application, as well as the tape for the robot to follow.

# Assembly Procedure

There was no physical assembly required in this lab; other than the robot being built previously. We did have to build a code on Arduino.

 - Objective: Use the light sensors to follow the line and turn around.

Task:
 - Write a control algorithm to make the Redbot follow the line.
 - Detect the end of the line.
 - Turn around and return to the starting location following the line.


# Test Equipment

The only Test Equipment used was the U-Shaped line of black tape on the ground.

# Test Procedure

I.	Using the data gathered in your previous sensors lab using the line sensor, write a program that will allow the Redbot to follow a black line.
II.	Write code to detect the end of the line.

![move it move it 2](https://user-images.githubusercontent.com/46691767/54573150-81666d00-49c1-11e9-936d-7c9ead2b38c7.jpg)

![moveit moveit 3](https://user-images.githubusercontent.com/46691767/54573168-8d522f00-49c1-11e9-90bd-d2709780c852.jpg)

III.	Write code to make the Redbot travel to the end of the line turn around and return to its starting location.

The only other test procedure is to make sure that the code is accurate and adjustable.

# Results

Our robot followed the line fairly well. We had about 30 trial runs before we had an almost successful one. If we had more time we could have perfected our code as well as tinkered with the robot sensors itself and make things better. Our best run had the robot follow the U all the way around once, turned, and followed the first half of the U until it didn't follow the tape.

# Discussion

We had some difficulties while coding our robot and could not get the robot to follow the U-shaped black tape consistently. Our main issue was that our values the sensors were reading were very spotty and it was hard to tell a major difference between the dark tape and the white tile values. I think it would be helpful to have 3 sensors instead of just 2, and also if the sensors were closer to the ground.