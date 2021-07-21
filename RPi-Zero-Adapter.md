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

If you have done everything correctly, instead of a white screen all the time, after the boot has finished loading the kernel you should see a black screen on the TfT. This is good news and means the RasPi is communicating with the TfT over the SPI interface. Also you may see a boot loading screen on the TfT itself.

### Mirror HDMI to SPI

Now we need to install cmake to compile fbcp and fbcp to allow HDMI mirroring to the SPI interface.

So: `sudo apt-get install cmake`

Once that is done: 
```sudo git clone https://github.com/tasanakorn/rpi-fbcp.git
mkdir build
cd build
cmake /home/pi/rpi-fbcp (or wherever you downloaded the rpi-fbcp file to)
make
sudo install fbcp /usr/local/bin/fbcp
```
Once that is done if you type "fbcp &" the TfT should mirror your desktop.

To make it run on boot modify the rc.local file by: sudo nano /etc/rc.local. You can delete the unnecessary "if" command and add "fbcp &" in place. Leave the exit 0 at the bottom.

After all the steps have been completed your TfT display should be up and running and automatically start after boot. You can change the display sizes in /boot/config.txt or uncomment the overscan if you have black borders.

### Optional if Raspbian-Light:
sudo apt-get install --no-install-recommends xserver-xorg


***
# Keyboard 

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
Follow my Fork to install the Keyboard-Driver:
[Setup](https://github.com/chris0z/bbq10pmod_module)


### Control Brightness:
You can set the Brightness with sysfs like this (0 = off and 255 = Max brightness):
`sudo bash -c "echo 255 >  /sys/class/backlight/bbq10pmod/brightness"`

### Map Shift & Alt
[Map scancodes to keycodes](https://wiki.archlinux.org/title/Map_scancodes_to_keycodes)

```sudo nano /etc/udev/hwdb.d/90-bbq10.hwdb ```

with content:
```
evdev:input:b0018v0001p0001e0001*
 KEYBOARD_KEY_1a=leftalt             #alt
 KEYBOARD_KEY_1b=leftshift           #lshift
 KEYBOARD_KEY_1c=rightshift          #rshift
 KEYBOARD_KEY_1d=rightalt            #sym
#Extra-Buttons left to right
 KEYBOARD_KEY_06=tab
 KEYBOARD_KEY_11=lwin
 KEYBOARD_KEY_07=www
 KEYBOARD_KEY_12=f23
```

```sudo systemd-hwdb update ```

and reload udev

```sudo udevadm trigger```

The Keys should work now. We have to edit:/

```sudo nano /usr/lib/systemd/system/systemd-hwdb-update.service```
and uncommend the line like:

```#ConditionNeedsUpdate=/etc```

reboot with
```sudo reboot```

***
# NeoPixel:
 Connected to `GPIO18`

 There is also a Kernel-Driver for it by [bcoppins](https://github.com/bcoppens/pwm-bcm2708)

 **Not tested yet**
***
# ALS-Sensor
 The Pi-Zero Adapter has an ADS1115IDGS Chip  to convert the Analog Input Values for the Pi. The chip is connected via I2C. There is a [Kernel-Driver](https://www.kernel.org/doc/Documentation/devicetree/bindings/hwmon/ads1015.txt) for the ADS1015 which should also work for the ADS1115.
 
**Not tested yet**
***

# TODO:
- [ ] **Touch**
- [ ] **Keyboard**
   *  **Joystick**
   *  **GPIO Expander**
- [ ]  **NeoPixel**
- [ ]  **ALS-Sensor**
- [ ]  **microSD**
