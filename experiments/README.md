# experiments

Versión en inglés: [README.en.md](README.en.md)

Pruebas de campo y de simulación de la tesis, con sus scripts y sus resultados registrados.

## Qué va aquí

- Una carpeta por prueba, por ejemplo `prueba_giro/` (robot real) y `prueba_giro_sim/` (Gazebo).
- En cada carpeta, el script que ejecuta la prueba (`run_*.sh`), el que la analiza (`analizar_*.py`) y los resultados que cita la tesis.
- `sesiones_mapeo/`: copias de cada sesión de mapeo y exploración. Los archivos `.posegraph` y `*_slam_replay.log` están en Git LFS.
- `utils/`, `recursos/` y `check/`: herramientas que comparten varias pruebas.
- `requirements.txt` y `setup_test_env.sh`: dependencias de Python de los análisis.

## Qué no va aquí

- Los datos de las grabaciones (`.db3`). Un rosbag es una grabación de los topics de ROS 2. Cada carpeta de rosbag guarda solo su `metadata.yaml`, que dice qué topics tenía, cuántos mensajes y cuánto duró. Para repetir una prueba, un script graba un rosbag nuevo: el `run_*.sh` de cada prueba de odometría, `scripts/launch/launch_mapeo_all.sh` en el robot real y `scripts/launch/launch_sim_all.sh` en la simulación. La razón está en [docs/decisions/0006-raw-rosbags-not-published.md](../docs/decisions/0006-raw-rosbags-not-published.md).
- Paquetes de ROS 2 (van en `src/`).
- Scripts para lanzar el robot o la simulación (van en `scripts/launch/`).
- Pruebas automáticas que corren sin robot ni Gazebo (irían en `tests/`).

## Nombres

Carpetas en snake_case y en español, como las cita la tesis. El sufijo `_sim` indica la versión en simulación de una prueba.

## Uso

Desde la raíz del workspace, después de `colcon build` y con el robot o la simulación en marcha:

```bash
bash experiments/prueba_giro/run_prueba_giro.sh
```

## Validación del gemelo digital

Antes de mapear, la simulación se revisa en 7 pasos: reloj, transformaciones, controladores, teleoperación, respuesta cinemática, sensor láser y paridad de las medidas de las ruedas entre los archivos del modelo, la configuración y el firmware. Cada paso tiene su acción correctiva si falla.

<img src="../docs/images/diagrams/validation-flowchart.png" width="420" alt="Diagrama de la validación en 7 pasos">

## Resultados

Gráficos que generan los scripts de cada prueba. Cada script guarda su gráfico con el nombre que aparece aquí, así que no se renombran.

### Odometría

| | |
| --- | --- |
| <img src="../docs/images/field-tests/odometry-test-robot-on-marks-1.jpg" width="160" alt="Robot junto a las marcas de la prueba"> | <img src="../docs/images/field-tests/odometry-test-marks.jpg" width="160" alt="Marcas numeradas en el piso"> |
| Robot real junto a las marcas de la prueba. | Marcas numeradas de cada repetición. |
| <img src="prueba_giro/giro_deriva_barras.png" width="360" alt="Giro de 360 grados en el robot real"> | <img src="prueba_giro_sim/giro_error_barras_sim.png" width="360" alt="Giro de 360 grados en Gazebo"> |
| Giro de 360° en el robot real: desviación de cada repetición, con criterio máximo de 10°. `prueba_giro/` | Giro de 360° en Gazebo: desviación de cada repetición, con criterio máximo de 5 %. `prueba_giro_sim/` |
| <img src="linea_recta_sim/odom_error_barras_sim.png" width="360" alt="Trayectoria recta en Gazebo"> | |
| Trayectoria recta de 2 m en Gazebo: desviación de cada repetición, con criterio máximo de 5 %. `linea_recta_sim/` | El resultado de la trayectoria recta en el robot real solo está en PDF: [linea_recta/odom_error_barras.pdf](linea_recta/odom_error_barras.pdf). |


