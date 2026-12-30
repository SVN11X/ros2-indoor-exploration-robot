[Lee esta página en español](README.md)

# A robot that explores indoors

A small low-cost robot that goes through a place by itself and draws its floor plan.

[![The robot explores by itself a test arena built with walls.](docs/videos/2026-02-10-exploration-modular-arena.gif)](https://github.com/SVN11X/ros2-indoor-exploration-robot/releases/download/demo-videos/2026-02-10-exploration-modular-arena.mp4)

Click the animation to watch the full video.

## The idea in one minute

You need the floor plan of a room and nobody has it. Measuring it by hand takes time. This robot goes through it for you.

![The robot starts in a place it does not know, goes through it by itself and gives a floor plan.](docs/images/mission.en.svg)

1. **📍 Start.** The robot does not know what the place is like.
2. **🤖 Explore.** It moves towards the areas it does not know yet.
3. **🗺️ Deliver.** A floor plan seen from above remains.

It is the thesis of Electronic Civil Engineering at Universidad Tecnológica Metropolitana (UTEM, 2026). Code and data match the final version of the thesis.

## Words you will find

| Word | What it means |
| --- | --- |
| ROS 2 | The set of base programs used to build robots. |
| SLAM | Drawing a map while the robot works out where it is in it. |
| Nav2 | The program that picks the path and avoids collisions. |
| Gazebo | A simulator, to test without the real robot. |
| RViz | The window that shows what the robot perceives. |
| Terminal | The window where you give orders with text. |

## Quick start

You can try it in a simulator. You need Ubuntu 20.04, ROS 2 Foxy, Gazebo Classic 11 and Git LFS, which downloads the large files. The [installation guides](docs/robot-setup/README.en.md) explain how. Then type this in a terminal:

```bash
git lfs install
git clone https://github.com/SVN11X/ros2-indoor-exploration-robot.git ~/tesis_black_robot
cd ~/tesis_black_robot
rosdep install --from-paths src --ignore-src -r -y
bash scripts/launch/launch_sim_all.sh
```

The last command builds the project, opens the simulator with the robot, starts the map and the navigation, and at the end opens RViz. To make the robot explore by itself, type this in another terminal:

```bash
cd ~/tesis_black_robot
bash experiments/exploracion/run_explore.sh sim
```

## One step further: what happens inside

![A laser measures distances, one program builds the map, another picks the path and a board drives the wheels.](docs/images/how-it-works.en.svg)

A spinning laser measures distances. SLAM Toolbox builds the map and Nav2 picks the path. An explorer chooses the border between the known and the unknown. An Arduino board drives the wheels and a Raspberry Pi computer rides on the robot.

In the thesis tests, 5 of 6 explorations gave a valid map. The mean distance between the maps and the measured floor plan was 3.4 cm.

## Go deeper

| If you want to | Read |
| --- | --- |
| See the detail: real robot, parts, folders, photos and videos | [Full detail](docs/overview.en.md) |
| Follow the flow of a session | [How it works](docs/how-it-works.md) |
| See the 3D models | [Models](mechanical/README.en.md) |
| Read the thesis | [PDF, in Spanish](https://github.com/SVN11X/doc_tesis/blob/main/docs/submitted/thesis-corrected-v2.pdf) |

## Contributing

Report bugs or ideas with the GitHub issue forms. The rules for people and AI are in [AGENTS.md](AGENTS.md).

## License

Author: Sebastián Valderas Neculqueo. The author's own code uses the [MIT](LICENSE) license. Third-party packages keep theirs, listed in [credits](docs/credits.md).
