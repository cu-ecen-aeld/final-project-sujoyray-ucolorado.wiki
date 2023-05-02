
# Overview
The name of project is **ARM-Azure Cloud Storage Gateway**. The goal of this project is to develop an embedded storage controller, which will store user data into a SATA drive and will interface 
with Microsoft Azure. The cloud connectivity will enable users to access the data stored in the SATA drive from anywhere via the internet.
The storage controller will use the TI AM1808 controller, and the data will be synchronized to Azure Blob Storage. 


## Hardware:

In this project, Embest SBC8018 fitted with TI AM1808 will be used. The TI AM1808 chip will serve as the core of the storage controller. 
It has a high-performance ARM926EJ-S core with a clock speed of up to 375 MHz and a built-in SATA controller. The TI AM1808 controller will 
interface with a SATA transceiver chip to communicate with the SATA drive, as well as with an Ethernet controller chip to interface 
with Azure Blob Storage.


## Software:

To program the TI AM1808, yocto based build system will be used. Yocto is a Linux build system that allows developers to create custom 
Linux distributions for embedded devices. It provides a set of tools and metadata that enables developers to configure, build, and 
package their own Linux distribution tailored to their specific needs. One of the main benefits of Yocto is its flexibility. 
Developers can choose which packages to include in their distribution, as well as configure the kernel, boot loader, and system libraries. This makes it well-suited for a wide range of embedded devices, from small sensors to industrial controllers.

Embest SBC8018 is not officially supported either in Linux Kernel or in UBOOT. So, support for the board will have to be enabled in Linux
Kernel and as well as in UBOOT. The plan is to use Linux 5.10 with a fallback plan of using Kernel 5.6.  The board came with a CD containing the source code 
based on Linux 2.6 Kernel. As a hobby project, I have added support for 5.6 Kernel for this board.  This BSP and my previous work on 5.6 Kernel 
will be used as reference to add necessary support for Linux 5.10 Kernel and as well as U-Boot v2021.01.

After porting the changes into latest Kernel and Uboot, the support for the platform needs to be added into yocto environment. 

The linux kernel will be configured to enable the SATA interface in order to communicate with the 
SATA drive. The Ethernet interface will be configured to connect with Azure Blob Storage. The REST interface will be used to 
synchronize the data with the Azure storage blob.


## Cloud Connectivity:

To connect the storage controller to Azure Blob Storage, an Azure Storage account will have to be created. 
Data will be synchronized between the local hard drive and the Azure storage blob using the REST interface. Users will be able to 
access the data stored in the SATA drive by accessing the storage container in Azure Blob Storage over the internet.

## Security:

To ensure the security of the data stored on the SATA drive and in Azure Blob Storage, encryption and 
access control mechanisms will be enabled. Microsoft Azure supports various industry-standard encryption algorithms, 
role-based access control (RBAC), Shared Access Signatures (SAS) tokens etc. SAS provide time-limited access to resources 
in Azure Blob Storage. One or more of these security features will be enabled to ensure the safety of user data.

## System stack overview:

The embedded software stack as shown below will be broken down into following layers:
1. Application layer.
2. Linux Kernel and BSP layer. 
3. UBOOT - the bootloader.

### U-BOOT

The U-BOOT layer is responsible booting the system. After Power-on reset, the on-chip BOOT-ROM will copy the Secondary Program Loader (SPL)
into internal RAM. This module is responsible for initializing the DDR. After that, it will copy the UBOOT code from NAND flash into 
DDR. U-BOOT is responsible for further system initialization such as clocks, GPIO etc. It is then waits for user input for a pre-defined
amount of time. If the timeout is reached and no user input is available, it then boots the Linux kernel.


### Linux Kernel

It is the heart of Azure storage gateway. It provides the necessary driver support to connect to SATA driver. It also provides the 
networking stack, which will be used to connect to Azure blob storage. It also provides various services such as timer, UART, GPIO (for LED)
etc.


### Application Layer

The heart of the application layer is Busybox. It provides the Shell interface, which will be heavily used during the project. The
Drive State monitoring Module will monitor if any data is written on the SATA drive. As soon as any data is written, it will call 
Azure Authentication and Connectivity Module and Rest interface to synchronize the data with the cloud.
 
![SystemStackOverview](./image/003-SoftwareStack.PNG)

## System Data flow:

Below are the steps for system data flow:

1. User writes the data into SATA drive using various file system utilities.
2. Disk monitoring layer detects data change in drive. It calls Azure Azure Connectivity and authentication module.
3. Azure Connectivity and authentication module connects to Azure Blob storage. After successful connection, it calls Data Synchronization Module.
4. The Data Synchronization Module over REST interface is responsible for copying the data from hard drive to cloud. 

## Update after the implementation

Please note item 2) has been implemented using **inotifywait** tool. Also, items 3) and 4) have been implemented using **CURL**. These applications are invoked from a custom bash script. At the time of initial write-up it was not clear how to implemented it. So, it was written in that way. In the absence of these industry standard tools, the information above still holds good.


![SystemDataFlow](./image/004-CloudData.PNG)

** Image source for cloud: It was provided by Microsoft PowerPoint online image search
## Practical usage:

The embedded storage controller can be used in a variety of applications, including data logging, industrial automation, 
and remote monitoring. Users can access the data stored in the SATA drive from anywhere via the internet, making it ideal 
for remote applications where physical access to the data is not possible or practical. The storage controller can also be 
used in conjunction with other cloud services, such as Azure Machine Learning, to perform advanced analytics and predictive 
modeling on the data stored in Azure Blob Storage.


