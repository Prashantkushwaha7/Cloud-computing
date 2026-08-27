# Experiment 1 — Install Virtual Workstation

## AIM
To install Virtualbox/VMware/ Equivalent open source cloud Workstation with different flavours of Linux or Windows OS on top of windows 8 and above.

## OBJECTIVE
Demonstrate the installation of a Type-2 hypervisor (Oracle VirtualBox) on a host operating system and subsequently create a Virtual Machine to run a guest operating system (Windows 98).

## REQUIREMENTS
- **Host OS:** Windows 10
- **Software:** Oracle VM VirtualBox 7.0.14 or equivalent
- **Guest OS Image:** Windows 98 SE ISO

## THEORY
A Virtual Machine (VM) is a software emulation of a computer system. Virtual machines are based on computer architectures and provide functionality of a physical computer. A hypervisor, such as VirtualBox, allows a host operating system to run multiple guest operating systems simultaneously, abstracting hardware resources.

## ALGORITHM
1. Start.
2. Download the VirtualBox installer for Windows hosts.
3. Run the installer and configure the installation features.
4. Launch the VirtualBox Manager.
5. Create a new Virtual Machine, specifying the OS type, version, and ISO image.
6. Allocate hardware resources (RAM, CPU, and Virtual Hard Disk).
7. Start the Virtual Machine and proceed with the Guest OS installation.
8. Verify the successful boot of the Guest OS.
9. Stop.

## PROCEDURE

1. Navigate to the VirtualBox website (`https://www.virtualbox.org/wiki/Downloads`).
2. Click on the **Windows hosts** link to download the setup file.
3. Open the downloaded `.exe` file.
4. Click **Next** on the Welcome window and choose the installation folder.
5. Select the features to install and click **Next**.
6. Click **Yes** to install the Oracle VirtualBox network interfaces.
7. Click **Install**. After completion, click **Finish** to open VirtualBox Manager.
8. Click **New** to create a virtual machine and fill the form:
   - **Name:** Windows 98SE
   - **Installation path:** Default
   - **ISO Image:** Select the downloaded Windows 98 SE ISO.
   - **Type:** Microsoft Windows
   - **Version:** Windows 98
9. Click **Next** and allocate resources:
   - **Base Memory:** 512 MB
   - **Processors:** 1 CPU
10. Click **Next** and allocate the hard disk space:
    - **Disk size:** 2.00 GB
11. Click **Finish**.
12. Select the virtual machine in the manager and click **Start**.
13. Follow the on-screen Windows 98 setup instructions to complete the OS installation.

## RESULT
Thus the VirtualBox installation on Windows 10 Host machine and installation of Windows 98 Guest Operating system are experimented successfully.
