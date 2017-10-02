**General information**

This repository encloses packages that interfaces [Elektron robot](https://github.com/rcprg-ros-pkg/elektron/wiki) repository with [Gazebo simulator](http://gazebosim.org/).   

**Installation**

This is a submodule of the [Elektron robot](https://github.com/rcprg-ros-pkg/elektron/wiki) repository, thus can be installed with Elektron robot repository only. If you would like to try elektron simulator see [Elektron robot installation tutorial](https://github.com/rcprg-ros-pkg/elektron/wiki/Compilation,-installation,-launch-modes#compilation-and-installation)

**Launching**

After [installation](https://github.com/rcprg-ros-pkg/elektron/wiki/Compilation,-installation,-launch-modes#compilation-and-installation), elektron simulator can by started using `roslaunch` tool:<br/>
 * `source <elektron_robot_repository_install_folder>/setup.bash`<br/>
 * `roslaunch elektron_gazebo elektron_world.launch`