### Safety Invariants

* robot must not collide with any objects (binary COLLISION objective)

### Quality Attributes

* **accuracy:** what is the delta between the robot's believed position and its actual position (upon reaching the goal).

### Parameters

Perhaps it makes sense to describe missions using either an XML or JSON format?

* provide a default configuration for the robot
* provide a world file (and its associated map file)
* specify the spawn point for the robot within the world

### Measurements

#### Accuracy

We can measure pose accuracy at any given point by comparing the robot pose (provided to us by Gazebo: ) to its odometry (usually provided by the /odom topic as nav_msgs/Odometry).

* there's also an `amcl_pose`