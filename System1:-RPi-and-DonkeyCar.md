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
### Electronic Components
In order to set up this system to allow the RC car to move autonomously, the following electronics are used:

-Raspberry pi<br />
-SainSmart Wide Angle Fish-Eye Camera Lenses<br />
-USB step down power connector<br />
-emyLo Relay with remote control<br />
-Adafrit 16-channel PMW board<br /> 
-LED to indicate state of relay/connection of Rpi to PWM board (Red for active and Blue for inactive)<br />
-Turnigy 3000mAh LiPo battery<br />
-MicroUSB-USB cable<br />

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

### SetUp DonkeyCar on your Computer

Follow the instructions to install DonkeyCar on your respective OS from the donkeycar [documentation](http://docs.donkeycar.com/guide/install_software/). 
Remember to initialize a car into a file called "d2" with the following line:

<pre>
<kbd>
donkey createcar --path ~/d2
</pre>

Once again, this folder will contain much of the functionality necessary. 

### Configure your PlayStation Controller
In order to connect the PlayStation Controller via Bluetooth, first enter the following commands to install the correct programs:

<pre>
<kbd>
sudo apt-get install bluetooth libbluetooth3 libusb-dev
sudo systemctl enable bluetooth.service
sudo usermod -G bluetooth -a pi
</pre>

Next, connect the bluetooth plays tation controller to the RPi via USB port. Push the center logo button and type the following commands to pair it. 

<pre>
<kbd>
wget http://www.pabr.org/sixlinux/sixpair.c
gcc -o sixpair sixpair.c -lusb
sudo ./sixpair

bluetoothctl
agent on
devices
trust <MAC ADDRESS>
default-agent
quit
</pre>

Disconnect the PS3 controller from RPi. 

Test that the connection by checking if RPi has the PS3 controller listed under its devices:

<pre>
<kbd>
ls /dev/input/js0
</pre>

### Choose a Controller 
The car can be started with connection to either the PS3 Controller or using the Web Controller. This section explains how to choose one over the other 

**Using PS3 Controller**
Whenever you want to start driving your car with the joystick, you will need to run the following command 

<pre>
<kbd>
~/d2/manage.py drive --js
</pre>

The --js tag allows you to control the the throttle and angle with your PS3 controller. Whenever a command is sent, i.e. the throttle (right stick) or angle (left stick) is moved from equilibrium, a picture will be taken and the correlating angle and throttle will be recorded. This means that even if you have run the manage.py drive command and you aren't touching the PS3 controller, it will not be collecting data. 

**Using the Web Controller**
Whenever you want to use the Web Controller, which allows you to test different driving modes from your computer run the manage.py drive command without the --js tag. Before doing so, note the IP address using the following command
 
<pre> 
<kbd>
hostname -I
</pre>

Start the car with the following command 
<pre> 
<kbd>
~/d2/manage.py drive
</pre>

To access the web controller, open a web-browser and type in the address bar:
<pre> 
<kbd>
IP ADDRESS:8887
</pre>

The following is the interface for the web controller:
[[http://docs.donkeycar.com/assets/drive_UI.png|alt=web controller]]
As you can see you can switch between driving modes(explained below) and control the throttle with the pad on the right. 

## Train a Model
Now that donkeycar is installed on both the raspberry pi and your laptop you can get ready to train a model. 

Make sure that the electronics are connected to its LiPo battery and that your RC car is connected to its 2 batteries. The LED should be shining blue for disabled, if it is not, click on the relay remote to disable the car. 

**Driving Modes**
The car operates in 3 major modes:<br>

User - The user controls both throttle and steering (via joystick or webcontroller)<br>
Local Angle - User controls throttle and steering is based on model<br>
Local - User and Throttle is controlled based on model<br>
Note: On the PS3 switching modes can be done with the START button and you start off in User mode. You can see the switching of modes on the terminal ssh'd into the RPi after you run the manage.py drive command. 

Start the car using 
<pre> 
<kbd>
python manage.py drive
</pre>

either with or without --js tag based on which controller is desired. Set the car on the track and run it around the track for around 10 laps. 

After you are done, escape from the script and go to the ~/d2/data folder and check that a tub folder has been created with the jpg and json files. Now that you have confirmed that you have enough pictures (you usually need about 10-15k images). Every time you run the manage.py drive command, a new tub will be created, and multiple tubs can be put together to make a single model. 

### Make the model 
Now that you have a tub of images, transfer them from the RPi to your own computer. with:
<pre> 
<kbd>
rsync -r  pi@ucsdrobocarrpi03.local:~/d2/data/desired_tub_or_tubs  /d2/data/directory_on_computer
</pre>

After this go into your local d2 directory and run with a desired model name (here it is mypilot):

<pre> 
<kbd>
python /d2/manage.py train --tub tub_folder_names_comma_separated --model ./models/mypilot
</pre>

Sync the model back onto your RPi so that it can be used to run the car. 

<pre> 
<kbd>
rsync -r  /d2/models/mypilot pi@ucsdrobocarrpi03.local:~/d2/modles/mypilot
</pre>
### Test the model

## Our Project
Our goal was to improve the image processing in order to prevent external effects from impacting the image quality. In order to do this we chose to add some image processing capabilities directly to the images being taken from the camera. This meant that before the images were stored in tub, the whole image except the white lines and yellow center lines would be blacked out. 

### Removing Distortion
One of the methods used to remove distortion from images taken from our camera. We used example code found on this [website](https://docs.opencv.org/3.1.0/dc/dbb/tutorial_py_calibration.html). The code can be found here. An example of its effects can be seen below:






We tried 