# Guía de Configuración: URDF y Hardware Real

Versión en inglés: [README.en.md](README.en.md)

Guía para compilar, lanzar la simulación y configurar la cámara, el joystick y los puertos del Arduino y del LIDAR en la Raspberry Pi/PC.

> **Requisito:** Tener instalado ROS 2 Foxy y `colcon`.

## 1. Preparación del Workspace

Accede a la carpeta raíz de este repositorio:

```bash
cd ~/tesis_black_robot
```

## 2. Instalación de Dependencias Generales

Ejecuta este bloque para instalar las dependencias básicas del robot y la simulación.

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

## 3. Compilación

Utiliza la opción `--symlink-install` para facilitar el desarrollo (los cambios en Python/XML se reflejan sin recompilar).

```bash
colcon build --symlink-install
```

## 4. Ejecución (Launch)

Una vez compilado, carga el entorno y lanza el robot:

```bash
source install/setup.bash
ros2 launch articubot_one rsp.launch.py
```

## 5. Visualización (RViz)

Para ver el modelo y las articulaciones:

1.  Abre una **nueva terminal**.
2.  Carga el entorno y abre RViz:
    ```bash
    cd ~/tesis_black_robot
    source install/setup.bash
    ros2 run rviz2 rviz2 -d /home/$USER/tesis_black_robot/src/articubot_one/config/view_bot.rviz
    ```
3.  Para mover las ruedas manualmente, abre **otra terminal** y ejecuta:
    ```bash
    ros2 run joint_state_publisher_gui joint_state_publisher_gui
    ```

---

## 6. Configuración de Hardware Real (Raspberry Pi Camera)

### 6.1. En la Raspberry Pi (Robot)
Instalación de drivers para capturar video y plugins para comprimir la transmisión (evita lag en WiFi). 
*Nota: Se eliminó `libraspberrypi-bin` para compatibilidad con Ubuntu estándar.*

```bash
# Drivers de video y nodo de cámara ROS
sudo apt install v4l-utils ros-foxy-v4l2-camera

# Plugins de transporte (necesario para enviar imagen comprimida)
sudo apt install ros-foxy-image-transport-plugins
```

### 6.2. En el PC (Control Station)
Instalación de herramientas para descomprimir la señal de video y visualizarla.

```bash
# Plugins de transporte (necesario para descomprimir la imagen recibida)
sudo apt install ros-foxy-image-transport-plugins

# Herramienta visual (GUI)
sudo apt install ros-foxy-rqt-image-view
```

---

## 7. Configuración de Joystick (Teleoperación)

> **Nota:** Estos pasos se suelen realizar en el **PC (Control Station)** donde está conectado el mando USB/Bluetooth.

### 7.1. Instalación de Herramientas y Drivers en Linux
Primero, es necesario instalar las utilidades del sistema para verificar que Linux reconoce el hardware (gamepad/control).

```bash
sudo apt install joystick jstest-gtk evtest
```

### 7.2. Paquete ROS 2 para Joystick
Instala el nodo driver de joystick para ROS 2:

```bash
sudo apt install ros-foxy-joy-linux
```

---

## 8. Puertos del Arduino y del LIDAR (Raspberry Pi)

El código busca el Arduino en `/dev/motor_controller` y el LIDAR en `/dev/rlidar_gpio`. Linux no crea esos nombres por sí solo. Los crean las reglas udev de [scripts/robot-setup/99-robot.rules](../../../../scripts/robot-setup/99-robot.rules), copiadas de la Raspberry del robot. udev es la parte de Linux que da nombres fijos a los dispositivos.

### 8.1. UART en los pines GPIO

El LIDAR envía sus datos por la UART de los GPIO 14 y 15. La UART es el puerto serie de la placa. Por USB el LIDAR no recibe corriente suficiente, así que se alimenta con el módulo DFR0205 y solo los datos van por los GPIO.

El archivo `/boot/firmware/config.txt` de la Raspberry del robot tiene estas dos líneas:

```ini
enable_uart=1
dtoverlay=disable-bt
```

- `enable_uart=1` activa la UART.
- `dtoverlay=disable-bt` apaga el Bluetooth, que ocupa la UART completa (PL011), y la deja en los GPIO 14 y 15. Sin esa línea los GPIO quedan con la mini UART, que es inestable a 115200 baudios.

El mismo archivo tiene además `start_x=1` y `gpu_mem=128`, que activan la cámara, y `total_mem=3072`, que limita la RAM que usa el sistema a 3 GB.

En `/boot/firmware/cmdline.txt` no debe aparecer `console=serial0`, `console=ttyAMA0` ni `console=ttyS0`. Si aparece, Linux usa la UART como consola y el LIDAR no puede usarla, así que hay que borrarla. En la Raspberry del robot la línea queda así:

```text
elevator=deadline net.ifnames=0 dwc_otg.lpm_enable=0 console=tty1 root=LABEL=writable rootfstype=ext4 rootwait fixrtc quiet splash usbcore.autosuspend=-1 dwc_otg.lpm_enable=0
```

`usbcore.autosuspend=-1` impide que Linux suspenda los dispositivos USB para ahorrar energía. Después de cambiar cualquiera de los dos archivos, reinicia:

```bash
sudo reboot
```

### 8.2. Reglas udev

En la Raspberry, agrega tu usuario al grupo `dialout`, que da acceso a los puertos serie:

```bash
sudo usermod -aG dialout $USER
```

Copia las reglas y recárgalas:

```bash
sudo cp ~/robot_ws/scripts/robot-setup/99-robot.rules /etc/udev/rules.d/
```

```bash
sudo udevadm control --reload-rules
```

```bash
sudo udevadm trigger
```

| Nombre | Dispositivo |
| --- | --- |
| `/dev/motor_controller` | Arduino Nano, con chip USB CH340. La regla le quita al puerto la opción `hupcl` para que el Arduino no se reinicie cada vez que se abre y se cierra. |
| `/dev/rlidar_gpio` | LIDAR por la UART de los GPIO (`ttyAMA0`). Lo usa `src/articubot_one/launch/rplidar.launch.py`. |
| `/dev/rplidar` | LIDAR por USB, con su adaptador CP2102. Solo lo usan `scripts/robot-setup/check_usb_lidar.sh` y `experiments/check/check_lidar.sh`. |

La primera regla del archivo no crea ningún nombre. Apaga el ahorro de energía del Wi-Fi para mejorar la latencia por SSH.

### 8.3. Comprobar

```bash
ls -l /dev/motor_controller /dev/rlidar_gpio
```

```bash
bash ~/robot_ws/scripts/robot-setup/check_gpio_lidar.sh
```

El script revisa en 9 pasos la UART, la consola serie, la regla udev, los permisos y la respuesta del LIDAR.
