# Go to goal in ROS 2

A small C++ node to move the turtle towards an entered (x, y) coordinate. I used the pose feedback from turtlesim to calculate the distance and direction to the target.

## Controller

```text
dx = goal_x - x
dy = goal_y - y
distance = sqrt(dx*dx + dy*dy)
heading = atan2(dy, dx)

linear.x = distance
angular.z = 4 * (heading - theta)
```

The node subscribes to /turtle1/pose and publishes Twist messages on /turtle1/cmd_vel. Both velocities become zero when the distance is below the stopping tolerance.

## Build

With ROS 2, colcon and rosdep installed and sourced:

```bash
mkdir -p ~/mini_projects_ws/src
cd ~/mini_projects_ws/src
git clone https://github.com/Pranav-710/ros2-go-to-goal.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select go_to_goal
source install/setup.bash
```

Run in separate sourced terminals:

```bash
ros2 run turtlesim turtlesim_node
ros2 run go_to_goal gtg
```

Try (8, 8) as the target. The original code takes terminal input inside the pose callback and uses zero as a sentinel. Angle wrapping, velocity limits and a more practical stopping tolerance are improvements to try. This is goal tracking, not obstacle avoidance.

[src/gtg.cpp](src/gtg.cpp) is unchanged from [Project](https://github.com/Pranav-710/Project). The standalone package still needs a build and runtime check. [Apache-2.0 license](LICENSE).
