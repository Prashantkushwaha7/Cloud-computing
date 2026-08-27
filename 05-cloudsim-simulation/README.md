# Experiment 5 — Simulate Cloud Scenario using CloudSim

## AIM
Simulate a cloud scenario using CloudSim and run a scheduling algorithm that is not present in CloudSim.

## OBJECTIVE
Set up the CloudSim framework in an Eclipse IDE to model and simulate cloud computing infrastructure and services, and execute a sample cloud simulation program.

## REQUIREMENTS
- **IDE:** Eclipse for Java Developers
- **Framework:** CloudSim 3.0.3
- **Library:** Apache Commons Math 3.6.1
- **Language:** Java

## THEORY
CloudSim is an extensible simulation toolkit that enables modeling and simulation of cloud computing systems and application provisioning environments. It supports modeling of cloud system components such as data centers, virtual machines (VMs), and resource provisioning policies.

## ALGORITHM
1. Start.
2. Download Eclipse IDE for Windows 64-bit and extract it.
3. Download the CloudSim 3.0.3 source code and extract it.
4. Download the Apache Commons Math 3.6.1 library binaries.
5. Open Eclipse and create a new Java Project.
6. Configure the project path to the extracted CloudSim directory.
7. Add the Apache Commons Math `.jar` file to the project's external libraries.
8. Wait for the Eclipse workspace to build the CloudSim project.
9. Navigate to the `examples` folder and open `CloudsimExample1.java`.
10. Execute the program and verify the simulation results in the console.
11. Stop.

## PROCEDURE

1. Download Eclipse for Windows 64-bit to your local machine from `https://www.eclipse.org/downloads/`.
2. Download CloudSim 3.0.3 from its GitHub repository (`https://github.com/Cloudslab/cloudsim/releases/tag/cloudsim-3.0.3`).
3. Download `commons-math3-3.6.1` from the Apache website.
4. Extract CloudSim and Apache Commons Math.
5. Open `Eclipse.exe`.
6. Navigate the menu: **File -> New -> Project**, to open the new project wizard.
7. Find & select the **Java Project** option, then click **Next**.
8. Set the **Project Name** to `CloudSim`.
9. Unselect the 'Use default location' option, click on **Browse** to open the path where you unzipped the CloudSim project, and click **Next**.
10. Open the **Libraries** tab, click on **Add External JARs**, navigate to the extracted Apache Commons Math binaries, and select `commons-math3-3.6.1.jar`.
11. Click on **Finish**.
12. In the **Project Explorer**, navigate to the `examples` folder, expand the package `org.cloudbus.cloudsim.examples`, and double-click to open `CloudsimExample1.java`.
13. Navigate to the Eclipse menu **Run -> Run** or press `Ctrl + F11` to execute the program.
14. Observe the successful execution output in the console window of the Eclipse IDE.

## RESULT
Thus the cloudsim is simulated using the Eclipse Environment successfully.
