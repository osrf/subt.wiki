[Back to Getting Started](https://bitbucket.org/osrf/subt/wiki/documentation)

# SubT CloudSim Architecture
![SubTCA.png](https://bitbucket.org/repo/8ze6Mjd/images/2454998643-SubTCA.png)

## Configuration Overview
[AWS G3 EC2](https://bitbucket.org/ignitionrobotics/web-cloudsim/src/default/k8-readme.md#markdown-header-we-are-using-the-following-amis) instances are used for the simulation and for each robot solution configuration. Communication between EC2 instances relies on [Ignition Transport](Lhttps://ignitionrobotics.org/features) and the ROS communication is isolated to each robot EC2 instance, as shown above.

There are two docker containers running on each robot EC2 instance. The Bridge Container; which cannot be modified by a competitor, is responsible of starting the VPN client, the ROS master, and the ROS1 Ignition Transport bridge. The Solution Container, consists of a competitor’s control code for the robot and the competitor can submit one docker image per robot; where each image can be different or identical.

## Network Isolation
Each Robot EC2 instance runs a firewall on the host; which blocks all network traffic except for a VPN tunnel to the Bridge Container. This will prevent the Solution Container from communicating directly with other robots and the outside world.  The firewall, VPN client, and docker networking will be established according to this [guidance]( https://nbsoftsolutions.com/blog/routing-select-docker-containers-through-wireguard-vpn).

Ignition Transport is be used between the Bridge Container and Simulation Container. This allows each robot to run a ROS master, thereby avoiding a ROS multi-master setup and the need to block specific ROS topics. Filtering of Ignition Transport topics is performed by the ROS1 Ignition bridge. The filtering will expose only the topics needed by the robot associated with the Robot EC2 instance.

## Logging

Gazebo state information and server console messages are logged on the Ignition Gazebo instance. ROS console messages are captured in the Bridge Container on each Robot instance. Additionally, a rosbag of the `/rosout_agg` topic is captured in the Bridge Container in a file called `rosout_agg.bag`. All of these log files are available for download following a successful simulation run.

**[Next, running Cloudsim locally](https://bitbucket.org/osrf/subt/wiki/tutorials/CloudsimDockerCompose)**