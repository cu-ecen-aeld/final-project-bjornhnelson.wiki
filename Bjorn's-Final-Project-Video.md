# Overview

This page provide's an overview of Bjorn's contribution to the AESD home security system final project

# Video Outline
See <TODO: insert link to video>

The video demonstrates:
* MQTT communication between client and server
* Visualization of sensor data and captured images
* Bjorn's contributions to the project

## Challenges
My most difficult challenge when implementing this project were:
* Understanding how online resources/guidance could be applied within the limitations inherent to a build system
* Figuring out how to modify boot files (fixup_x.dat and start_x.elf) to get camera module image captures working
* Changes on GitHub to linux-firmware-rpidistro recipe within meta-raspberrypi layer temporarily broke our Yocto build midway through the project
* ...

## Lessons Learned
The most important topics I learned from this project were:
* How to create Buildroot and Yocto images and flash them onto an SD card for specific hardware
* How to implement MQTT data transfer of images using the mosquitto message broker and Paho MQTT Python library
* How to easily generate Yocto recipes for Python modules listed on pypi.org by using the pipoe command line tool
* How to use an operating system like Raspbian to speed up development when testing new features or peripherals
* ...
