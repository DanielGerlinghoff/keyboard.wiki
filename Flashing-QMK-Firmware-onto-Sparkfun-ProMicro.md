There are many tutorials, which tell you how to flash the QMK firmware onto a Sparkfun ProMicro. The [official QMK tutorial](https://docs.qmk.fm/#/newbs_flashing?id=flash-your-keyboard-from-the-command-line) and their [documentation on flashing](https://docs.qmk.fm/#/flashing?id=caterina) are great starting points. Nevertheless, I've been running into problems along the way, causing the whole process to take much longer than I have hoped for. In this guide, I will explain the steps I took to finally get the firmware running and how I resolved the issues I faced along the way.

# The things you need
On the hardware side, you need the ProMicro and a Micro USB cable. I have used the original from Sparkfun, but there exist plenty of clones as well. Just take not that the behavior might differ from the original one.

The cable was the cause of my first frustration. The ProMicro was not detected by my PC. There wasn't even this sound you would typically hear when plugging in a USB device. Turns out, the majority of Micro USB cables I possess are charging cables and do not actually transfer data. Only after my fourth or so attempt the microcontroller (MCU) was finally detected. **Lesson learned:** Don't use just any random cable you can find and make sure it supports data transfer.

I flashed the firmware from a Windows 10 computer. There is no need to install additional drivers. Multiple utilities exist, which can write HEX files into the MCU memory. The most popular being [QMK Toolbox](https://github.com/qmk/qmk_toolbox) and [AVRDUDESS](https://github.com/ZakKemble/AVRDUDESS). As you will see below, they did not work me. I succeeded when compiling and flashing using the [QMK command line interface (CLI)](https://docs.qmk.fm/#/newbs_getting_started?id=set-up-your-environment).

# Reset to enter the bootloader
To make the MCU programmable and appear as a serial device at a COM port in your device manager, it needs to enter the bootloader. Following the official Sparkfun [Hookup Guide](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/all#ts-reset), this is done by connecting quickly (within 750 ms) the RST and GND pins twice. You are then given 8 seconds to flash the firmware.

The reset for Pro Micro clones might deviate. Try using this [alternative procedure](https://www.youtube.com/watch?v=GwqlT5Xy4Ng).

# Unsuccessful attempts
HEX files can be conveniently generated online, for example with [kbfirmware](https://kbfirmware.com/), where you can explicitly select the MCU in use (ATmega32U4 in our case). However, flashing with QMK Toolbox resulted in Windows not recognizing the device:

[[/images/Flashing-QMK-Firmware-onto-Sparkfun-ProMicro/windows_notification.png | USB device not recognised | width = 300px]]

In the device manager, the Pro Micro pops up with as "Unknown USB Device (Device Descriptor Request Failed)":

[[/images/Flashing-QMK-Firmware-onto-Sparkfun-ProMicro/device_manager.png | Unknown USB Device (Device Descriptor Request Failed) | width = 450px]]

And this is in spite of the HEX file being successfully written into the MCU. No error or warning during flashing occurred. In some situations, however, the device was not even able to be programmed. Then QMK Toolbox returned the errors below. In this case

```
> avrdude.exe: ser_drain(): read error: The I/O operation has been aborted because of either a thread exit or an application request.
> avrdude.exe: butterfly_recv(): programmer is not responding
> avrdude.exe: error: programmer did not respond to command: exit bootloader
```

# Solution
The Sparkfun Pro Micro comes in two versions: 5 V running at 16 MHz and 3.3 V running at 8 MHz. What version is used in indicated on the backside of the circuit board. QMK tools seem to assume that the 5 V version is in use, while I use 3.3 V.

In order to indicate the reduced clock frequency, a compilation of the firmware from source was required using the QMK CLI. Refer to the next section for more details. The source files for each keyboard/keymap include the ```rules.mk``` file. In order to set the correct clock frequency, add this line ([Reference](https://github.com/qmk/qmk_firmware/tree/master/keyboards/lets_split#notes-on-using-pro-micro-33v)):

```
F_CPU = 8000000
```

After flashing, the Pro Micro got finally recognized as a HID controller.

# Testing the firmware
Before soldering the whole keyboard matrix, I wanted to make sure that both the firmware and the [hand-wiring](https://docs.qmk.fm/#/hand_wire) works as intended. Therefore, I've set up a minimal test on the breadboard with three switches wired as a 2x2 matrix. The corresponding firmware files can be found in [/test/test2x2](https://github.com/DanielGerlinghoff/keyboard/tree/main/test/test2x2), where you can source ```test2x2.sh``` from within the QMK CLI.

Test by shorting row and col pin. Check out my electrical analysis for more information how the matrix scanning works