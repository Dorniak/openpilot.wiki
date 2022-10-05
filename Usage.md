To be able to connect to CAN using panda, first you have to setup udev rules. This makes that panda is detected alwais with the same id.
``` bash
sudo tee /etc/udev/rules.d/11-panda.rules <<EOF
SUBSYSTEM=="usb", ATTRS{idVendor}=="bbaa", ATTRS{idProduct}=="ddcc", MODE="0666"
SUBSYSTEM=="usb", ATTRS{idVendor}=="bbaa", ATTRS{idProduct}=="ddee", MODE="0666"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger
```

To run any script that needs to connect to openpilot/panda, previously you have to run panda daemon
``` bash
./pandad.sh #TODO: put the correct path
```