[Back to Getting Started](https://bitbucket.org/osrf/subt/wiki/documentation)

# Overview

Tunnel environments are constructed from a set of tiles, where each [tile](https://subtchallenge.world/openrobotics/fuel/models/Rough%20Tunnel%20Tile%2090-degree%20Turn) represents a small portion of tunnel. For DARPA SubT Challenge, three complete tunnel environments are provided. They are named: `tunnel_circuit_practice_01`, `tunnel_circuit_practice_02`, and `tunnel_circuit_practice_03`. These environments can be launched from the command line using the Ignition `worldName` parameter. For example, the command below will launch the practice world 01 environment.

```
ign launch -v 4 tunnel_circuit_practice.ign worldName:=tunnel_circuit_practice_01 robotName1:=X1 robotConfig1:=X1_SENSOR_CONFIG_1
```

A combination of 20 artifacts (listed below) are randomly deployed inside each of the tunnels.

* [Extinguishers](https://subtchallenge.world/openrobotics/fuel/models/Fire%20Extinguisher)
* [Phones](https://subtchallenge.world/openrobotics/fuel/models/Samsung%20J8%20Black)
* [Rescue Randy](https://subtchallenge.world/openrobotics/fuel/models/Rescue%20Randy%20Sitting)
* [Drills](https://subtchallenge.world/openrobotics/fuel/models/Black%20and%20Decker%20Cordless%20Drill)
* [Backpacks](https://subtchallenge.world/openrobotics/fuel/models/JanSport%20Backpack%20Red)

**NOTE 1**: There are tunnel sections, where some of the artifacts can only be reached by UAVs.

**NOTE 2**: To improve performance, a feature called `LEVELS` is turned ON. As a result, you will not see the full layout of the practice worlds at the launch of your configuration.  Therfore, that is expected.  The images below are just a visual reference to give you a sense on how the practices wolds look if they would have been fully loaded.

## [Practice Tunnel Circuit 01](https://bitbucket.org/osrf/subt/src/tunnel_circuit/subt_ign/worlds/tunnel_circuit_practice_01.tsv) (*length ≈ 4940m*):

![practice_world_01t.png](https://bitbucket.org/repo/8ze6Mjd/images/704432523-practice_world_01t.png)

```
```

## [Practice Tunnel Circuit 02](https://bitbucket.org/osrf/subt/src/tunnel_circuit/subt_ign/worlds/tunnel_circuit_practice_02.tsv) (*length ≈ 3800m*):

![practice_world_02t.png](https://bitbucket.org/repo/8ze6Mjd/images/3817966611-practice_world_02t.png)

```
```

## [Practice Tunnel Circuit 03](https://bitbucket.org/osrf/subt/src/tunnel_circuit/subt_ign/worlds/tunnel_circuit_practice_03.tsv) (*length ≈ 5120m*):

![practice_world_03t.png](https://bitbucket.org/repo/8ze6Mjd/images/1848474484-practice_world_03t.png)

[Back to Getting Started](https://bitbucket.org/osrf/subt/wiki/documentation)