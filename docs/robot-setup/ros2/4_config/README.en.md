# Setup Guide: URDF and Real Hardware

Spanish version: [README.md](README.md)

Guide to build, launch the simulation, and set up the camera, the joystick and the Arduino and LIDAR ports on the Raspberry Pi and the PC.

> **Requirement:** ROS 2 Foxy and `colcon` installed.

## 1. Prepare the Workspace

Go to the root folder of this repository:

```bash
cd ~/tesis_black_robot
```

## 2. Install General Dependencies

Run this block to install the basic dependencies of the robot and the simulation.

```bash
# 1. Actualizar dependencias del sistema y rosdep
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# 2. Instalar paquetes críticos de ROS (Control, Xacro y GUI)
# Nota: La barra invertida (\) permite dividir el comando en varias líneas.
sudo apt install ros-foxy-xacro \
                 ros-foxy-joint-state-publisher-gui \
                 ros-foxy-ros2-control \
                 ros-foxy-ros2-controllers \
                 ros-foxy-controller-manager \
                 ros-foxy-async-web-server-cpp \
                 ros-foxy-slam-toolbox

# 3. Instalar navegación y utilidades
sudo apt install ros-foxy-navigation2 ros-foxy-nav2-bringup                 
sudo apt install ros-foxy-twist-mux
```

## 3. Build

Use the `--symlink-install` option to ease development (changes to Python and XML files apply without rebuilding).

```bash
colcon build --symlink-install
```

## 4. Run (Launch)

Once built, load the environment and launch the robot:

```bash
source install/setup.bash
ros2 launch articubot_one rsp.launch.py
```

## 5. Visualization (RViz)

To see the model and its joints:

1.  Open a **new terminal**.
2.  Load the environment and open RViz:
    ```bash
    cd ~/tesis_black_robot
    source install/setup.bash
    ros2 run rviz2 rviz2 -d /home/$USER/tesis_black_robot/src/articubot_one/config/view_bot.rviz
    ```
3.  To move the wheels by hand, open **another terminal** and run:
    ```bash
    ros2 run joint_state_publisher_gui joint_state_publisher_gui
    ```

---

## 6. Real Hardware Setup (Raspberry Pi Camera)

### 6.1. On the Raspberry Pi (Robot)
Install the drivers to capture video and the plugins to compress the stream (avoids lag over Wi-Fi). 
*Note: `libraspberrypi-bin` was removed for compatibility with standard Ubuntu.*

```bash
# Drivers de video y nodo de cámara ROS
sudo apt install v4l-utils ros-foxy-v4l2-camera

# Plugins de transporte (necesario para enviar imagen comprimida)
sudo apt install ros-foxy-image-transport-plugins
```

### 6.2. On the PC (Control Station)
Install the tools to decompress and view the video stream.

```bash
# Plugins de transporte (necesario para descomprimir la imagen recibida)
sudo apt install ros-foxy-image-transport-plugins

# Herramienta visual (GUI)
sudo apt install ros-foxy-rqt-image-view
```

---

## 7. Joystick Setup (Teleoperation)

> **Note:** These steps usually run on the **PC (Control Station)**, where the USB or Bluetooth controller is connected.

### 7.1. Linux Tools and Drivers
First, install the system utilities to check that Linux recognizes the hardware (gamepad or controller).

```bash
sudo apt install joystick jstest-gtk evtest
```

### 7.2. ROS 2 Joystick Package
Install the joystick driver node for ROS 2:

```bash
sudo apt install ros-foxy-joy-linux
```

---

## 8. Arduino and LIDAR Ports (Raspberry Pi)

The code looks for the Arduino at `/dev/motor_controller` and for the LIDAR at `/dev/rlidar_gpio`. Linux does not create those names by itself. The udev rules in [scripts/robot-setup/99-robot.rules](../../../../scripts/robot-setup/99-robot.rules), copied from the robot's Raspberry Pi, create them. udev is the part of Linux that gives devices fixed names.

### 8.1. UART on the GPIO Pins

The LIDAR sends its data through the UART on GPIO 14 and 15. The UART is the board's serial port. Over USB the LIDAR does not get enough current, so the DFR0205 module powers it and only the data goes through the GPIO pins.

The robot's Raspberry Pi has these two lines in `/boot/firmware/config.txt`:

```ini
enable_uart=1
dtoverlay=disable-bt
```

- `enable_uart=1` turns on the UART.
- `dtoverlay=disable-bt` turns off Bluetooth, which holds the full UART (PL011), and moves that UART to GPIO 14 and 15. Without this line the GPIO pins get the mini UART, which is unstable at 115200 baud.

The same file also has `start_x=1` and `gpu_mem=128`, which turn on the camera, and `total_mem=3072`, which limits the RAM the system uses to 3 GB.

`/boot/firmware/cmdline.txt` must not contain `console=serial0`, `console=ttyAMA0` or `console=ttyS0`. If it does, Linux uses the UART as a console and the LIDAR cannot use it, so delete it. On the robot's Raspberry Pi the line reads:

```text
elevator=deadline net.ifnames=0 dwc_otg.lpm_enable=0 console=tty1 root=LABEL=writable rootfstype=ext4 rootwait fixrtc quiet splash usbcore.autosuspend=-1 dwc_otg.lpm_enable=0
```

`usbcore.autosuspend=-1` stops Linux from suspending USB devices to save power. After you change either file, reboot:

```bash
sudo reboot
```

### 8.2. udev Rules

On the Raspberry Pi, add your user to the `dialout` group, which gives access to the serial ports:

```bash
sudo usermod -aG dialout $USER
```

Copy the rules and reload them:

```bash
sudo cp ~/robot_ws/scripts/robot-setup/99-robot.rules /etc/udev/rules.d/
```

```bash
sudo udevadm control --reload-rules
```

```bash
sudo udevadm trigger
```

| Name | Device |
| --- | --- |
| `/dev/motor_controller` | Arduino Nano, with a CH340 USB chip. The rule clears the port's `hupcl` option so the Arduino does not reset every time the port opens and closes. |
| `/dev/rlidar_gpio` | LIDAR on the GPIO UART (`ttyAMA0`). `src/articubot_one/launch/rplidar.launch.py` uses it. |
| `/dev/rplidar` | LIDAR over USB, with its CP2102 adapter. Only `scripts/robot-setup/check_usb_lidar.sh` and `experiments/check/check_lidar.sh` use it. |

The first rule in the file creates no name. It turns off Wi-Fi power saving to improve SSH latency.

### 8.3. Check

```bash
ls -l /dev/motor_controller /dev/rlidar_gpio
```

```bash
bash ~/robot_ws/scripts/robot-setup/check_gpio_lidar.sh
```

The script checks the UART, the serial console, the udev rule, the permissions and the LIDAR's reply in 9 steps.
