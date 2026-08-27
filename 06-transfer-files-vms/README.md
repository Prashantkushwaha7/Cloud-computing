# Experiment 6 — Transfer Files Between Virtual Machines

## AIM
Find a procedure to transfer the files from one virtual machine to another virtual machine.

## OBJECTIVE
Demonstrate various methods to share and transfer data between a host operating system and a virtualized guest operating system, and between virtual machines.

## REQUIREMENTS
- **Host OS:** Windows/Linux
- **Hypervisor:** Oracle VirtualBox
- **Guest OS:** Any VirtualBox supported OS
- **Add-ons:** VirtualBox Guest Additions, VirtualBox Extension Pack

## THEORY
In virtualized environments, isolated guest operating systems often need to exchange data with the host or other guests. Hypervisors provide specialized drivers (like Guest Additions) to facilitate seamless data transfer mechanisms such as shared clipboards, drag-and-drop, USB passthrough, and network shared folders.

## ALGORITHM
1. Start.
2. Determine the method of file transfer (Drag and Drop, USB, or Network Share).
3. **For Drag and Drop:** Enable the Bidirectional drag-and-drop feature in the VM settings.
4. **For USB Drive:** Install the VirtualBox Extension Pack, enable USB in settings, insert the USB drive, and mount it inside the guest OS.
5. **For Network Share:** Install VirtualBox Guest Additions inside the guest OS.
6. Open VM settings and create a Shared Folder, mapping a host directory to the guest.
7. Verify the file transfer by copying files using the chosen method.
8. Stop.

## PROCEDURE

There are three ways to transfer the files from one virtual machine to another virtual machine:
1. Copy and paste (Drag and Drop)
2. USB drive
3. Network share

### STEP 1: Copy And Paste Data In VirtualBox
If you're using VirtualBox, with your virtual machine running, select **Devices > Drag and Drop**. Here, you can choose from Host to Guest, Guest to Host, and Bidirectional. There's also the default option, Disabled. For the best results, use **Bidirectional**.

### STEP 2: Share Files From A USB Stick In VirtualBox
1. To be able to access USB devices from within VirtualBox, you'll need to enable USB access. For this, the **VirtualBox Extension Pack** is required from `www.virtualbox.org/wiki/Downloads`.
2. Insert the USB device you wish to use.
3. Open VirtualBox and click **File > Preferences**, then **Extensions** and click **+**. Browse to the downloaded Extension Pack, click Open, then Install.
4. You can then check to confirm USB is enabled in **Settings > USB**.

### STEP 3: Create A Share In VirtualBox
1. Ensure you have downloaded and installed **VirtualBox Guest Additions** via **Devices > Install Guest Additions** in the running VM.
2. Open **Devices > Shared Folders > Shared Folders Settings**.
3. Click the **+** icon, then in Folder Path click the arrow and select **Other**. Browse (the host OS) for the folder you're using as a share.
4. In the Add Share window, give the share a name.
5. Check **Auto-mount** and **Make permanent**, then click **OK**.

## RESULT
Thus the procedure to transfer the files from one virtual machine to another virtual machine is executed successfully.