Las pruebas de odometría en Gazebo, en 3 momentos cada una:

|  |  |  |
| --- | --- | --- |
| <img src="../docs/images/simulation/odometry-straight-1.png" width="240" alt="Trayectoria recta, 1"> | <img src="../docs/images/simulation/odometry-straight-2.png" width="240" alt="Trayectoria recta, 2"> | <img src="../docs/images/simulation/odometry-straight-3.png" width="240" alt="Trayectoria recta, 3"> |
| Trayectoria recta, 1. | Trayectoria recta, 2. | Trayectoria recta, 3. |
| <img src="../docs/images/simulation/odometry-l-path-1.png" width="240" alt="Trayectoria en L, 1"> | <img src="../docs/images/simulation/odometry-l-path-2.png" width="240" alt="Trayectoria en L, 2"> | <img src="../docs/images/simulation/odometry-l-path-3.png" width="240" alt="Trayectoria en L, 3"> |
| Trayectoria en L, 1. | Trayectoria en L, 2. | Trayectoria en L, 3. |
| <img src="../docs/images/simulation/odometry-turn-360-1.png" width="240" alt="Giro de 360°, 1"> | <img src="../docs/images/simulation/odometry-turn-360-2.png" width="240" alt="Giro de 360°, 2"> | <img src="../docs/images/simulation/odometry-turn-360-3.png" width="240" alt="Giro de 360°, 3"> |
| Giro de 360°, 1. | Giro de 360°, 2. | Giro de 360°, 3. |
| <img src="../docs/images/simulation/odometry-straight-world.png" width="240" alt="Mundo de la prueba recta"> | <img src="../docs/images/simulation/odometry-turn-world.png" width="240" alt="Mundo de la prueba de giro"> |  |
| Mundo de Gazebo de la prueba recta. | Mundo de Gazebo de la prueba de giro. |  |

### Mapeo y exploración

| | |
| --- | --- |
| <img src="mapas_vs_plano/mapas_vs_plano.png" width="360" alt="Mapas alineados con el plano del recinto"> | <img src="sesiones_mapeo/sesion_actual/iteracion_01/analisis_post/slam_trayectoria_iter01.png" width="300" alt="Mapa y trayectoria de la iteración 1"> |
| Mapas de las iteraciones 1, 3, 4, 5 y 6 alineados con el plano medido del recinto. `mapas_vs_plano/` | Mapa de la iteración 1 con la trayectoria de la odometría. `slam/analizar_slam.py` |

Mapa y trayectoria de las demás iteraciones: [3](sesiones_mapeo/sesion_actual/iteracion_03/analisis_post/slam_mapa_vis_iter03.png) (mapa, [trayectoria](sesiones_mapeo/sesion_actual/iteracion_03/analisis_post/slam_trayectoria_iter03.png)), [4](sesiones_mapeo/sesion_actual/iteracion_04/analisis_post/slam_mapa_vis_iter04.png) (mapa, [trayectoria](sesiones_mapeo/sesion_actual/iteracion_04/analisis_post/slam_trayectoria_iter04.png)), [5](sesiones_mapeo/sesion_actual/iteracion_05/analisis_post/slam_mapa_vis_iter05.png) (mapa, [trayectoria](sesiones_mapeo/sesion_actual/iteracion_05/analisis_post/slam_trayectoria_iter05.png)), [6](sesiones_mapeo/sesion_actual/iteracion_06/analisis_post/slam_mapa_vis_iter06.png) (mapa, [trayectoria](sesiones_mapeo/sesion_actual/iteracion_06/analisis_post/slam_trayectoria_iter06.png)). La iteración 2 no tiene mapa válido.

Fotos de las pruebas en [docs/images/](../docs/images/README.md) y videos en [docs/videos/](../docs/videos/README.md).

La tesis cita estas rutas como `src/test/...`. La tabla de equivalencias está en `docs/thesis-paths.md`.
