# Overview
This page provides an overview of work done by Swati in AESD Final Project.

# Demo Video Outline
Find the AESD Final Project Demo video here.

# The Demo video demonstrates:

* Establish Yocto environment on Raspberry Pi 3B+
* Socket Communication between Socket Client and YOCTO Socket Server. I wrote Socet server code and integrated in Yocto image.
* Added Mutex protection for multithreaded environment of multiple pseudo sensors. 
* Written LCD and LED interfacing code and integrated them to buildroot client.

# Major Challenges
My most difficult challenge when implementing this project were:
* WiFi and ssh setup on RPi with Yocto image.
* To establish such a modular repository structure which makes future updates or new package/meta layer addition easy.
* LCD interfacing issues after integrating all sensors together.

# Learnings: