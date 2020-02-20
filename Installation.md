Warning: This page is under construction.

To use SPLAT, you need to install three things: MFM, ULAM and SPLAT.<br>
* MFM is an engine that simulates your elements.<br>
* ULAM is a language that defines how your elements behave in MFM.<br>
* SPLAT is a user-friendly language that generates ULAM.

# Requirements
**You need to use Linux.**<br>
If you are using Windows, you can run Linux on a virtual machine.<br>
_TODO: Tutorial on installing and running Linux virtual machine._

**In this tutorial, you will use Git, Make, G++ and CPANMinus.**<br>
You can install them with this command:<br>
`sudo apt install git make g++ cpanminus`

**You need certain libraries.**<br>
You can install them with this command:<br>
`sudo apt install libsdl-image1.2-dev libsdl-ttf2.0-dev libcrypt-openssl-rsa-perl libcapture-tiny-perl`

**You also need certain Perl modules.**<br>
You can install them with this command:<br>
`sudo cpanm ###File::ShareDir::Install### File::ShareDir`

# Preparation
You need to keep all your installations together in one folder.<br>
So choose a folder, or make a new one.

# MFM
Open the terminal in your installations folder.<br>
Clone MFM from Github:<br>
`git clone https://github.com/DaveAckley/MFM.git`

Go into the MFM folder and use this command:<br>
`make`

# ULAM
Open the terminal in your installations folder.<br>
Clone ULAM from Github:<br>
`git clone https://github.com/DaveAckley/ULAM.git`

Go into the ULAM folder and use this command:<br>
`make`

# SPLAT
Open the terminal in your installations folder.<br>
Clone SPLAT from Github:<br>
`git clone https://github.com/DaveAckley/SPLAT.git`

Go into the SPLAT folder and enter these commands:<br>
`perl Makefile.PL`<br>
`###make###`<br>
`###make test###`<br>
`sudo make install`

# Getting Started
Open the terminal in your installations folder.<br>
Enter the following commands to generate a key:<br>
`` ./MFM/bin/mfzmake keygen `whoami` ``<br>
`` ./MFM/bin/mfzmake default `whoami` ``

To test out SPLAT, navigate into one of its demo folders, such as `SPLAT/demos/FB`.<br>
Then, use this command to compile and run the demo:<br>
`make`

If you have any issues, please feel free to ask for help on the [T2Tile Gitter](https://gitter.im/t2tile/).<br>