# Target Build System

In this project Yocto based build system will be used. The motivation for using Yocto are as follows:

1. Yocto is a free and open-source project that provides a set of tools and templates for creating custom Linux distributions for 
embedded systems. 

2. It allows developers to build a customized Linux distribution specific to their hardware and software requirements. 

3. The Yocto Project provides a collection of tools for building, configuring, and managing embedded Linux systems, including a 
build system based on the OpenEmbedded project, a Linux kernel configuration tool, and a package management system. 

4. It provides the ability to create a reproducible build environment. 

5. The Yocto Project also provides a large number of pre-built packages and software components, making it easier for developers to add 
functionality to their custom Linux distribution.




# Hardware Platform

In this project, Embest SBC8018 will be used. SBC8018 is a Single Board Computer, which uses TI AM1808 Microprocessor. This is my personal
board. It is based on ARM926EJ-S core. The feature of the platform has been mentioned below.


## Platform feature

1. 375MHz TI AM1808 ARM926 microprocessor
2. Onboard 128MByte DDR SDRAM + 128MByte NAND Flash
3. UART, USB, Ethernet, LCD/TSP, SATA, Camera, Audio, TF, JTAG
4. Optional Wi-Fi, camera and 3G modules
5. 2 x 40 pin extension connectors
6. Two MMC/SD Card Interface with Secure Data I/O (SDIO) Interfaces
7. 1 x USB2.0 OTG port, High-speed (Mini USB type) - 1 x USB1.1 Host port, Full-speed (USB-A type)
8. 1 x Serial ATA connector, supports both SATA I (1.5 Gbps) and SATA II (3.0 Gbps)

![Embest board](./image/002-Sbc8018con.gif)

** Image source: https://www.elinux.org/SBC8018_en

## Setup

Below is the picture of the setup, which will be used to develop the project. In the picture, the SATA SSD drive is
connected with the board. The Lautrebach Trace32 JTAG debugger has been connected for the debugging purpose.

![Embest Setup](./image/001-setup.jpg)

## Plan to enable the HW
1. Embest SBC8018 is almost similar to TI's Omap-l138 development kit. It has been decided to leverage the UBOOT and Kernel configuration 
as much as possible from TI's Omap-l138 development kit.
2. In addition to above, the board came with Linux Kernel 2.6 support. This can be used as a good reference. 
3. I have ported Kernel 5.6 into the board. This can be used as a good reference.
4. There is Yocto support available for Omap-l138 development kit. Please see the link https://github.com/YoeDistro/meta-ti. The support 
for Embest SBC8018 will be added under the same framework.


# Open Source Projects Used

Below is the list of Open-source components, which will be used to build the solution.

1. In this project, Linux Kernel, UBOOT and Yocto build environment are the open-source components.
2. The defconfig and device-tree files of TI's Omap-l138 development kit will be customized to add the necessary support for SBC8018. 
3. The poky layer, meta-arm (https://git.yoctoproject.org/meta-arm/) and meta-ti( https://github.com/YoeDistro/meta-ti) layers will be 
customized to add the build system support for the solution.
4. The scripts / commands provided by Microsoft Azure will be studied and customized to enable the solution.



# Previously Discussed Content

Below are the list of **previously discussed** content, which will be used to build the solution: 

1. The knowledge gathered related to Yocto build system.
2. The scripting skills developed during the course will be helpful.
3. The overview provided to configure the Linux kernel will be used.  

# New Content

Below is the list of **new** contents, which will be used to build the solution: 
1. Add a custom board in Linux, UBOOT and Yocto build systems.
2. Add, configure and troubleshoot SATA drive interface while interfacing with an embedded controller.
3. Add, configure and troubleshoot Ethernet controller interface to enable networking support.
4. Explore Microsoft Azure Blob storage interface and configure the same so that the SBC8018 can communicate with Azure storage.  


# Shared Material

The board came with CD containing support for Linux Kernel 2.6. This will be used as a reference. In addition to this, I have added 
Kernel 5.6 support for this board. I will attempt to use Kernel 5.10 this time with a fallback plan of using Kernel 5.6. The support for
Kernel 5.6 was my original work, which I did as a hobby project. Various online resources will be used to learn how Azure Cloud 
connectivity can be enabled for an embedded controller. 

# Source Code Organization

1. Yocto Repository will be hosted at : https://github.com/cu-ecen-aeld/final-project-sujoyray-ucolorado. This will also contain
necessary script / code to support the Azure cloud connectivity. 

2. Custom Linux fork will be hosted at: https://github.com/sujoyray-ucolorado/final-project-assignment-sujoyray

3. Custom Uboot fork  will be hosted at: https://github.com/sujoyray-ucolorado/final-project-assignment-uboot-sujoyray


## Team project members:

While group projects are beneficial and highly encouraged, I have decided to complete the final project without any partner. 
This decision has several advantages for distance students, like me. Firstly, it allows me to work at my own pace and schedule without 
having to coordinate with other group members. This can be especially helpful as I have a full-time job and other family commitments. 
Secondly, sharing the hardware with other fellow students can be challenging as I am using a different hardware than what is listed 
as supported / recommended hardware for the course.


# Schedule Page

The schedule page can be found [here](https://github.com/users/sujoyray-ucolorado/projects/1/views/1)

# Student Video Demos
Please follow the link for final project demo: https://github.com/cu-ecen-aeld/final-project-sujoyray-ucolorado/wiki/SujoyRay-Final-Project-Video

