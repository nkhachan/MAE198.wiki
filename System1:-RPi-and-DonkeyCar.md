## Electronic Components
In order to set up this system to allow the RC car to move autonomously, the following electronics are used:

-Raspberry pi<br />
-SainSmart Wide Angle Fish-Eye Camera Lenses<br />
-USB step down power connector<br />
-emyLo Relay with remote control<br />
-Adafrit 16-channel PMW board<br /> 
-LED to indicate state of relay/connection of Rpi to PWM board (Red for active and Blue for inactive)<br />
-Turnigy 3000mAh LiPo battery<br />
-MicroUSB-USB cable<br />

## Setting up the Raspberry Pi
### Flashing the DonkeyCar OS onto the Raspberry Pi
Download the following [DonkeyCar Image](https://www.dropbox.com/s/wiudnm2dcsvoquu/donkey_v22.img.zip?dl=0) onto your computer. Unzip it and flash it onto a SD card using Etcher, or WinDisk Imager.

### Connect your Raspberry Pi to a Network 
To give the RPi access to the network, you must include a file which will have the network information and password. In order to do this create a text file called “wpa_supplicant.conf” and put it in the SD Card. 

<pre>
<kbd>
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev<br />
update_config=1<br />
country=US<br />


network={<br />
    ssid="UCSDRoboCar2.4GHz"<br />
    key_mgmt=WPA-PSK<br />
    psk="UCSDrobocars2017"<br />
    priority=60<br />
    id_str="ucsdrobocarsfield"<br />
}<br />

network={<br />
    ssid="UCSDRoboCar2.4GHz_lab"<br />
    key_mgmt=WPA-PSK<br />
    psk="UCSDrobocars2017"<br />
    priority=50<br />
    id_str="ucsdrobocarlab"<br />

}<br />
</pre>

On first boot, this file will be moved to /etc/wpa_supplicant/wpa_supplicant.conf where it may be edited later.

## Wiring together the Components
The diagram for connecting all the components is below:
[[https://github.com/nkhachan/MAE198/blob/master/System1:%20RPi%20and%20DonkeyCar/System%201%20Wiring%20Diagram-1.jpg|alt=System 1 Wiring Diagram]]

## Train your car for the first time!
### SSH into the RPi
In order to ssh from Linux, make sure you have installed ssh (using sudo raspi-config). Connect to the network that the rpi is on, i.e. UCSDRoboCar2.4GHz_lab or UCSDRoboCar2.4GHz.

<pre>
<kbd>
ssh pi@pi_name
</pre>

Note: In MAE 198 name is likely "pi@ucsdrobocarrpi03.local"

When you get connected to the rpi, you will likely see a folder titled d2. This folder contains most of the functionality that will need to be tampered with. 

### Configure the RPi

### Train a model 


### Test the model
