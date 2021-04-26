### Project Definition:
A minimal operating system is one that has been stripped of all unnecessary components and provides only the functionality needed for a specific purpose. Minimal OS is particularly is useful in virtualization environments where a trimmed OS can be used to save time and resources in deployment and configuration. Our goal is to build a Minimal OS to support only the required functionalities. We will be implementing a socket client relationship in which we will have two servers with four sensors. The data from the sensors will be sent over socket to the client. The client will send alerts based on thresholds of the sensors. Client will implement inter-process communication to utilize shared memory functionality with LCD interfacing.Client will also run X-client and the data can be accessed by X-server running on Windows or Ubuntu remotely.


### Goal: 
* Building a Minimal OS using **YOCTO**
* Building a Minimal OS using **BUILDROOT**
* Implementing I2C,GPIO driver
* Implementing inter-process communication
* Implementing  X-client, server applications and server-client relationship

### Motivation:
* Main motive is to implement Minimal OS using **Yocto** and **Buildroot**, to learn about the resources available in Yocto and Buildroot to minimize the image size of OS.
* Implementing Interprocess communication
* I2C , GPIO drivers.
### Block Diagram:
![Block Diagram](https://github.com/cu-ecen-5013/final-project-swatikadivar/blob/master/updated_block_dia.PNG)
# Target Build System

We are going to use Buildroot and Yocto both of the platforms and will compare the end result and development difficulties/issues faced during the implementation phase.

# Hardware Platform

As We are implementing a server-client system, we will be using three Raspberry Pi boards for our project. Two for the servers and one for the client.

# Open Source Projects Used

We will use Yocto and Buildroot packages. On servers, we need to update dependency applications with Yocto and Buildroot packages, which may require to use of open-source implementations. We will update later if we use any.

# Previously Assignment Content

We will be implementing Socket server learnt in previous assignment. However, as we are building socket communication for server-client implementation, we will refer aesdsocket Assignment content and for building Buildroot & Yocto packages we will refer to related Assignments.

# Previously Discussed Content
We will be implementing Inter-process communication using mqueue that was previously discussed in lectures. 

# New Content

New content will include adding applications as described below.

We are planning to build a minimal Operating System for client with X-client that could be accessed by X-server that's remote.

We will be adding various sensors interfacing with RPi servers and LCD and LEDs with RPi Client.

# Shared Material

We are not using any portion of the project leveraged from other coursework.


# Source Code Organization

Buildroot Repository will be hosted at [BuildrootServer-Repo](https://github.com/cu-ecen-5013/final-project-Maitreyee2095.git)

Yocto Repository will be hosted at [YoctoServer-Repo](https://github.com/cu-ecen-5013/final-project-swatikadivar.git)

Client-X code will be hosted in a repository at [Client-Repo](https://github.com/cu-ecen-5013/final-project-modi-disha.git)

# Group Overview

### Team project members:

Swati Kadivar: 
* Implementation of Yocto socket server and respective client-server communication. 
* Add LCD interface at Client end to print alert for beyond threshold data received from sensors connected to servers.
* Add LED interface for all individual sensors to indicate beyond threshold data received from sensors.

Maitreyee Rao: 
* Implementation of Buildroot socket server and respective client-server communication.
* Interface GPIO sensors(Ultrasonic sensor) with buildroot.
* Implement X-client X-server communication.

Disha Modi: 
* Implementation of Buildroot client and respective client-server communication.
* Implement inter-process communication using message-queue.
* Interface i2c sensor with socket server.


# Schedule Page
[Link to Schedule Page](https://github.com/cu-ecen-5013/final-project-swatikadivar/wiki/Schedule-Page)

# Demo Video Wiki Pages:
* [Maitreyee Rao's Wiki page for Demo](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/wiki/Maitreyee's-Final-Project-Demo).
* [Swati Kadivar's Wiki page for Demo](https://github.com/cu-ecen-5013/final-project-swatikadivar/wiki/Swati's-Final-Project-Demo).
* [Disha Modi's Wiki page for Demo](https://github.com/cu-ecen-5013/final-project-modi-disha/wiki/Disha's-Final-Project-Video).

# Future expansion

* In future, we can add specific applications to both buildroot and Yocto servers and can control them from client side using GUI interface.
* We can make all sensors data real-time. In current project, pseudo sensors are implemented on Yocto server. We can interface actual sensors in place of those pseudo sensors.