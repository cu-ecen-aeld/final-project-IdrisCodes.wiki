TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview
The project aims to create a wirelessly operated door unlocker in case someone forgets their keys
inside but have their smartphone on them.

While not a commercial product, the system must provide some amount of security.
A Root certificate will be used to sign both server (RPI3) and client(Phone).
The server will check the certificate chain to ensure that the device is who they claim to be, and that
they are authorized to access the door.


The lock is a Cisa (TM) rim lock. To unlock, it needs 12VAC, which is provided by the power supply.
The power supply is not too intricate, basically a transformer connected to mains, with a flywheel diode on
the secondary side.

The relay controls the transformer connection to mains.

![System overview](https://i.ibb.co/vY9Z1vD/Screenshot-from-2024-03-30-12-04-32.png)
***


# Target Build System
Yocto

# Hardware Platform
The code will run on my own Raspberry Pi 3.

# Open Source Projects Used
I will be using Qt framework.
OpenSSL will be used to generate the certificates/keys, and is a dependency of Qt networking framework.
I also rely on libgpiod to control GPIO output from userspace.

# Previously Discussed Content
Currently, I do not intend to use previously discussed content.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

The project will rely on encryption to provide security, as discussed in the last course's videos. The application will use TLS enabled sockets. Both device and server will have certificates signed by a certificate authority (me) and will verify each others certificate chains, in order for them to trust the other party.

I will also need to set up Qt 6 cross-compilation for the Raspberry Pi. [As discussed here](https://wiki.qt.io/Cross-Compile_Qt_6_for_Raspberry_Pi)

Then there is mobile app development. Since I am familiar with C++ and Qt, I chose to develop my simple application in Qt, for my Android device. The app should be easily ported to iOS without a change, thanks to Qt being cross-platform.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
* Secure server application (DoorUnlocker) code [here](https://github.com/cu-ecen-aeld/final-project-IdrisCodes)
* Mobile app code will be hosted [here](https://github.com/IdrisCodes/aeld-final-project-mobile-app)
* Yocto project for the image [here](https://github.com/IdrisCodes/aeld-final-project-yocto)

## Team project members:
IdrisCodes: One man team.


# Schedule Page
[Schedule page](https://github.com/users/IdrisCodes/projects/1)