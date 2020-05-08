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

## Troubleshooting
### Virtualenv-related issues
- When creating a new virtualenv and facing `ModuleNotFoundError: No module named 'cv2'` error, it is a symlink issue (no need to install vision_opencv): https://stackoverflow.com/a/21212023

### Other issues
- `AttributeError: module 'keras.engine.topology' has no attribute 'load_weights_from_hdf5_group_by_name'`: https://github.com/matterport/Mask_RCNN/issues/566#issuecomment-396624673
- `ImportError: dynamic module does not define module export function (PyInit_cv_bridge_boost)`: See https://stackoverflow.com/a/60086234 and https://medium.com/@beta_b0t/how-to-setup-ros-with-python-3-44a69ca36674
- The above might give you `ModuleNotFoundError: No module named 'em'`. Then, do `sudo apt-get install python3-empy`