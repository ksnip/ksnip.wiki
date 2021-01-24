# Installing ksnip from source

Assuming here you're starting from a clean system and you want to install the projects files in `~/projects`.
Cloning and build is same for all systems, the only difference is the installation of dependencies.

## Ubuntu
`$ sudo apt-get install build-essential git cmake qtbase5-dev libqt5svg5-dev qttools5-dev extra-cmake-modules libqt5x11extras5-dev libxcb-xfixes0-dev`  

## Following steps are the same for every install
`$ cd ~`  
`$ mkdir projects && cd projects`  
`$ git clone https://github.com/ksnip/kColorPicker`  
`$ git clone https://github.com/ksnip/kImageAnnotator`  
`$ git clone https://github.com/ksnip/ksnip`  
`$ cd kColorPicker `  
`$ mkdir build && cd build`  
`$ cmake .. && make && sudo make install`  
`$ cd ../../`  
`$ cd kImageAnnotator `  
`$ mkdir build && cd build`  
`$ cmake .. && make && sudo make install`  
`$ cd ../../`  
`$ cd ksnip`  
`$ mkdir build && cd build`  
`$ cmake .. && make && ./src/ksnip`  