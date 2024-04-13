# Overview

This page provides an overview of Idris's contribution to the AESD Final Project RaspberryPi Door Unlocker

# Video Outline
See [Youtube video](https://youtu.be/UC6rttG2oL0)

The video demonstrates:
- The code for the server application
- The code for the Desktop/Mobile client application
- A live use of the application

## Challenges
My most difficult challenge when implementing this project were:
* Cross compiling Qt 6 for the Raspberry Pi 3 
* Adding the libgpiod and Qt6 dependencies to the yocto image
* Developing the server app without debug support because the libgpiod in yocto
is more recent (and has widely different api) than what Raspbian package feed has.

## Lessons Learned
The most important topics I learned from this project were:
* Just because your yocto build failed doesn't mean your config is faulty, it could be something else.
* Cross-compiling and debugging are a breeze once you have a proper setup.
* Whenever possible try on PC first, then port to target

