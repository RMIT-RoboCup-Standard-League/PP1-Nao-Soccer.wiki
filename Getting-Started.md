
***
Setting up in a Virtual Machine
Minimum Host System Requirements
CPU: 2.6Ghz Dual Core
RAM: 4GB
Host Operating System **
Hard Drive: 35GB spare disk space
Native VT-x support: Untested without VT-x
Recommended Host System Requirements
CPU: 2.6Ghz Quad Core with SMT or equivalent
RAM: 8GB
Host Operating System ** MacOS X
Hard Drive: 50GB spare disk space
Native VT-x support: Turned on
** This document has been designed with the specified operating system running on the host. It may work for other operating systems but it is untested.

All commands need to be run in a 64 bit Ubuntu virtual machine, if you create a new virtual machine image and clone rUNSWift from Github repository, please follow Section 1 “Install rUNSWift & Simspark & Roboviz”. If you already downloaded nao_soccer.vdi (the password for sudo su is naosoccer18) from Google Drive, please follow step 9 to 12  in Section 1 to add a SSH key in Github and proceed from Section 2 “Run the Simulation”. NOTICE: The OS that currently works without any problems or further changes is Ubuntu 14.04.2 LTS 64-bit (the long-term release one). Don’t upgrade to 14.04.3 or higher version of Ubuntu.

1 Install rUNSWift & Simspark & Roboviz
Download Oracle VM Virtualbox Manager for macOS or other operating systems in the following link: http://download.virtualbox.org 
Download Ubuntu 14.04.2 LTS 64-bit (the long-term release one).
Click on New in virtual box, set up the operating system as following, then click on continue:
 
In the next page, choose memory size, click on continue (Recommend 3 GB memory):

In the hard disk selection page, choose the following one:

And choose VDI (VirtualBox Disk Image) -> Fixed size -> Choose hard disk size (recommend 30GB hard disk) and click on create.
Choose the iso Ubuntu 14.04.2 LTS 64-bit you just downloaded and click on start, follow the instructions to install Ubuntu. NOTICE: the username of this virtual machine image must be “ubuntu”.


OPTIONAL: Click on Devices -> Insert Guest Additions CD image in ubuntu can improve frame rates and performance depending on your machine.
Install git and gitk by following command:
sudo apt-get install git gitk qt4-dev-tools
Generate a new ssh key by the following command:
ssh-keygen -t rsa
Please leave the filename and passphrase empty by press ENTER. 
Open the key by following command and copy the string in the key you just created:
gedit ~/.ssh/id_rsa.pub
In the Github key management page, choose “New SSH Key” and paste the string in Key text area, then click on Add SSH Key.
Set up your git settings to correspond to your GitHub account:
git config --global user.name "Firstname Lastname"
git config --global user.email “your_email@youremail.com”
Install dependencies including CMake 2.8.12.2:
sudo apt-get install cmake zlib1g-dev libglib2.0-dev
# Extra libraries for 64 bit.
sudo apt-get install libc6-i386 lib32z1-dev libstdc++6:i386 libbz2-1.0:i386 libfreetype6:i386 libglib2.0-0:i386 libsm6:i386 libxrandr2:i386 libfontconfig1:i386
Retrieve our repository and run the build, close all shells when the build is completed:
git clone git@github.com:RMIT-RoboCup-Standard-League/PP1-Nao-Soccer.git rUNSWift
cd rUSNWift
bin/build_setup.sh
Please view the message after build, if the build process terminated and showed file exists error, run the last command again.
Install RoboViz simulation monitor and close all shells after the installation is completed:
bin/sim_setup.sh
Install Simspark simulation server:
sudo add-apt-repository universe
sudo add-apt-repository multiverse	
sudo apt-add-repository ppa:gnurubuntu/rubuntu
sudo apt-get update
sudo apt-get install rcssserver3d
Build a new instance for simulation purpose only, do not run the build on a NAO:
sim_build
If all setup steps have been completed, you can start a new simulated instance following section 2 “Run the Simulation”, if any error occurs, please go to section 3 “Debug”.

2 Run the Simulation
Open a new terminal and initiate the simulation server:
rcssserver3d
Open a new terminal and initiate the internal monitor:
roboviz.sh
Open a new terminal and start a new simulated instance (ensure the state in Roboviz monitor is set to BeforeKickOff by press O):
sudo rUNSWift/build-release/robot/runswift [-n num] [-T team]
where num is the player number and team is the team number. e.g. rUNSWift/build-release/robot/runswift -n 1 -T 18
Change access permissions for the rUNSWift log folder. NOTICE: This folder will only be created when you have already run rcssserver3d, roboviz.sh and runswift:
sudo chmod 777 -R /var/volatile/runswift
The 'sim_run' command can initiate multiple simswift instances on a specified team, however it redirects simswift output to /dev/null, so no robot output will be seen in console (to see rUNSWift output messages, use ‘runswift’ command for a single instance):
sim_run [team] [number of robots]
e.g. sim_run 18 5
You should be able to find the simulated robots in Roboviz after all steps, and a game controller need to be initiated by the command:
gamecontroller
To remove all simulated instances in Roboviz or Simspark monitor you can use the following command:
sudo rUNSWift/bin/sim_kill