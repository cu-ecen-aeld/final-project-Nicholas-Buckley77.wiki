# Overview
The project will be a remote 3D printing server project with monitoring and timelapse capabilities! 
The overall goal of this project is to have a remotely controllable raspberry pi 4 yocto server that me and my partner can control remotely, via our phones or other another PC, to start stop and monitor prints on my neptune 3 Max 3d printer! If I had to list my goals explicitly they would be the following...
Be able to connect to and recognize my printer in a yocto based linux distro of my creation.
Be able to remotely connect to my raspberry pi 4 to access my connected printer.
Be able to remotely start and stop the printer remotely.
Be able to specify remote printing files and settings per print.
Be able to queue multiple prints consecutively.
Be able to monitor printing status via camera.
Save printing time-lapses and store them locally.
I want to to this project as I haven't been able to enjoy my 3d printing hobby for a bit because of the setup and accessibility of my printer being too much of a time sink lately. So if I am able to make it remotely accessibly, easy to remotely load printing files and start them, me and my partner can get back into it!

<img width="922" alt="image" src="https://github.com/cu-ecen-aeld/final-project-Nicholas-Buckley77/assets/123255997/aa0955ce-86e4-40bf-991d-c5f31032d36b">


# Target Build System
Yocto

# Hardware Platform
Raspberry pi 4b
There are multiple base yocto distributions to start with including the classes own supported raspberry pi yocto distribution https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms . I understand there may be changes required since it looks like the platform was built for the pi3, but between the classes version and tutorials online like https://kickstartembedded.com/2021/12/22/yocto-part-4-building-a-basic-image-for-raspberry-pi/ I should be able to get an image up and running fairly quickly. As for connect to my printer, I play on connecting via USB hopefully leveraging the applications and packages used with distributions like octopi https://octoprint.org/ . Connecting remotely should be the easy part leveraging something like gstream and dropbear for streaming and access. Finally if I have time I will use blue tooth drivers to add controls remotely controllable plugs to power on and of the printer. 


(I have all of the hardware I think I will need)

# Open Source Projects Used
I plan to use or replicated the open source yocto pi distros I find and the packages within such as the classes own https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi . 
https://github.com/OctoPrint/OctoPrint will likely give me much of my functionality out of the box, and I will need to customize it with yocto.

# Previously Discussed Content
For my print queue system I will possibly incorporate a circular buffer of calls to print! 

# New Content
Planned new content coverage...
* Custom dbus services to handle printing queue
* Custom services to handle power remote power control
* Interfacing with other hardware over USB
* Enabling interfacing with devices over web interfaces / servers
* Bluetooth based wireless communication API's

# Shared Material
N/A

# Source Code Organization

Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-Nicholas-Buckley77

ApplicationX code will be hosted in in a repository at https://github.com/Nicholas-Buckley77/OctoPrint

We request X additional repositories for application Y and Z.

# Schedule Page
TBD: Include link to shared schedule wiki page below.