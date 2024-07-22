# Contents

1. [Linux](#linux)
2. [Jetson Orin set up](#jetson-orin)
3. [Jetson Xavier set up](#jetson-xavier)
5. [Jetson Repository set up](#jetson-repository-set-up)

# Linux 

## Prerequisites

* For systems using Linux based on Ubuntu 22.04 LTS.
* virtualenv 
* CUDA 12.4
* Ultralytics (only to test on yolov8)

```
$ git clone git@github.com:Juanx65/ArtTRT.git
$ cd ArtTRT/
$ virtualenv env
$ source env/bin/activate
$ pip install --no-cache-dir -r requirements.txt
```

# Jetson Orin

First, you will need to set up your Jetson Orin device. To do so, you will need a computer with Ubuntu 22.04 and follow the instructions below.

## Jetpack 6.0

Download and install the [SDK Manager](https://developer.nvidia.com/sdk-manager) on an Ubuntu 22.04 system. Then, follow the instructions provided in the SDK Manager user interface to set up your Jetson Orin device. If you need more information on the installation process, refer to [this guide](https://docs.nvidia.com/jetson/archives/jetpack-archived/jetpack-60/install-setup/index.html). For more information about JetPack, refer [here](https://developer.nvidia.com/embedded/jetpack).

# Jetson Xavier

First, you will need to set up your Jetson Xavier. To do so, you will need a computer with Ubuntu 20.04 and follow the instructions below.

## Jetpack 5.0.2

Download and install the [SDK Manager](https://developer.nvidia.com/sdk-manager) on an Ubuntu 20.04 system. Then, follow the instructions provided in the SDK Manager user interface to set up your Jetson Xavier device. If you need more information on the JetPack 5.0.2, refer to [this guide](https://developer.nvidia.com/embedded/jetpack-sdk-502#collapseJetsonorin). For more information about JetPack, refer [here](https://developer.nvidia.com/embedded/jetpack).

# Jetson Repository set up

Once you have the Jetson device ready, you can follow the instructions below on the device to use the repository.

## Install pip and virtualenv

To install pip and virtualenv on the Jetson device, use these commands in its terminal.

```
$ sudo apt-get install python3-pip
$ pip install virtualenv
```

You might encounter a message like `WARNING: The script virtualenv is installed in '/home/your_user_name/.local/bin'` which is not on PATH. Therefore, it is necessary to add it to the PATH.

```
$ sudo apt-get install nano
$ sudo nano ~/.bashrc
```

At the end of your `~/.bashrc` file, add the following line:

```
export PATH=/home/your_user_name/.local/bin:$PATH
```

Remember to run `source ~/.bashrc` to apply the changes.

Create and activate a virtual environment in the ArtTRT repository folder, use the following commands:

```
$ git clone git@github.com:Juanx65/ArtTRT.git
$ cd ArtTRT/
$ virtualenv env --system-site-packages
$ source env/bin/activate
```

This will create a virtual environment named `env` and activate it.


## Install PyTorch

Depending on the version of Jetpack used, and according to the official Nvidia page [PyTorch for Jetson](https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048), download the appropriate wheel file.

For example, for PyTorch 2.2.0 with Jetpack 6.0 we download the following wheel:

`wget https://developer.download.nvidia.cn/compute/redist/jp/v60dp/pytorch/torch-2.2.0a0+6a974be.nv23.11-cp310-cp310-linux_aarch64.whl`


and install the wheel as follows:

```
$ sudo apt-get install libopenblas-base libopenmpi-dev  
$ pip install torch-2.2.0a0+6a974be.nv23.11-cp310-cp310-linux_aarch64.whl
```

To verify the installation:

```
$ python
>>import torch
>>torch.cuda.is_available()
True
>>exit()
```

## Install torchvision

Download the torchvision Git repository for the specific version tag according to the version of PyTorch installed. In this example case, it is version 2.2.0. The corresponding tag for this version is v0.17.1, as indicated [here](https://github.com/pytorch/vision/releases/tag/v0.17.1).

Therefore, it is installed as follows:

```
$ git clone --branch v0.17.1 https://github.com/pytorch/vision torchvision
$ cd torchvision
$ export BUILD_VERSION=0.17.1
$ python setup.py install
$ pip3 install pillow==8.4.0
```

## pip dependencies

Install the following pip packages in this order:

```
$ pip install onnx
$ pip install ultralytics
$ pip install numpy --upgrade
$ pip install --upgrade scipy
$ pip install polygraphy
$ pip install onnx_opcounter
$ pip install torchinfo
```

