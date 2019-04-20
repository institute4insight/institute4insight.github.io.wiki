# Using OpenCV on ARC
The `cv2` module is currently available for Python 2.7. However it is not in the default location for Python modules. Users need add the new location to the system path:
```
import sys
sys.path.insert('/opt/local/lib/python2.7/site-packages')
import cv2
print cv2.__version__
```

# Installation
**Do not install OpenCV for Python with `pip`**
## mac OS
Use Homebrew to install (the latest version of) OpenCV
```
brew info opencv
brew install opencv
```

## Linux 
Some Linux distributions have recent version of OpenCV, however not CentOS. For that:
1. Clone the GitHub repository and follow 
the instructions at https://docs.opencv.org/3.4.1/d7/d9f/tutorial_linux_install.html

3. Create a script `my_cmake.sh` or cut-n-paste into terminal
```
cmake3 -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D INSTALL_C_EXAMPLES=ON \
      -D INSTALL_PYTHON_EXAMPLES=ON \
      -D WITH_TBB=ON \
      -D WITH_V4L=ON \
      -D WITH_QT=OFF \
      -D WITH_OPENGL=ON \
      -D OPENCV_ENABLE_NONFREE=ON \
      -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
      -D BUILD_EXAMPLES=ON ..
```

3. Create symbolic links:
```
/usr/lib64/python2.7/site-packages/cv2.so -> /usr/local/lib/python2.7/site-packages/cv2.so
/usr/lib64/python3.4/site-packages/cv2.cpython-34m.so -> /usr/local/lib/python3.4/site-packages/cv2.cpython-34m.so
```