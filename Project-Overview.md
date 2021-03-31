### Project Definition:
A minimal operating system is one that has been stripped of all unnecessary components and provides only the functionality needed for a specific purpose. Minimal OS is particularly is useful in virtualization environments where a trimmed OS can be used to save time and resources in deployment and configuration. Our goal is to build a Minimal OS to support only the required functionalities. We will be implementing an X-server client relationship.
### Goal: 
* Building a Minimal OS using **YOCTO**
* Building a Minimal OS using **BUILDROOT**
* Implementing  X-client, server applications and server-client relationship

### Motivation:
* Main motive is to implement Minimal OS using **Yocto** and **Buildroot**, to learn about the resources available in Yocto and Buildroot to minimize the image size of OS.
### Block Diagram:
![Block Diagram](https://github.com/cu-ecen-5013/final-project-swatikadivar/blob/master/aesd%20block%20diagram.jpg)
# Target Build System

We are going to use Buildroot and Yocto both of the platforms and will compare the end result and development difficulties/issues faced during the implementation phase.

# Hardware Platform

As We are implementing a server-client system, we will be using three Raspberry Pi boards for our project. Two for the servers and one for the client.

# Open Source Projects Used

We will use Yocto and Buildroot packages. On servers, we need to update dependency applications with Yocto and Buildroot packages, which may require to use of open-source implementations. We will update later if we use any.

# Previously Assignment Content

We are not intending to use any assignment content completely. However, as we are building socket communication for server-client implementation, we will refer aesdsocket Assignment content and for building Buildroot & Yocto packages we will refer to related Assignments.

# Previously Discussed Content

As of now, we are not intending to use previously discussed content. 

# New Content

New content will include adding applications as described below.
We are planning to build a minimal Operating System with office applications on a server implemented with the Buildroot package, and another minimal Operating System with e-mailing applications on a server implemented with the Yocto package. 

# Shared Material

We are not using any portion of the project leveraged from other coursework.


# Source Code Organization

Buildroot Repository will be hosted at [BuildrootServer-Repo](https://github.com/cu-ecen-5013/final-project-Maitreyee2095.git)

Yocto Repository will be hosted at [YoctoServer-Repo](https://github.com/cu-ecen-5013/final-project-swatikadivar.git)

Client-X code will be hosted in a repository at [Client-Repo](https://github.com/cu-ecen-5013/final-project-modi-disha.git)

# Group Overview

### Team project members:

Swati Kadivar: Implementation of Yocto server and respective client-server communication

Maitreyee Rao: Implementation of Buildroot server and respective client-server communication

Disha Modi: Implementation of client and necessary server applications.


# Schedule Page
[Link to Schedule Page](https://github.com/cu-ecen-5013/final-project-swatikadivar/wiki/Schedule-Page)

