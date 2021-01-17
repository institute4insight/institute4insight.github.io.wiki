Instructions for TensorFlow on workstations and personal computers. If you have a working solution with more recent versions, please, let up know by submitting an issue ticket.

The recommended software versions are:

|Software| Version| Comment |
|-----|-----|---|
|TensorFlow | 2.1.0 | Installed with Anaconda |
|Python | 3.7 | |
|NVidia CUDA | 10.2 | |


# Install NVidia Cuda 10.2
Download CUDA 10.2 from https://developer.nvidia.com/cuda-10.2-download-archive?

Select target operating system and installer type. For Windows-10 64 Bit select https://developer.nvidia.com/cuda-10.2-download-archive?

![NVidia Select Target](imgs/nvidia_select_target.png)

Download all listed packages and install in the order. The "Base Installer" needs to be run first. Then apply the patches in their respective order.

![NVidia Select Target](imgs/nvidia_packages.png)

## Run install programs
The installer programs need to be run with administrative priviliges. The following shows screenshots of the steps on Windows 10. Linux and mac OS offer command line interfaces.

Select "Express Installation". The installer may alert that Visual Studio is not installed. Ignore...we don't need it.
![install_1](imgs/nvidia_install_1.png) 
![install_1](imgs/nvidia_install_6.png)

A temporary folder is used to extract files from the archive. Use default path.
![install_1](imgs/nvidia_install_2.png)

The installer performs a compatibility check. If everything is in order it prompts for the user agreement.
![install_1](imgs/nvidia_install_3.png)  ![install_1](imgs/nvidia_install_4.png)

Installation may take a few minutes. If you selected the "network" type the installer will download additional files.
![install_1](imgs/nvidia_install_7.png) ![install_1](imgs/nvidia_install_8.png) ![install_1](imgs/nvidia_install_9.png)

One everything is completed the installer presents a summary screen.
![install_1](imgs/nvidia_install_10.png)


# Python 3.7 and TensorFlow 2.1 on Anaconda
Regardless of which Python version you used to install Anaconda. This software allows users to create multiple **environments** with different Python versions.

Create a new environment with Python 3.7:
![Conda new environment](imgs/conda_create_new_environment.png)

Then install the Tensorflow and Keras. While TensorFlow in version 2 no longer separates CPU and GPU installations, they still show up on Anaconda. Select the GPU version:
![Conda install TF](imgs/conda_select_tf.png)

Also install any other packages that are needed for your project.

