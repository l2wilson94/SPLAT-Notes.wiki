Warning: This page is under construction.

To use SPLAT, you need to install three things: MFM, ULAM and SPLAT.<br>
* MFM is an engine that simulates your elements.<br>
* ULAM is a language that defines how your elements behave in MFM.<br>
* SPLAT is a user-friendly language that generates ULAM.

# Requirements
You need to use Linux.<br>
If you are using Windows, you can run Linux on a virtual machine.<br>
Here is a [guide on how to install Ubuntu as a virtual machine]().

In this tutorial, you will use Git, Make, G++ and CPANMinus.<br>
You can install them with this command:<br>
`sudo apt install git make g++ cpanminus`

You need certain libraries to be able to make MFM.<br>
Install them with this command:<br>
`sudo apt install libsdl-image1.2-dev libsdl-ttf2.0-dev`

You need a library to be able to open MFM projects.<br>
You can install it with this command:<br>
`sudo apt install libcrypt-openssl-rsa-perl`

You need a library to be able to use ULAM.<br>
You can install it with this command:<br>
`sudo apt install libcapture-tiny-perl`

You also need certain Perl modules to be able to make and use SPLAT.<br>
You can install it with this command:<br>
`sudo cpanm ###File::ShareDir::Install### File::ShareDir`

# Preparation
You need to keep all your installations together in one folder.<br>
So choose a folder, or make a new one.

# MFM
Open the terminal in your Projects folder.<br>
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

