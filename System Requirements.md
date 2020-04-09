## Software package versions

This section describes library versions required for SubT. You can verify the state of your local system using the `dpkg -l` command. For example, to see the version of `ignition-gazebo` installed on your system run:

```
dpkg -l | grep ignition-gazebo
```

Or, to see all the ignition libraries:

```
dpkg -l | grep ignition*
```

**Note:** ROS Melodic is used for all SubT Circuits and the final.

### Tunnel Circuit

* ign-gazebo2-2.14.0
* ign-launch-1.4.1
* ign-physics-1.4.0
* ign-math-6.4.0
* ign-rendering2-2.2.0
* ign-sensors2-2.7.0
* sdformat8-8.7.1
* ros-melodic-ros1-ign-0.7.0

## Recommended system setup
In order to run SubT we recommend your computer has:

- Modern multi-core CPU, e.g. Intel Core i5
- 8 GB of RAM
- Discrete GPU Graphics Card with **4GB** of memory, e.g. NVIDIA GTX 650
- Ubuntu Desktop 18.04 Bionic (64-bit)
- [Ignition Blueprint](https://ignitionrobotics.org/docs/blueprint)
- [ROS Melodic](http://wiki.ros.org/melodic)
- [nvidia-docker2](https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-2.0))

The [system setup tutorial](https://bitbucket.org/osrf/subt/wiki/tutorials) details the recommended process for installing Ignition, ROS, and SubT.

We also recommend having a gamepad for testing when driving the default robots around in the simulated world. In the examples we use a [Logitech F310](https://www.logitechg.com/en-us/products/gamepads/f310-gamepad.html) (available in the US [here](https://www.target.com/p/logitech-f310-gamepad/-/A-13670128) and [here](https://www.walmart.com/ip/Logitech-F310-GamePad/16419686)).
