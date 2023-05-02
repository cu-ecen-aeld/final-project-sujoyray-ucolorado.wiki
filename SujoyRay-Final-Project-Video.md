# Overview
Welcome to the ARM-Azure Cloud Storage Gateway project demo. This project aims to develop an embedded storage controller that will enable users to store and access their data from anywhere via the internet. The project uses the EMBEST SBC8018 fitted with TI AM1808 as the core of the storage controller. It communicates with a SATA drive to store user data and with Microsoft Azure Blob Storage to synchronize the data over the cloud.

The project uses the Yocto-based build system to program the TI AM1808 and supports Linux 5.10 and Uboot. The project also implements various security measures such as encryption, role-based access control, and Shared Access Signatures tokens to ensure the safety of user data.

In this demo, I will showcase the cloud connectivity using an embedded storage controller. You will see how users can access their data stored in the SATA drive from anywhere via the internet, and how the data is securely synchronized with Azure Blob Storage. We hope you enjoy the demo and see the potential of this project in enabling secure and convenient data storage and access.

In the page, I have added a short demo video. For a detailed video, please follow the link: https://user-images.githubusercontent.com/111943882/235355265-93f321fa-97fc-4f9b-8c9d-72c79401cb62.mp4

# Video outline
The video will talk about 
1) Source code organization
2) How to download and build the code
3) How the various binaries are programmed into the board.
4) End to end implementation.

## Challenges faced
1) It was not clear what are all meta layers are needed for the project.
2) Ethernet was not functional. UBOOT could not be fixed. For Kernel the main issue was device tree was not appended in uImage. As a result PHY was not getting detected. Fixed the issue by modifying Yocto script.
3) Interfacing with Azure was a big challenge due to lack of prior experience. Industry standard tool such as azcopy, Azure CLI could not be added into the build because of platform limitation. 

## Lesson learnt
1) This is the first time I have created an Yocto build from scratch. So, this has been a good learning experience.
2) Interfacing an embedded controller with Azure cloud was also a great experience.

# Project demo video

https://user-images.githubusercontent.com/111943882/235607295-f6f895a5-0562-49c6-9440-ac6cd491e560.mp4

