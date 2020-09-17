# 2.2 Incorporation of ROS into the Evaluation Framework #

## Exemplary Use Case ##

The idea behind the combination of the [Evaluation Framework](https://github.com/siemens/evaluation-framework) and [ROS](https://www.ros.org/) developed during [Michael Dyck's](https://github.com/MD-cyb3) master's thesis was the evaluation of different robot positions and their suitability for a specific robotic bin picking scenario. Since the bin picking required complex robot motion, planning of the trajectories was done in [ROS MoveIt](https://moveit.ros.org/).

To this end, a combination of both software libraries seemed most suitable:
* define all robot positions as **EvaluationParameters** using the Evaluation Framework's [Unity component](https://github.com/siemens/evaluation-framework/tree/master/Unity3D/EvaluationFrameworkROSUnity) (see [here](https://github.com/siemens/evaluation-framework/wiki/Evaluation-Space) for an example)
* plan all trajectories (in this case based on fixed Cartesian positions) for all these robot positions
* simulate all trajectories in Unity and evaluate desired **ObjectiveValues**.

## General Usage ##


---

© Siemens AG, 2020

Author: Michael Dyck (m.dyck@gmx.net)