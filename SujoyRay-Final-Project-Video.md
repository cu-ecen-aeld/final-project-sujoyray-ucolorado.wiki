# Overview
Welcome to the ARM-Azure Cloud Storage Gateway project demo. This project aims to develop an embedded storage controller that will enable users to store and access their data from anywhere via the internet. The project uses the EMBEST SBC8018 fitted with TI AM1808 as the core of the storage controller. It communicates with a SATA drive to store user data and with Microsoft Azure Blob Storage to synchronize the data over the cloud.

The project uses the Yocto-based build system to program the TI AM1808 and supports Linux 5.10 and Uboot. The project also implements various security measures such as encryption, role-based access control, and Shared Access Signatures tokens to ensure the safety of user data.

In this demo, we will showcase the cloud connectivity using an embedded storage controller. You will see how users can access their data stored in the SATA drive from anywhere via the internet, and how the data is securely synchronized with Azure Blob Storage. We hope you enjoy the demo and see the potential of this project in enabling secure and convenient data storage and access.

# Video outline