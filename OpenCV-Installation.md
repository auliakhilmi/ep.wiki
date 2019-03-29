## This is installation OpenCV for EP-2019
### Step 1 : Update your Ubuntu

`$ sudo apt-get update && sudo apt-get upgrade`

### Step 2: Installing all the recommended packages, which are:

* Compilers:

`$ sudo apt-get install build-essential`

* **Required :**

`$ sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev`

`$ sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev`

`$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev`

`$ sudo apt-get install libxvidcore-dev libx264-dev`

`$ sudo apt-get install libgtk-3-dev`

`$ sudo apt-get install libatlas-base-dev gfortran`

`$ sudo apt-get install python2.7-dev python3.5-dev`

### Step 3: Download OpenCV source:
* Download OpenCV 3.3.0 :

`$ cd ~`

`$ wget -O opencv.zip https://github.com/opencv/opencv/archive/3.3.0.zip`

`$ unzip opencv.zip`

* Download OpenCV Contrib :

`$ cd ~`

`$ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.3.0.zip`

`$ unzip opencv_contrib.zip`

### Step 4: Configuring and compiling

* Configure your build using cmake:

`$ cd ~/opencv-3.3.0/`

`$ mkdir build`

`$ cd build`

`$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D INSTALL_PYTHON_EXAMPLES=ON \
      -D INSTALL_C_EXAMPLES=OFF \
      -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-3.3.0/modules \
      -D BUILD_EXAMPLES=ON ..`

* Compile OpenCV while you are in in the build folder:

`$ make -j4`

* Last step: install OpenCV (remember that you still in the build folder)

`$ sudo make install`

`$ sudo ldconfig`