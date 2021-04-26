# Overview
This page provides an overview of work done by Swati in AESD Final Project.

# Demo Video Outline
Find the AESD Final Project Demo video [here](https://drive.google.com/file/d/1jhBlJI243dCGurz7UfcN6aYlXSLUI8OH/view?usp=sharing).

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

* I learned a lot about Yocto environment in this project as here I interfaced different hardware platform(RPi) than I interfaced in assignment content(qemu).
* Working with Yocto, I learned if I need to add new meta layers, I need to maintain them outside of Poky if adding poky and other meta layers as submodules. Because changes added inside poky will be lost while checking out fresh repo .
* While enabling WiFi on Yocto image I learned about how to add new packages in image which are available opensource.
* Also to accomplish any big task, it is always better to write down smaller code first and establish basic environment first.
* While interfacing peripherals, I learned that peripherals are slow compared to processors and so delay has very important role to play while showing critical alerts on peripherals.