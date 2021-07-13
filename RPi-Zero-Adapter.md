# Display
## Basic infos
fbtft_device and flexfb are gone in Kernel 5.4 and newer therefor we need to use dtoverlays.
Luckily the necessary dts file comes already with the kernel. If you want to have a closer look
here is the needed  [dts-file](https://github.com/raspberrypi/linux/blob/rpi-5.10.y/arch/arm/boot/dts/overlays/pitft22-overlay.dts) 


## Setup
**Enable SPI and I2C via raspi-config**

### Uncomment & modify following parameters in /boot/config.txt like this:
```
framebuffer_width=320
framebuffer_height=240

hdmi_group=2
hdmi_mode=87
hdmi_cvt=320 240 60 1 0 0 0

dtparam=i2c_arm=on
dtparam=spi=on
 ```
### Add this to the end of /boot/config.txt :
 ```
dtoverlay=pitft22
dtparam=rotate=270
dtparam=speed=48000000
dtparam=xohms=100
dtparam=debug=4
gpu_mem=64
 ```
### For better readability you can change the font:
add `fbcon=font:VGA8x8` at the end of the line in /boot/cmdline.txt
***
# Keyboard
**Work in Progress**
## Hardware:
The Keyboard is connected to a SAMD20 Co-Processor which is wired via I2C to the Pi.
For detailed information have a look at [BBQ10](https://github.com/solderparty/bbq10kbd_i2c_sw)
The Q10 Keyboard is wired to following Pins on the RPi:
```
Pi          -   Module
3V3         -   3V3
GND         -   GND
GPIO2/SDA1  -   SDA
GPIO3/SCL1  -   SCL
GPIO 4      -   INT

I2C Adress: 0x1F
```
## Kernel-Driver:
Arturo182 created a [Kernel-Driver](https://github.com/arturo182/bbq10pmod_module) for the standalone Q10 board. It's for an old Kernel and needs to be adapted for the Keyboard_Featherwing. 
Be aware that the GPIOS are wired differently than for the Keyboard_Featherwing and the in *.dts file needs to be adapted to work with the current Kernel.





***
# TODO:
- [ ] **Touch**
- [ ] **Keyboard**
   *  **Joystick**
   *  **GPIO Expander**
- [ ]  **NeoPixel**
- [ ]  **ALS-Sensor**
- [ ]  **microSD**
