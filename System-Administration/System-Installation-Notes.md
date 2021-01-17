## OpenCV
The computer vision package [OpenCV](https://opencv.org/) needs to be installed from the GitHub repository.
https://github.com/opencv/opencv/


### ARC Centos7
While Ubuntu offers recent versions of OpenCV, the Centos distribution requires to install from source.
Detailed steps are listed at https://www.learnopencv.com/install-opencv3-on-ubuntu/

The following a customized cmake command for ARC:
```
cmake3 -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D INSTALL_C_EXAMPLES=ON \
      -D INSTALL_PYTHON_EXAMPLES=ON \
      -D WITH_TBB=ON \
      -D WITH_V4L=ON \
      -D WITH_QT=OFF \
      -D WITH_OPENGL=ON \
      -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
      -D BUILD_EXAMPLES=ON ..
```


## Network File System

### Export
