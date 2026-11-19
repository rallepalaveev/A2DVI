# A2DVI - Apple II Digital Video

This is a project for a digital DVI/HDMI Apple II video card.
It directly produces a digital video stream from Apple II's memory content.
The signal is output via an HDMI connector, connecting the Apple II to modern displays with HDMI (or DVI) inputs.
No more analog signal conversion required.

The project is a collaboration with Thorsten Brehm. His related firmware project is here: https://github.com/ThorstenBr/A2DVI-Firmware

For the DVI output to be active, the new firmware developed by Thorsten should be used.

Some early cards also has an alternative analog VGA connector.
For the VGA output to be active, the [VGA firmware](https://github.com/markadev/AppleII-VGA) developed by Mark Aikens should be used.

The early cards can produce either an analog VGA or a digital HDMI signal, but not both simultaneously.
To switch between modes, a firmware update is required and opening/closing connections.

As of v2.0 VGA function is not supported - the card is DVI only.

V2.2 has an onboard driver to invoke the configuation utility by PR#N, where N is the slot number.

V2.3 is a TH version with 74HC245 and requires a DVI break-out board.

V2.4 is a TH version with 74HC244 and requires a DVI break-out board.

## Procedure to activate DVI mode
* v1.2:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico;
  remove U6 and disconnect pins 11, 12 and 13 of U5.
* v1.5:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico;
  open all 9 DIP switches.
* v1.6:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico;
  desloder the 8 soldering pads at GPIOs 14-21.
* v1.7:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico;
  desloder the 8 soldering pads at GPIOs 14-21; remove VGA sub-board and ribbon cable.
* v2.0:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico.
* v2.2:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico.
* v2.3:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico.
* v2.4:
  program [A2DVI-Firmware](https://github.com/ThorstenBr/A2DVI-Firmware) to RPI Pico.
* v5.x:
  program [A2DVI V5-Firmware](https://github.com/FarLeftLane/A2DVI-V5-Firmware) - v5.x are HDMI only and support the IIgs.
    
## Procedure to activate VGA mode
* v1.2:
  program [VGA firmware](https://github.com/markadev/AppleII-VGA) to RPI Pico;
  replace U5 and U6.
* v1.5:
  program [VGA firmware](https://github.com/markadev/AppleII-VGA) to RPI Pico;
  close all 9 DIP switches.
* v1.6:
  program [VGA firmware](https://github.com/markadev/AppleII-VGA) to RPI Pico;
  sloder the 8 soldering pads at GPIOs 14-21.
* v1.7:
  program [VGA firmware](https://github.com/markadev/AppleII-VGA) to RPI Pico;
  sloder the 8 soldering pads at GPIOs 14-21; connect VGA sub-board to main board by the ribbon cable.
* v2.0:
  N.A. - v2.0 is HDMI only.
* v2.2:
  N.A. - v2.2 is HDMI only.
* v2.3:
  N.A. - v2.3 is HDMI only.
* v2.4:
  N.A. - v2.4 is HDMI only.
* v4.4:
  N.A. - v4.4 is HDMI only.
* v4.6:
  N.A. - v4.6 is HDMI only.
* v5.x:
  N.A. - v5.x are HDMI only.

Note: In version 2.4 I experimented with replacing the 8x 270-ohms resistors on the DVI lines by 100pF capacitors to achieve better separation form potential 3.3V DC leak from the screen; while this worked, some screens are more prone to noise and results may still be better with the 270-ohms resistors.

Note2: Version 4.4 is bidirectional and can work as a variety of functionalities. Firmware is closed source so far. V4.6 has some optimizations.

Note3: Versions 5.x are based on CPB with RP2354B and are 5V tolerant and has 48 GPIOs available. This eliminates the need
for level shifting and multiplexing. This version had DVI function and can support RTC via a dedicated connector.

## Dual-Language Support
The pin on the v1.5 and later boards is for AltChr connection, supported by A2DVI firmware for switching between alternative character sets on non-US versions of Apple II ("Euro-machines").

![A2DVI PCB](v1.6/A2DVI.v1.6.jpg)
![A2DVI PCB](v1.7/A2DVI.v1.7.jpg)
![A2DVI PCB](v2.0/A2DVI.v2.0.jpg)
![A2DVI PCB](v2.0/A2DVI.v2.2.jpg)
![A2DVI PCB](v2.3/A2DVI.v2.3-2.jpg)
![A2DVI PCB](v2.4/A2DVI.v2.4.jpg)
![A2DVI PCB](v4.4/A2DVI.v4.4.jpg)
![A2DVI PCB](v4.6/A2DVI.v4.6.png)
![A2DVI PCB](v5.x/A2DVI.v5.1.jpeg)

# Hardware
* Based on the PICO controller board.
* Provides a DVI video stream via an HDMI connector.
* Low power/heat dissipation: less than 70mA@5V = 0.35W in operation.
* Uses 4x 74LV245 bus transceivers for 5V/3.3V signal conversion of the Apple II bus.
* Separate ALTCHR input pin for dual-language support: pin needs to be wired separately to the "language switch" of Euro-Apple IIs (optional).
* Versions 5.x do not need level shifters.

# Thanks
This is a project based on:

* the AppleII-VGA project by Mark Aikens - https://github.com/markadev/AppleII-VGA

* the PicoDVI project by Luke Wren - https://github.com/Wren6991/PicoDVI

* Thorsten Brehm for firmware development and board design considerations - https://github.com/ThorstenBr/A2DVI-Firmware

* Oliver Schmidt on original idea discussions and design considerations

* Mike Neil for adapting the firmware for v5.x. - https://github.com/FarLeftLane/A2DVI-V5-Firmware

# License
Board design by Ralle Palaveev (c) 2026.

All rights reserved.

Redistribution and use in source, binary, and manufactured forms, with or without
modification, are permitted provided that the following conditions are met:
1. Redistributions of source code and design files must retain the above copyright
   notice, this list of conditions and the following disclaimer.
2. Redistributions in binary or manufactured form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.
3. All advertising materials mentioning features or use of this software
   or hardware must display the following acknowledgement:
   This product includes software or hardware developed by Ralle Palaveev.
4. Neither the name of Ralle Palaveev nor the
   names of its contributors may be used to endorse or promote products
   derived from this software or hardware without specific prior written permission.

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
