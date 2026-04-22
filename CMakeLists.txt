cmake_minimum_required(VERSION 3.10)
project(vr_haptic_msgs)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 1. Detect ROS Version
set(ROS_VERSION $ENV{ROS_VERSION})

# Define the list of message files once to keep it DRY
set(msg_files
  "msg/ManoLandmarks.msg"
  "msg/HandGesture.msg"
  "msg/Taxel.msg"
  "msg/HapticReadings.msg"
)

set(raw_msg_files
  "ManoLandmarks.msg"
  "HandGesture.msg"
  "Taxel.msg"
  "HapticReadings.msg"
)

if(ROS_VERSION EQUAL 1)
    # --- ROS 1 (Catkin) Logic ---
    find_package(catkin REQUIRED
      COMPONENTS
        roscpp
        sensor_msgs
        geometry_msgs
        std_msgs
        message_generation
    )

    add_message_files(FILES ${raw_msg_files})

    generate_messages(
      DEPENDENCIES
      std_msgs
      geometry_msgs
    )

    catkin_package(
      CATKIN_DEPENDS
        roscpp
        sensor_msgs
        geometry_msgs
        std_msgs
        message_runtime
    )

    include_directories(${catkin_INCLUDE_DIRS})

elseif(ROS_VERSION EQUAL 2)
    # --- ROS 2 (Ament) Logic ---
    find_package(ament_cmake REQUIRED)
    find_package(rosidl_default_generators REQUIRED)
    find_package(sensor_msgs REQUIRED)
    find_package(geometry_msgs REQUIRED)
    find_package(std_msgs REQUIRED)

    set(msg_files_with_path "")
    foreach(msg ${raw_msg_files})
        list(APPEND msg_files_with_path "msg/${msg}")
    endforeach()

    rosidl_generate_interfaces(${PROJECT_NAME}
      ${msg_files_with_path}
      DEPENDENCIES sensor_msgs geometry_msgs std_msgs
    )

    ament_package()

else()
    message(FATAL_ERROR "ROS_VERSION not detected. Please source a ROS distribution.")
endif()