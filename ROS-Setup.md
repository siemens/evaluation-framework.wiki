# 1.3 [Optional] ROS Setup #

## Installation ##

If you intent to incorporate ROS into the Evaluation Framework using [ROS\#](https://github.com/siemens/ros-sharp), please follow the instructions on the corresponding [Wiki](https://github.com/siemens/ros-sharp/wiki):

* [Ubuntu on Oracle VM VirtualBox](https://github.com/siemens/ros-sharp/wiki/User_Inst_UbuntuOnOracleVM)
* [ROS on Ubuntu](https://github.com/siemens/ros-sharp/wiki/User_Inst_ROSOnUbuntu)
  * The use case of using ROS alongside the Evaluation Framework as described in this [application example](https://github.com/siemens/evaluation-framework/wiki/ROS-Incorporation) uses Ubuntu 16 and [ROS Kinetic](http://wiki.ros.org/kinetic). However, it should work equivalently with Ubuntu 18 and [ROS Melodic](http://wiki.ros.org/melodic).

## Usage ##

Incorporating ROS into the Evaluation Framework's workflow was done for one very specific use case, and thus the source code in [EvaluationFrameworkROS](https://github.com/siemens/evaluation-framework/tree/master/EvaluationFrameworkROS) contains hard-coded sections specifically adapted to the corresponding use case. This repository does not contain the Unity project and all files required to reproduce this use case. However, the [application example](https://github.com/siemens/evaluation-framework/wiki/ROS-Incorporation) and [respective source code](ttps://github.com/siemens/evaluation-framework/tree/master/EvaluationFrameworkROS) demonstrate, how [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/Libraries/RosBridgeClient) of [ROS\#](https://github.com/siemens/ros-sharp) can easily be used to extend the Evaluation Framework.

---

© Siemens AG, 2020

Author: Michael Dyck (m.dyck@gmx.net)