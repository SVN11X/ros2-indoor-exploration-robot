[Read this page in English](README.en.md)

# Robot que explora interiores

Un robot pequeño y de bajo costo que recorre solo un lugar y dibuja su plano.

[![El robot explora solo una arena de pruebas armada con paredes.](docs/videos/2026-02-10-exploration-modular-arena.gif)](https://github.com/SVN11X/ros2-indoor-exploration-robot/releases/download/demo-videos/2026-02-10-exploration-modular-arena.mp4)

Haz clic en la animación para ver el video completo.

## La idea en un minuto

Necesitas el plano de un recinto y nadie lo tiene. Medirlo a mano toma tiempo. Este robot lo recorre por ti.

![El robot empieza en un lugar que no conoce, lo recorre solo y entrega un plano.](docs/images/mission.es.svg)

1. **📍 Parte.** El robot no sabe cómo es el lugar.
2. **🤖 Explora.** Avanza hacia las zonas que todavía no conoce.
3. **🗺️ Entrega.** Queda un plano visto desde arriba.

Es el trabajo de titulación de Ingeniería Civil Electrónica en la Universidad Tecnológica Metropolitana (UTEM, 2026). El código y los datos corresponden a la versión final de la tesis.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| ROS 2 | El conjunto de programas base con que se construyen robots. |
| SLAM | Dibujar un mapa mientras el robot calcula dónde está en él. |
| Nav2 | El programa que elige el camino y evita chocar. |
| Gazebo | Un simulador, para probar sin el robot real. |
| RViz | La ventana que muestra lo que el robot percibe. |
| Terminal | La ventana donde se dan órdenes con texto. |

## Inicio rápido

Puedes probarlo en un simulador. Necesitas Ubuntu 20.04, ROS 2 Foxy, Gazebo Classic 11 y Git LFS, que descarga los archivos grandes. Las [guías de instalación](docs/robot-setup/README.md) explican cómo. Después escribe esto en una terminal:

```bash
git lfs install
git clone https://github.com/SVN11X/ros2-indoor-exploration-robot.git ~/tesis_black_robot
cd ~/tesis_black_robot
rosdep install --from-paths src --ignore-src -r -y
bash scripts/launch/launch_sim_all.sh
```

La última orden compila el proyecto, abre el simulador con el robot, arranca el mapa y la navegación, y al final abre RViz. Para que el robot explore solo, escribe esto en otra terminal:

```bash
cd ~/tesis_black_robot
bash experiments/exploracion/run_explore.sh sim
```

## Un paso más: qué pasa por dentro

![Un láser mide las distancias, un programa arma el mapa, otro elige el camino y una placa mueve las ruedas.](docs/images/how-it-works.es.svg)

Un láser giratorio mide las distancias. SLAM Toolbox arma el mapa y Nav2 elige el camino. Un explorador escoge el borde entre lo conocido y lo desconocido. Una placa Arduino mueve las ruedas y una computadora Raspberry Pi va sobre el robot.

En las pruebas de la tesis, 5 de 6 exploraciones dieron un mapa válido. La distancia media entre los mapas y el plano medido fue de 3,4 cm.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver el detalle: robot real, piezas, carpetas, fotos y videos | [Detalle completo, en inglés](docs/overview.en.md) |
| Seguir el recorrido de una sesión | [Cómo funciona, en inglés](docs/how-it-works.md) |
| Ver los modelos 3D | [Modelos](mechanical/README.md) |
| Leer la tesis | [PDF](https://github.com/SVN11X/doc_tesis/blob/main/docs/submitted/thesis-corrected-v2.pdf) |

## Contribuir

Informa errores o ideas con los formularios de GitHub. Las reglas para personas e IA están en [AGENTS.md](AGENTS.md).

## Licencia

Autor: Sebastián Valderas Neculqueo. El código propio usa la licencia [MIT](LICENSE). Los paquetes de terceros mantienen las suyas, indicadas en [créditos](docs/credits.md).
