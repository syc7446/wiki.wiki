# Jetson AGX Xavier Setup

- Initial setup using the SDK manager: https://www.youtube.com/watch?v=Pncjv6FoQzU
- Tensorflow installation: https://docs.nvidia.com/deeplearning/frameworks/install-tf-jetson-platform/index.html
- ROS installation: https://github.com/jetsonhacks/installROSXavier

# Mask R-CNN
## Setup
Ubuntu 18.04, ROS Melodic, Python 3.6

## Troubleshooting
- `AttributeError: module 'keras.engine.topology' has no attribute 'load_weights_from_hdf5_group_by_name'`: https://github.com/matterport/Mask_RCNN/issues/566#issuecomment-396624673
- `ImportError: dynamic module does not define module export function (PyInit_cv_bridge_boost)`: Remove `/devel` and `/build` and do `catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3 -DPYTHON_INCLUDE_DIR=/usr/include/python3.6m -DPYTHON_LIBRARY=/usr/lib/aarch64-linux-gnu/libpython3.6m.so`. Refer to https://stackoverflow.com/a/50291787
- The above might give you `ModuleNotFoundError: No module named 'em'`. Then, do `sudo apt-get install python3-empy`.