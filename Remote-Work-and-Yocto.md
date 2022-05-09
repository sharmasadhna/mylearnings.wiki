XML file with configuration for Targets are written,  type of control available for user, what kind of switches a particular control/switch uses

1. python scripts to control the targets remotely --> reads config file --> and invoke respective controls from this script
2. arduino scripts to control switches on Target --> (If config for control is of Arduino type board_control will invoke arduino script methods)
3. usb forwarding --> 
1. SEH hardware solution for access for Windows, 
2. If only linux or with minimal rfs --> usbip linux USB forwarding
4. IPhone control --> configure IPhone to connect with bluetooth mouse (esp232), and then control it remotely (python scripts).

# YOCTO:
Build system: allows to create configurable embedded linux system; ex: If we want to create a new OS for our IVI system, without Yocto, we might take some distributed OS like Ubuntu and then tinker it fro our use case, this is very difficult since lot of code and abstraction not easy also when we want to change from one linux version to another difficult. Comes YOCTO project configurations and Templates are available in openembedded which can be used:

bb --> bitbake recipies, 

