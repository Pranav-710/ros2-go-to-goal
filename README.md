# ROS 2 Go-to-Goal Controller

A C++ turtlesim example using pose feedback and proportional steering. The original `gtg.cpp` is preserved.

## Working

- Subscribe to `/turtle1/pose` and publish `geometry_msgs/msg/Twist` on `/turtle1/cmd_vel`.
- Distance = sqrt((goal_x-x)^2 + (goal_y-y)^2).
- Desired heading = atan2(goal_y-y, goal_x-x).
- Linear command = distance; angular command = 4 * (desired heading - current heading).
- Stop when close to the target.

## Run (after building)

In separate sourced terminals:

```bash
ros2 run turtlesim turtlesim_node
ros2 run go_to_goal gtg
```

Enter a nonzero goal coordinate, for example (8, 8). This is a suggested simulation test. The original code blocks on terminal input, uses zero as a sentinel, does not wrap heading error, and uses a small stopping tolerance. This is goal tracking rather than global path planning.

## Build

In a sourced ROS 2 terminal (install ROS 2, rosdep and colcon first):

```bash
mkdir -p ~/mini_projects_ws/src
cd ~/mini_projects_ws/src
git clone https://github.com/Pranav-710/ros2-go-to-goal.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select go_to_goal
source install/setup.bash
```

Source the workspace in each terminal. Build and runtime verification of this extracted package are pending. Source copied without algorithm changes from [Project](https://github.com/Pranav-710/Project); original attribution and Apache-2.0 license are retained.
