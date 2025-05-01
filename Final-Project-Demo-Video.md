# Overview

This page provides an overview of Matt Hartnett's contribution to the AESD Final Project

# Video Outline

See [Demo Video](https://drive.google.com/file/d/1pN2mqjhCmQdhfAnIChAXuZPoPZ2glYss/view?usp=drive_link)

The video demonstrates:
* The overall design of the robot, including a brief overview of all of the hardware components.
* The explanation for the lack of a mount for the distance sensor due to a 3D printer break down.
* The initialization procedure of the robot, including a built in test and calibration sequence.
* The primary operation of the robot, where it runs until an edge is detected, then turns about 90 degrees,
* The startup and stop sequence, which is as simple as flicking a switch!

Challenges

My most difficult challenge when implementing this project were:
* The distance sensor required an external library that was not in buildroot that had to be configured and linked correctly to be used.
* As part of the distance sensor implementation, there was a lot of hardware debugging before I was able to reliably measure the distance at the rate I required for the project.
* In order to test the motors, I had to fully design and implement an H-bridge circuit, which required a lot of it's own debugging in addition to getting the gpiod running.
* libgpiod has multiple incompatible versions, so finding and using the correct one wasn't the most straightforward.

Lessons Learned

The most important topics I learned from this project were:
* Don't upgrade your 3D printer mid-project. Ever.
* Bring up hardware first, starting with the most fundamental aspects that will be re-used the most.
* Test every individual component at each step, as you never know what might fail in an unexpected way.
