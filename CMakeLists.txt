cmake_minimum_required(VERSION 3.12)
project(go_to_goal)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(turtlesim REQUIRED)

add_executable(gtg src/gtg.cpp)
ament_target_dependencies(gtg rclcpp geometry_msgs turtlesim)

install(TARGETS gtg DESTINATION lib/${PROJECT_NAME})

ament_package()
