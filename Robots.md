Thirty-two robot platforms are available, and more will be added over time. Currently available:
* 11 wheeled UGVs
* 4 legged UGVs
* 5 tracked UGVs
* 12 multirotor UAVs

Each platform is available with different payload configurations. See the [API](https://github.com/osrf/subt/wiki/api) for detailed information including sensor specifications and ROS topics. 

The SubT Credit cost of each platform changes according to the sensor payloads present, as listed below.

The X1, R2, OzBot ATR, Karen, Allie, Jeanine, and Mike robots (large UGVs) may carry UAVs for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). A marsupial's cost is the sum of the two chosen robot platforms. See the robots list below for valid marsupial pairs.

You can get a complete list of the robot models in the SubT Tech Repo using the following `curl` command:

```
curl -k -X GET --url "https://fuel.ignitionrobotics.org/1.0/models?per_page=100&q=collections:SubT%20Tech%20Repo%26categories:Robots" | python -m json.tool
```

## X1: Large skid-steer UGV

The X1 UGV has 60-minute endurance and is available with the following payload configurations. 
Any X1 configuration including `EXPLORER_X1` may also carry a small UAV (X3, QAV500, Gagarin, RMF, Shafter, Pam, X500, Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted to a platform above the X1's sensors facing forward.

![x1-small.jpg](https://github.com/osrf/subt/wiki/images/x1-small.jpg)
                                                                                                    
| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 | Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%201)       | 2D short range (5m) lidar  | QVGA camera     | IMU        | Gas detector |                    |              | 0 | 270 |
| [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%202)       | 2D long range (30m) lidar   | HD camera      | IMU        | Gas detector |                    |              | 0 | 300 |
| [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%203)       | 3D medium range (100m) lidar | QVGA camera   | IMU        | Gas detector |                    |              | 0 | 320 |
| [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%204)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 0 | 370 |
| [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%205)       | HD camera             | HD camera            | IMU        | Gas detector |                    |              | 0 | 290 |
| [#6](https://subtchallenge.world/openrobotics/fuel/models/X1%20CONFIG%206)       | 3D long range (300m) lidar   |  HD camera         | IMU        | Gas detector |         Front point lidar (40m)           |       Rear point lidar (40m)       | 0 | 380 |
| [#7](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%207)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 12 | 420 |
| [#8](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%208)       | 3D medium range (100m) lidar | QVGA camera   | IMU        | Gas detector |                    |              | 12 | 370 |

## EXPLORER_X1: Large skid-steer UGV

![x1-small.jpg](https://github.com/osrf/subt/wiki/images/x1-small.jpg)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_X1_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 0 | 390 |
| [#2](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_X1_SENSOR_CONFIG_2)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 12 | 440 |

## EXPLORER_R2: Large roll-hinged skid-steer UGV

The Explorer R2 UGV has 90-minute endurance and is available with the following payload configurations. 
Any Explorer R2 configuration may also carry a UAV (X3, X4, DS1, QAV500, M100, Gagarin, RMF, Shafter, X500, Hovermap, Pam, or Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted on the silver platform facing backward.

![EXPLORER_R2_small.png](https://github.com/osrf/subt/wiki/images/explorer-r2.png)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_R2_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 0 | 235 |
| [#2](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_R2_SENSOR_CONFIG_2)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 12 | 260 |

## EXPLORER_R3: Large roll-hinged skid-steer UGV

The Explorer R3 UGV has 60-minute endurance and is available with the following payload configurations.

![EXPLORER_R3_small.png](https://github.com/osrf/subt/wiki/images/explorer-r3.png)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_R3_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 0 | 235 |
| [#2](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_R3_SENSOR_CONFIG_2)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 12 | 260 |

## CERBERUS_ANYMAL_B: Large legged UGV

The CERBERUS ANYmal B UGV has 70-minute endurance and is available with the following payload configurations.

![CERBERUS_ANYmal_B_small.png](https://github.com/osrf/subt/wiki/images/cerberus-anymal-b.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_ANYMAL_B_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | QVGA RGBD camera | HD wide camera | IMU     | Gas detector |  | 0 | 215  |
| [#2](https://subtchallenge.world/openrobotics/models/CERBERUS_ANYMAL_B_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | QVGA RGBD camera | HD wide camera | IMU     | Gas detector |  | 12 | 240  |

## CERBERUS_ANYMAL_C: Large legged UGV

The CERBERUS ANYmal C UGV has 71-minute endurance and is available with the following payload configurations.

![CERBERUS_ANYmal_C_small.png](https://github.com/osrf/subt/wiki/images/cerberus-anymal-c.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_ANYMAL_C_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  |  2 x 3D short range (30m) lidar | 7 x VGA cameras |  2 x IMUs     | Gas detector |  | 0 | 280  |
| [#2](https://subtchallenge.world/openrobotics/models/CERBERUS_ANYMAL_C_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  |  2 x 3D short range (30m) lidar | 7 x VGA cameras |  2 x IMUs     | Gas detector |  | 12 | 305  |

## CTU_CRAS_NORLAB_SPOT: Medium legged UGV

The CTU-CRAS-NORLAB Spot UGV has 90-minute endurance and is available with the following payload configurations.

![CTU_CRAS_NORLAB_Spot_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-spot.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_SPOT_SENSOR_CONFIG_1) |  3D medium range (50m) lidar  |  5 x HD cameras | 5 x depth cameras |  5 x monochrome cameras  | IMU | Gas detector | 0 | 255  |
| [#2](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_SPOT_SENSOR_CONFIG_1) |  3D medium range (50m) lidar  |  5 x HD cameras | 5 x depth cameras |  5 x monochrome cameras  | IMU | Gas detector | 12 | 280  |

## MARBLE_SPOT: Medium legged UGV

The MARBLE Spot UGV has 90-minute endurance and is available with the following payload configurations.

![MARBLE_Spot_small.png](https://github.com/osrf/subt/wiki/images/marble-spot.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_SPOT_SENSOR_CONFIG_1) |  3D medium range (50m) lidar  |  3 x HD cameras | 5 x depth cameras |  5 x monochrome cameras  | IMU | Gas detector | 0 | 240  |
| [#2](https://subtchallenge.world/openrobotics/models/MARBLE_SPOT_SENSOR_CONFIG_2) |  3D medium range (50m) lidar  |  3 x HD cameras | 5 x depth cameras |  5 x monochrome cameras  | IMU | Gas detector | 12 | 265  |

## CTU_CRAS_NORLAB_Lily: Medium legged UGV

The CTU-CRAS-NORLAB Lily hexapod UGV has 75-minute endurance and is available with the following payload configurations.

![CTU_CRAS_NORLAB_Lily_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-lily.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_LILY_SENSOR_CONFIG_1) |  3D medium range (50m) lidar  |  5 x HD cameras |  |   | IMU | Gas detector | 0 | 235  |
| [#2](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_LILY_SENSOR_CONFIG_1) |  3D medium range (50m) lidar  |  5 x HD cameras |  |   | IMU | Gas detector | 6 | 245  |

## CSIRO_DATA61_OZBOT_ATR: Large tracked UGV

The CSIRO Data61 OzBot ATR has 60-minute endurance and is available with the following payload configurations. 
Any CSIRO Data61 OzBot ATR configuration may also carry a UAV (X3, X4, DS1, QAV500, M100, Gagarin, RMF, Shafter, X500, Hovermap, Pam, or Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted on the rear platform facing backward.

![CSIRO_Data61_OzBot_ATR_small.png](https://github.com/osrf/subt/wiki/images/csiro-data61-ozbot-atr.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CSIRO_DATA61_OZBOT_ATR_SENSOR_CONFIG_1) |  Gimballed 3D medium range (100m) lidar  | 4 x HD cameras | IMU     | Gas detector |  |  | 0 | 235  |
| [#2](https://subtchallenge.world/openrobotics/models/CSIRO_DATA61_OZBOT_ATR_SENSOR_CONFIG_2) |  Gimballed 3D medium range (100m) lidar  | 4 x HD cameras | IMU     | Gas detector |  |  | 12 | 260  |

## COSTAR_HUSKY: Large skid-steer UGV

The CoSTAR Husky UGV has 60-minute endurance and is available with the following payload configurations.

![CoSTAR_Husky_small.png](https://github.com/osrf/subt/wiki/images/costar-husky.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/COSTAR_HUSKY_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | QVGA RGBD camera        | IMU        | Gas detector |  Front point lidar (40m)  |             | 0 | 165  |
| [#2](https://subtchallenge.world/openrobotics/models/COSTAR_HUSKY_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | QVGA RGBD camera        | IMU        | Gas detector |  Front point lidar (40m)  |             | 12 | 190  |

## MARBLE_HUSKY: Large skid-steer UGV

The MARBLE Husky UGV has 60-minute endurance and is available with the following payload configurations.

![MARBLE_Husky_small.png](https://github.com/osrf/subt/wiki/images/marble-husky.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 2D medium range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 0 | 220  |
| [#2](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 2D medium range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 12 | 245  |
| [#3](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_3) |  3D medium range (100m) lidar  | 2D medium range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera & thermal camera | IMU        | Gas detector | 0 | 230  |
| [#4](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_4) |  3D medium range (100m) lidar  | 2D medium range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera & thermal camera | IMU        | Gas detector | 12 | 255  |
| [#5](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_5) |  2 x 3D medium range (120m) lidar  | 2D medium range (25m, 360-deg FOV) lidar | 4 x HD cameras | 2 ToF cameras | IMU        | Gas detector | | 295  |

## CTU_CRAS_NORLAB_HUSKY: Large skid-steer UGV

The CTU-CRAS-NORLAB Husky UGV has 60-minute endurance and is available with the following payload configurations.

![CTU-CRAS-NORLAB_Husky_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-husky.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_HUSKY_SENSOR_CONFIG_1) |  3D medium range (120m) lidar  | VGA RGBD camera        | IMU        | Gas detector |  6 x HD cameras  |             | 0 | 225  |
| [#2](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_HUSKY_SENSOR_CONFIG_2) |  3D medium range (120m) lidar  | VGA RGBD camera        | IMU        | Gas detector |  6 x HD cameras  |             | 12 | 250  |

## CoRo_Karen: Large Ackermann steered UGV

The CoRo Karen UGV has 90-minute endurance and is available with the following payload configurations.
Any CoRo Karen configuration may also carry a small UAV (RMF, Pam, X500, or Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted on the sensor platform facing forward.

![CoRo_Karen_small.png](https://github.com/osrf/subt/wiki/images/coro-karen.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_KAREN_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | VGA camera | VGA RGBD camera | Thermal camera | IMU, air pressure sensor, magnetometer | Gas detector | 0 | 150  |
| [#2](https://subtchallenge.world/openrobotics/models/CORO_KAREN_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | VGA camera | VGA RGBD camera | Thermal camera | IMU, air pressure sensor, magnetometer | Gas detector | 12 | 175  |

## CoRo_Mike: Large skid-steer UGV

The CoRo Mike UGV has 60-minute endurance and is available with the following payload configurations.
Any CoRo Mike configuration may also carry a UAV (X3, X4, M100, Gagarin, RMF, Shafter, X500, Pam, or Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted on the sensor platform facing forward.

![CoRo_Mike_small.png](https://github.com/osrf/subt/wiki/images/coro-mike.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_MIKE_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 4 x HD cameras | VGA RGBD camera | Thermal camera | IMU, air pressure sensor, magnetometer | Gas detector | 0 | 140  |
| [#2](https://subtchallenge.world/openrobotics/models/CORO_MIKE_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 4 x HD cameras | VGA RGBD camera | Thermal camera | IMU, air pressure sensor, magnetometer | Gas detector | 12 | 165  |

## CoRo_Allie: Medium skid-steer UGV

The CoRo Allie UGV has 150-minute endurance and is available with the following payload configurations.
Any CoRo Allie configuration may also carry a small UAV (RMF, Pam, or Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted on the sensor platform facing forward.

![CoRo_Allie_small.png](https://github.com/osrf/subt/wiki/images/coro-allie.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_ALLIE_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 4 x HD cameras | VGA RGBD camera |  | IMU, air pressure sensor, magnetometer | Gas detector | 0 | 135  |
| [#2](https://subtchallenge.world/openrobotics/models/CORO_ALLIE_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 4 x HD cameras | VGA RGBD camera |  | IMU, air pressure sensor, magnetometer | Gas detector | 12 | 160  |

## CoRo_Jeanine: Medium skid-steer UGV

The CoRo Jeanine UGV has 60-minute endurance and is available with the following payload configurations.
Any CoRo Jeanine configuration may also carry a small UAV (RMF, Pam, or Crystal) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). The UAV is mounted on the sensor platform facing forward.

![CoRo_Jeanine_small.png](https://github.com/osrf/subt/wiki/images/coro-jeanine.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_JEANINE_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 4 x HD cameras | VGA RGBD camera |  | IMU, air pressure sensor, magnetometer | Gas detector | 0 | 135  |
| [#2](https://subtchallenge.world/openrobotics/models/CORO_JEANINE_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 4 x HD cameras | VGA RGBD camera |  | IMU, air pressure sensor, magnetometer | Gas detector | 12 | 160  |

## MARBLE_HD2: Medium tracked UGV

The MARBLE HD2 UGV has 60-minute endurance and is available with the following payload configurations.

![MARBLE_HD2_small.png](https://github.com/osrf/subt/wiki/images/marble-hd2.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_HD2_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 0 | 155  |
| [#2](https://subtchallenge.world/openrobotics/models/MARBLE_HD2_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 12 | 180  |
| [#3](https://subtchallenge.world/openrobotics/models/MARBLE_HD2_SENSOR_CONFIG_3) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera & thermal camera | IMU        | Gas detector | 0 | 165  |
| [#4](https://subtchallenge.world/openrobotics/models/MARBLE_HD2_SENSOR_CONFIG_4) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera & thermal camera | IMU        | Gas detector | 12 | 190  |

## CTU_CRAS_NORLAB_Marmotte: Medium tracked UGV

The CTU-CRAS-NORLAB Marmotte UGV has 60-minute endurance and is available with the following payload configurations.

![CTU-CRAS-NORLAB_Marmotte_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-marmotte.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_MARMOTTE_SENSOR_CONFIG_1) |  3D medium range (120m) lidar  | VGA RGBD camera        | IMU        | Gas detector |  6 x HD cameras  |             | 0 | 160  |
| [#2](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_MARMOTTE_SENSOR_CONFIG_2) |  3D medium range (120m) lidar  | VGA RGBD camera        | IMU        | Gas detector |  6 x HD cameras  |             | 12 | 185  |

## CSIRO_DATA61_DTR: Medium tracked UGV

The CSIRO Data61 DTR UGV has 112-minute endurance and is available with the following payload configurations.

![CSIRO_Data61_DTR_small.png](https://github.com/osrf/subt/wiki/images/csiro-data61-dtr.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CSIRO_DATA61_DTR_SENSOR_CONFIG_1) |  Gimballed 3D medium range (100m) lidar  | 4 x HD cameras | IMU     | Gas detector |  |  | 0 | 135  |
| [#2](https://subtchallenge.world/openrobotics/models/CSIRO_DATA61_DTR_SENSOR_CONFIG_2) |  Gimballed 3D medium range (100m) lidar  | 4 x HD cameras | IMU     | Gas detector |  |  | 12 | 160  |

## CTU_CRAS_NORLAB_ABSOLEM: Medium tracked UGV with flippers

The CTU-CRAS-NORLAB Absolem UGV has 120-minute endurance and is available with the following payload configurations.

![CTU-CRAS-NORLAB_Absolem_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-absolem.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_1) |  Gimballed 2D medium range (50m) lidar  | VGA RGBD camera | 6 x HD cameras | IMU        | Gas detector |  | 0 | 155  |
| [#2](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_2) |  Gimballed 2D medium range (50m) lidar  | VGA RGBD camera | 6 x HD cameras | IMU        | Gas detector |  | 12 | 180  |
| [#3](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_3) |  3D medium range (50m) lidar  | 4 x point LIDARs | 6 x HD cameras | IMU        | Gas detector |  | 0 | 150  |
| [#4](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_4) |  3D medium range (50m) lidar  | 4 x point LIDARs | 6 x HD cameras | IMU        | Gas detector |  | 12 | 175  |
| [#5](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_5) |  3D medium range (50m) lidar  | 4 x point LIDARs | 6 x HD cameras | IMU        | Gas detector | Thermal camera | 12 | 185  |
| [#6](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_6) |  3D medium range (50m) lidar  | 4 x point LIDARs | 5 x HD cameras | IMU        | Gas detector |  | 0 | 145  |
| [#7](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_7) |  3D medium range (50m) lidar  | 4 x point LIDARs | 5 x HD cameras | IMU        | Gas detector |  | 12 | 170  |
| [#8](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_ABSOLEM_SENSOR_CONFIG_8) |  3D medium range (50m) lidar  | 4 x point LIDARs | 5 x HD cameras | IMU        | Gas detector | Thermal camera | 12 | 180  |

## CTU_CRAS_NORLAB_MARV: Medium tracked UGV with flippers

The CTU-CRAS-NORLAB MARV UGV has 90-minute endurance and is available with the following payload configurations.

![CTU-CRAS-NORLAB_MARV_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-marv.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_MARV_SENSOR_CONFIG_1) |  3D medium range (50m) lidar  | 7 x HD cameras  | 4 x point lidars | IMU        | Gas detector |  | 0 | 215  |
| [#2](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_MARV_SENSOR_CONFIG_2) |  3D medium range (50m) lidar  | 7 x HD cameras  | 4 x point lidars | IMU        | Gas detector |  | 12 | 240  |
| [#3](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_MARV_SENSOR_CONFIG_3) |  3D medium range (50m) lidar  | 7 x HD cameras  | 4 x point lidars | IMU        | Gas detector | Thermal camera | 0 | 225  |
| [#4](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_MARV_SENSOR_CONFIG_4) |  3D medium range (50m) lidar  | 7 x HD cameras  | 4 x point lidars | IMU        | Gas detector | Thermal camera | 12 | 250  |

## ROBOTIKA_KLOUBAK: Medium yaw-hinged skid-steer UGV

The Robotika Kloubak UGV has 90-minute endurance and is available with the following payload configurations.

![Robotika_Kloubak_small.png](https://github.com/osrf/subt/wiki/images/robotika-kloubak.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/ROBOTIKA_KLOUBAK_SENSOR_CONFIG_1) |  2 x 2D medium range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 2 x HD wide cameras | 2 x IMUs  | Gas detector |  | 0 | 145  |
| [#2](https://subtchallenge.world/openrobotics/models/ROBOTIKA_KLOUBAK_SENSOR_CONFIG_2) |  2 x 2D medium range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 2 x HD wide cameras | 2 x IMUs  | Gas detector |  | 12 | 170  |
| [#3](https://subtchallenge.world/openrobotics/models/ROBOTIKA_KLOUBAK_SENSOR_CONFIG_3) |  2 x 2D medium range (30m, 270-deg FOV) lidar  | 4 x VGA RGBD cameras | 2 x HD cameras | 2 x IMUs  | Gas detector |  | 0 | 160  |

## ROBOTIKA_FREYJA: Small skid-steer UGV

The Robotika Freyja UGV has 240-minute endurance and is available with the following payload configurations.

![Robotika_Freyja_small.png](https://github.com/osrf/subt/wiki/images/robotika-freyja.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/ROBOTIKA_FREYJA_SENSOR_CONFIG_1) |  2 x 2D long range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 4 x VGA wide cameras | IMU  | Gas detector |  | 0 | 155  |
| [#2](https://subtchallenge.world/openrobotics/models/ROBOTIKA_FREYJA_SENSOR_CONFIG_2) |  2 x 2D long range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 4 x VGA wide cameras | IMU  | Gas detector |  | 6 | 170  |

## CoRo_Rocky: Small wheeled UGV

The CoRo Rocky UGV has 175-minute endurance and is available with the following payload configurations.

![CoRo_Rocky_small.png](https://github.com/osrf/subt/wiki/images/coro-rocky.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_ROCKY_SENSOR_CONFIG_1) |   | 4 x HD cameras | VGA RGBD camera |  IMU | air pressure sensor, magnetometer | Gas detector | 0 | 100  |
| [#2](https://subtchallenge.world/openrobotics/models/CORO_ROCKY_SENSOR_CONFIG_2) |   | 4 x HD cameras | VGA RGBD camera |  IMU | air pressure sensor, magnetometer | Gas detector | 6 | 110  |
| [#3](https://subtchallenge.world/openrobotics/models/CORO_ROCKY_SENSOR_CONFIG_3) | 2D medium range lidar  | 4 x HD cameras | VGA RGBD camera |  IMU | air pressure sensor, magnetometer | Gas detector | 0 | 115  |

## X2: Small skid-steer UGV

The X2 UGV has 60-minute endurance and is available with the following payload configurations.

![x2-small.jpg](https://github.com/osrf/subt/wiki/images/x2-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%201)       | 2D short range (5m) lidar  | QVGA camera     | IMU        | Gas detector |                    |              | 0 | 150  |
| [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%202)       | 2D short range (5m) lidar  | HD camera       | IMU        | Gas detector |                    |              | 0 | 160  |
| [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%203)       | 2D long range (30m) lidar   | QVGA camera    | IMU        | Gas detector |                    |              | 0 | 170  |
| [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%204)       | 2D long range (30m) lidar   | HD camera      | IMU        | Gas detector |                    |              | 0 | 180  |
| [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%205)       | HD camera             | HD camera            | IMU        | Gas detector |                    |              | 0 | 170  |
| [#6](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%206)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 0 | 250  |
| [#7](https://subtchallenge.world/openrobotics/fuel/models/X2%20CONFIG%207)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |           Front point lidar (40m)         |       Rear point lidar (40m)       | 0 | 260  |
| [#8](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%208)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 6 | 275  |
| [#9](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%209)       | 2D long range (30m) lidar   | HD camera      | IMU        | Gas detector |                    |              | 6 | 205  |

## ROBOTIKA_X2: Small skid-steer UGV

![x2-small.jpg](https://github.com/osrf/subt/wiki/images/x2-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://subtchallenge.world/openrobotics/fuel/models/ROBOTIKA_X2_SENSOR_CONFIG_1)       |  2D long range (30m) lidar  |   VGA RGBD camera   | IMU        | Gas detector |                    |              | 0 | 190  |

## SSCI_X2: Small skid-steer UGV

![x2-small.jpg](https://github.com/osrf/subt/wiki/images/x2-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://subtchallenge.world/openrobotics/fuel/models/SSCI_X2_SENSOR_CONFIG_1)       |  2D long range (25m, 360-deg FOV) lidar  |  2 x VGA RGBD cameras   | IMU        | Gas detector |   Upward point lidar (40m)  |              | 0 | 230  |

## SOPHISTICATED_ENGINEERING_X2: Small skid-steer UGV

![x2-small.jpg](https://github.com/osrf/subt/wiki/images/x2-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://subtchallenge.world/openrobotics/fuel/models/SOPHISTICATED_ENGINEERING_X2_SENSOR_CONFIG_1)       |  HD wide camera  |  HD wide camera   | IMU        | Gas detector |         |              | 0 | 180  |


## X3: Small UAV

The X3 UAV has 20-minute endurance and is available with the following payload configurations.

![x3-small.jpg](https://github.com/osrf/subt/wiki/images/x3-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%201) |                       | QVGA camera          | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 80   |
| [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%202) |                       | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 90   |
| [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%203) |                       | QVGA RGBD camera     | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 90   |
| [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%204) |                       | VGA RGBD camera      | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 100  |
| [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%205) |  | VGA RGBD camera | IMU   | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 0 | 110  |

## MARBLE_QAV500: Small UAV

The MARBLE QAV500 UAV has 10-minute endurance and is available with the following payload configurations.

![MARBLE_QAV500_small.png](https://github.com/osrf/subt/wiki/images/marble-qav500.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_QAV500_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  |  VGA RGBD camera | 2 x ToF depth cameras  | IMU | Gas detector | Air pressure sensor, Magnetometer |  0 | 100  |

## CoRo_Crystal: Small UAV

The CoRo Crystal UAV has 10-minute endurance and is available with the following payload configurations.

![CoRo_Crystal_small.png](https://github.com/osrf/subt/wiki/images/coro-crystal.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_CRYSTAL_SENSOR_CONFIG_1) |  point lidar  |  VGA RGBD camera | HD camera  | IMU | Gas detector | Air pressure sensor, Magnetometer |  0 | 65  |

## CERBERUS_Gagarin: Small Collision-Tolerant UAV

The CERBERUS Gagarin UAV has 5-minute endurance and is available with the following payload configurations.

![CERBERUS_Gagarin_small.png](https://github.com/osrf/subt/wiki/images/cerberus-gagarin.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_GAGARIN_SENSOR_CONFIG_1) |  3D medium range (120m) lidar  |  HD camera | ToF depth camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 0 | 115  |

## CERBERUS_RMF: Small Collision-Tolerant UAV

The CERBERUS RMF UAV has 10-minute endurance and is available with the following payload configurations.

![CERBERUS_RMF_small.png](https://github.com/osrf/subt/wiki/images/cerberus-rmf.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_RMF_SENSOR_CONFIG_1) |  4 x ToF lidars | 2 x VGA cameras | IMU | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 55  |

## CERBERUS_M100: Medium UAV

The CERBERUS M100 UAV has 8-minute endurance and is available with the following payload configurations.

![CERBERUS_M100_small.png](https://github.com/osrf/subt/wiki/images/cerberus-m100.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_M100_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  |  HD wide camera | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 95  |
| [#2](https://subtchallenge.world/openrobotics/models/CERBERUS_M100_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  |  HD wide camera | IMU        | Gas detector | Air pressure sensor, Magnetometer | Thermal camera  | 0 | 105  |

## CoSTAR_Shafter: Medium UAV

The CoSTAR Shafter UAV has 10-minute endurance and is available with the following payload configurations.

![CoSTAR_Shafter_small.png](https://github.com/osrf/subt/wiki/images/costar-shafter.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/COSTAR_SHAFTER_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | VGA RGBD camera | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 110  |

## CoRo_Pam: Medium UAV

The CoRo Pam UAV has 19-minute endurance and is available with the following payload configurations.

![CoRo_Pam_small.png](https://github.com/osrf/subt/wiki/images/coro-pam.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CORO_PAM_SENSOR_CONFIG_1) |  3 x VGA RGBD cameras  | 2 x point LIDARs | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 70  |

## CTU_CRAS_NORLAB_X500: Medium UAV

The CTU-CRAS-NORLAB X500 UAV has 25-minute endurance and is available with the following payload configurations.

![CTU_X500_small.png](https://github.com/osrf/subt/wiki/images/ctu-cras-norlab-x500.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CTU_CRAS_NORLAB_X500_SENSOR_CONFIG_1) |  3D short range (50m) lidar  | 2 x VGA RGBD cameras | HD camera | IMU        | Gas detector | Air pressure sensor, Magnetometer | 0 | 135  |

## EMESENT_HOVERMAP: Medium UAV

The Emesent Hovermap UAV has 20-minute endurance and is available with the following payload configurations.

![EMESENT_Hovermap_small.png](https://github.com/osrf/subt/wiki/images/emesent-hovermap.png)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EMESENT_HOVERMAP_SENSOR_CONFIG_1)       | Gimballed 3D medium range (100m) lidar   | VGA camera   | IMU        | Gas detector |  Air pressure sensor, Magnetometer  |             | 0 | 110 |

## EXPLORER_DS1: Medium UAV

The Explorer DS1 UAV has 10-minute endurance and is available with the following payload configurations.

![EXPLORER_DS1_small.png](https://github.com/osrf/subt/wiki/images/explorer-ds1.png)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_DS1_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 3 x VGA RGBD cameras   | IMU        | Gas detector |  Air pressure sensor, Magnetometer  |             | 0 | 115 |

## X4: Large UAV

The X4 UAV has 20-minute endurance and is available with the following payload configurations.

![x4-small.jpg](https://github.com/osrf/subt/wiki/images/x4-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%201) |                       | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 130  |
| [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%202) |                       | QVGA RGBD camera     | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 130  |
| [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%203) | 2D short range (5m) lidar  | QVGA camera          | IMU   | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 130  |
| [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%204) | 2D long range (30m) lidar   | HD camera            | IMU  | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 160  |
| [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%205) | HD camera             | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 150  |
| [#6](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%206) |  | QVGA RGBD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 0 | 140  |

## SOPHISTICATED_ENGINEERING_X4: Large UAV

![x4-small.jpg](https://github.com/osrf/subt/wiki/images/x4-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|     
| [#1](https://subtchallenge.world/openrobotics/fuel/models/SOPHISTICATED_ENGINEERING_X4_SENSOR_CONFIG_1) | HD wide camera | HD wide camera | IMU  | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 160  |                                                                                                 

## SSCI_X4: Large UAV

![x4-small.jpg](https://github.com/osrf/subt/wiki/images/x4-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://subtchallenge.world/openrobotics/fuel/models/SSCI_X4_SENSOR_CONFIG_1) | 3D medium range (100m) lidar | HD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 0 | 200  |   
| [#2](https://subtchallenge.world/openrobotics/fuel/models/SSCI_X4_SENSOR_CONFIG_2) | 2D long range (25m, 360-deg FOV) lidar | VGA RGBD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 0 | 185  |  
