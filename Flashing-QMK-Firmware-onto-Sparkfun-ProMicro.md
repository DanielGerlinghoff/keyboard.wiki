There are many tutorials, which tell you how to flash the QMK firmware onto a Sparkfun ProMicro. The [official QMK tutorial](https://docs.qmk.fm/#/newbs_flashing?id=flash-your-keyboard-from-the-command-line) and their [documentation on flashing](https://docs.qmk.fm/#/flashing?id=caterina) are great starting points. Nevertheless, I've been running into problems along the way, causing the whole process to take much longer than I have hoped for. In this guide, I will explain the steps I took to finally get the firmware running and how I resolved the issues I faced along the way.

# The things you need
On the hardware side, you need the ProMicro and a Micro USB cable. I have used the original from Sparkfun, but there exist plenty of clones as well. Just take not that the behavior (mainly the reset procedure) might differ from the original one.

The cable was the cause of my first frustration. The ProMicro was not detected by my PC. There wasn't even this sound you would typically hear when plugging in a USB device. Turns out, the majority of Micro USB cables i possess are charging cables and do not transfer actual data. Only after my fourth or so attempt the microcontroller was finally detected as a serial device. **Lesson learned:** Don't use any random cable you can find and make sure it supports data transfer.

I flashed the firmware from a Windows 10 computer. 

# Unsuccessful attempts
## Using QMK Toolbox

## Flashing from the command line

# Test the firmware
Before soldering the whole keyboard matrix, I wanted to make sure the keyboard works as intended 
Test by shorting row and col pin. Check out my electrical analysis for more information how the matrix scnanning worrks