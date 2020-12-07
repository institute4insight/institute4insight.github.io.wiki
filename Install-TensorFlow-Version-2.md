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
![install_1](imgs/nvidia_install_1.png | width=400) 
![install_1](imgs/nvidia_install_6.png | width=400)

A temporary folder is used to extract files from the archive. Use default path.
![install_1](imgs/nvidia_install_2.png | width=400)

The installer performs a compatibility check. If everything is in order it prompts for the user agreement.
![install_1](imgs/nvidia_install_3.png | width=400)  ![install_1](imgs/nvidia_install_4.png | width=400)

Installation may take a few minutes. If you selected the "network" type the installer will download additional files.
![install_1](imgs/nvidia_install_7.png | width=400) ![install_1](imgs/nvidia_install_8.png | width=400) ![install_1](imgs/nvidia_install_9.png | width=400)

One everything is completed the installer presents a summary screen.
![install_1](imgs/nvidia_install_10.png | width=400)


