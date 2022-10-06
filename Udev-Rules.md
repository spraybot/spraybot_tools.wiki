udev allows for rules that specify what name is given to a device, regardless of which port it is plugged into. For more information refer to 
this [wiki](https://wiki.debian.org/udev) and Clearpath [tutorial](https://www.clearpathrobotics.com/assets/guides/noetic/ros/Udev%20Rules.html).   

Run the following commands to setup the udev rules:
```bash
# Rules for Husky, Logitech and PS4 controller
sudo wget https://raw.githubusercontent.com/spraybot/spraybot_tools/main/udev/90-clearpath.rules -P /etc/udev/rules.d/
# Rules for VectorNav
sudo wget https://raw.githubusercontent.com/spraybot/spraybot_tools/main/udev/90-vectornav.rules -P /etc/udev/rules.d/
# Rules for Pico
sudo wget https://raw.githubusercontent.com/spraybot/spraybot_tools/main/udev/90-pico.rules -P /etc/udev/rules.d/
# Rules for Battery CAN
sudo wget https://raw.githubusercontent.com/spraybot/spraybot_tools/main/udev/90-battery.rules -P /etc/udev/rules.d/

```
