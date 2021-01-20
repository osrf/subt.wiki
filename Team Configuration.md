
This tutorial explains how to spawn multiple robots for your team composition in the SubT simulation.

*NOTE: Teams are not allow to spawn their own robots. Instead, teams must choose from four(4) robot types and their defined payload [configurations](https://github.com/osrf/subt/wiki/Robots).*

Before you proceed, make sure that you have followed the [Custom Control](https://github.com/osrf/subt/wiki/Custom%20Control) tutorial and you already have a controller for your robot(s).

To compose a team of robots, arguments need to be passed to the ign launch file. The arguments are: robotName*X* and robotConfig*X* (where *X* can range from 1 to 20). Any value can be assigned to the robotName*X* argument, but it needs to be unique for each robot. For the robotConfig*X* argument, the value assigned should be one of the configuration strings from this [list](https://github.com/osrf/subt/wiki/API). 

The command below shows how to spawn four robot types with their respective payload configurations:

```
ign launch -v 4 competition.ign worldName:=simple_cave_01 circuit:=cave robotName1:=X1 robotConfig1:=X1_SENSOR_CONFIG_1 robotName2:=X2 robotConfig2:=X2_SENSOR_CONFIG_1 robotName3:=X3 robotConfig3:=X3_SENSOR_CONFIG_1 robotName4:=X4 robotConfig4:=X4_SENSOR_CONFIG_1
```

![MultiConfig.png](https://github.com/osrf/subt/wiki/images/multiconfig.png)

The next example shows how to spawn two of the same robot configurations:

```
ign launch -v 4 competition.ign worldName:=simple_cave_01 circuit:=cave robotName1:=X1 robotConfig1:=X2_SENSOR_CONFIG_1 robotName2:=X2 robotConfig2:=X2_SENSOR_CONFIG_1
```

![TwoSameConfig.png](https://github.com/osrf/subt/wiki/images/twosameconfig.png)
