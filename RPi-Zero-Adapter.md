# Display
## Basic infos
fbtft_device and flexfb are gone in Kernel 5.4 and newer therefor we need to use dtoverlays.
Luckily the necessary dts file comes already with the kernel. If you want to have a closer look
here is the needed  [dts-file](https://github.com/raspberrypi/linux/blob/rpi-5.10.y/arch/arm/boot/dts/overlays/pitft22-overlay.dts) 


## Setup
**Enable SPI and I2C via raspi-config**

### Uncomment & modify following parameters in /boot/config.txt like this:

framebuffer_width=320\
framebuffer_height=240

hdmi_group=2\
hdmi_mode=87\
hdmi_cvt=320 240 60 1 0 0 0

dtparam=i2c_arm=on\
dtparam=spi=on

### Add this to the end of /boot/config.txt :

dtoverlay=pitft22\
dtparam=rotate=270\
dtparam=speed=48000000\
dtparam=xohms=100\
dtparam=debug=4\
gpu_mem=64

### For better readability you can change the font:
add `fbcon=font:VGA8x8` at the end of the line in /boot/cmdline.txt

# TODO:
*  **Touch**
*  **Keyboard**
   *  **Joystick**
   *  **GPIO Expander**
*  **NeoPixel**
*  **ALS-Sensor**
*  **microSD**



