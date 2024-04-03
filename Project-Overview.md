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
Verdict is still out but I'm leaning more towards buildroot.

# Hardware Platform
The code will run on my own Raspberry Pi 3.

# Open Source Projects Used
So far I don't know what I will be using but the Qt framework.
OpenSSL will be used to generate the certificates/keys, and is a dependency of Qt networking framework.

# Previously Discussed Content
Currently, I do not intend to use previously discussed content.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]


## Team project members:
IdrisCodes: One man team.


# Schedule Page
TBD: Include link to shared schedule wiki page below.