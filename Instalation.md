Welcome to the openpilot wiki!
# Instalation

First, clone openpilot:
``` bash
cd ~
git clone https://github.com/Dorniak/openpilot.git
```

Make sure that your are using comma2_lane_change branch
``` bash
cd openpilot 
git submodule update --init
```

Then, run the setup script:

``` bash
# for Ubuntu 20.04 LTS
tools/ubuntu_setup.sh
```

Activate a shell with the install Python dependencies:

``` bash
cd openpilot && pipenv shell
```

Build openpilot with this command:
``` bash
scons -u -j$(nproc)
```

Now you can install ros2