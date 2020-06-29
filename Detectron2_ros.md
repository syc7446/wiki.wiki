# Troubleshootings
1. ROS setup with python3.

(1) Refer to this [blog](https://medium.com/@beta_b0t/how-to-setup-ros-with-python-3-44a69ca36674).

(2) If you see the following error:
```
Traceback (most recent call last):
  File "/home/yoon/Workspace/detectron2_ros/src/detectron2_ros/src/detectron2_ros", line 6, in <module>
    import cv2 as cv
ImportError: /opt/ros/kinetic/lib/python2.7/dist-packages/cv2.so: undefined symbol: PyCObject_Type
```
This [thread](https://stackoverflow.com/a/45600655) might help.

(3) If you face the following error:
```
CMake Error at /usr/share/cmake-3.5/Modules/FindBoost.cmake:1677 (message):
  Unable to find the requested Boost libraries.

  Boost version: 1.58.0

  Boost include path: /usr/include

  Could not find the following Boost libraries:

          boost_python3

  No Boost libraries were found.  You may need to set BOOST_LIBRARYDIR to the
  directory containing Boost libraries or BOOST_ROOT to the location of
  Boost.
Call Stack (most recent call first):
  CMakeLists.txt:11 (find_package)
```
Refer to this [thread](https://stackoverflow.com/a/50291787).