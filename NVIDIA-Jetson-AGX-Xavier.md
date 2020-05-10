# Jetson AGX Xavier Setup

- Initial setup using the SDK manager: https://www.youtube.com/watch?v=Pncjv6FoQzU
- Tensorflow installation: https://docs.nvidia.com/deeplearning/frameworks/install-tf-jetson-platform/index.html
- ROS installation: https://github.com/jetsonhacks/installROSXavier
- OpenCV 3.4: https://www.jetsonhacks.com/2018/11/08/build-opencv-3-4-on-nvidia-jetson-agx-xavier-developer-kit/

# Xavier Power Mode

- To set to the maximum power mode, do `sudo nvpmodel -m 0`: https://www.jetsonhacks.com/2018/10/07/nvpmodel-nvidia-jetson-agx-xavier-developer-kit/

# Mask R-CNN
## Setup
Ubuntu 18.04, ROS Melodic, Python 3.6
- Install python3 libraries from `requirements.txt` but do it manually one by one using `python3 -m pip install [library-name]`

## Mask R-CNN ROS
- Github website: https://github.com/akio/mask_rcnn_ros

## How to Use
Ethernet and WiFi setting for master and Jetson AGX Xavier: https://risc.readthedocs.io/2-ros-network-wifi-ethernet.html

On the master machine:
1. `export ROS_MASTER_URI=http://[master_ip_address]:11311`
2. `export ROS_PI=[master_ip_address]`
3. Run `roscore`
4. For 5 and 6, you need additional terminals. It is important to note that you must do `source devel/setup.bash` before you do `export ROS_MASTER_URI=http://[master_ip_address]:11311` and `export ROS_PI=[master_ip_address]`
5. Run the `iai_kinect2` package: `rosrun kinect2_bridge kinect2_bridge _depth_method:=opengl _reg_method:=cpu` This is the case for my personal laptop. You won't probably need the arguments.
6. Run `topic_tools` so that Jetson can access to the topic data: `rosrun topic_tools relay /kinect2/qhd/image_color_rect /kinect2/qhd/image_color_rect/relay`

On Jetson AGX Xavier:
1. `source python_virtualenv/venv/bin/activate`
2. `source deval/setup.bash` in `mask_rcnn_ros`
3. `source install/setup.bash --extend` in `catkin_build_ws`
4. `export ROS_MASTER_URI=http://[master_ip_address]:11311`
5. `export ROS_PI=[jetson_ip_address]`
6. Run `mask_rcnn_ros` by: `roslaunch mask_rcnn_ros mask_rcnn.launch`

## Troubleshooting
### Mask R-CNN-related issues
- The following error might occur after you trained your custom dataset and use that weight (located in `/home/.ros/`). If you face the error message of `ValueError: Dimension 1 in both shapes must be equal, but are 12 and 324. Shapes are [1024,12] and [1024,324]. for 'Assign_682' (op: 'Assign') with input shapes: [1024,12], [1024,324].`, then refer to: https://github.com/matterport/Mask_RCNN/issues/363#issuecomment-385227648

### Virtualenv-related issues
- When creating a new virtualenv and facing `ModuleNotFoundError: No module named 'cv2'` error, it is a symlink issue (no need to install vision_opencv): https://stackoverflow.com/a/21212023

### Other issues
- `AttributeError: module 'keras.engine.topology' has no attribute 'load_weights_from_hdf5_group_by_name'`: https://github.com/matterport/Mask_RCNN/issues/566#issuecomment-396624673
- `ImportError: dynamic module does not define module export function (PyInit_cv_bridge_boost)`: See https://stackoverflow.com/a/60086234 and https://medium.com/@beta_b0t/how-to-setup-ros-with-python-3-44a69ca36674
- The above might give you `ModuleNotFoundError: No module named 'em'`. Then, do `sudo apt-get install python3-empy`