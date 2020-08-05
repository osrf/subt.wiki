Thirteen robot platforms are available, and more will be added over time. Currently available:
* 6 skid-steer UGVs
* 1 legged UGV
* 1 tracked UGV
* 5 UAVs

Each platform is available with different payload configurations. See the [API](https://github.com/osrf/subt/wiki/api) for detailed information including sensor specifications and ROS topics. 

The SubT Credit cost of each platform changes according to the sensor payloads present, as listed below.

The X1 and Explorer R2 (large UGVs) may carry UAVs for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial). A marsupial's cost is the sum of the two chosen robot platforms. See the robots list below for valid marsupial pairs.

You can get an incomplete list of the models in the SubT Tech Repo using the following `curl` command:

```
curl -k -X GET --url "https://fuel.ignitionrobotics.org/1.0/models?per_page=100&q=collections:SubT%20Tech%20Repo%26categories:Robots" | python -m json.tool
```

## X1: Large skid-steer UGV

The X1 UGV is available with the following payload configurations. Any X1 configuration including `EXPLORER_X1` may also carry a small UAV (X3 or MARBLE QAV500) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial).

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

The Explorer R2 UGV is available with the following payload configurations. Any Explorer R2 configuration may also carry a UAV (X3, X4, Explorer DS1, MARBLE QAV500, or CERBERUS M100) for [marsupial deployment](https://github.com/osrf/subt/wiki/Marsupial-tutorial).

![EXPLORER_R2_small.png](https://github.com/osrf/subt/wiki/images/explorer-r2.png)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_R2_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 0 | 470 |
| [#2](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_R2_SENSOR_CONFIG_2)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 12 | 520 |

## CERBERUS_ANYMAL_B: Large legged UGV

![CERBERUS_ANYmal_B_small.png](https://github.com/osrf/subt/wiki/images/cerberus-anymal-b.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_ANYMAL_B_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | QVGA RGBD camera | HD wide camera | IMU     | Gas detector |  | 0 | 435  |
| [#2](https://subtchallenge.world/openrobotics/models/CERBERUS_ANYMAL_B_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | QVGA RGBD camera | HD wide camera | IMU     | Gas detector |  | 12 | 485  |

## COSTAR_HUSKY: Large skid-steer UGV

![CoSTAR_Husky_small.png](https://github.com/osrf/subt/wiki/images/costar-husky.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/COSTAR_HUSKY_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | QVGA RGBD camera        | IMU        | Gas detector |  Front point lidar (40m)  |             | 0 | 335  |
| [#2](https://subtchallenge.world/openrobotics/models/COSTAR_HUSKY_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | QVGA RGBD camera        | IMU        | Gas detector |  Front point lidar (40m)  |             | 12 | 385  |

## MARBLE_HUSKY: Large skid-steer UGV

![MARBLE_Husky_small.png](https://github.com/osrf/subt/wiki/images/marble-husky.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 0 | 445  |
| [#2](https://subtchallenge.world/openrobotics/models/MARBLE_HUSKY_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 12 | 495  |

## MARBLE_HD2: Medium tracked UGV

![MARBLE_HD2_small.png](https://github.com/osrf/subt/wiki/images/marble-hd2.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_HD2_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 0 | 315  |
| [#2](https://subtchallenge.world/openrobotics/models/MARBLE_HD2_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | 2D long range (25m, 360-deg FOV) lidar | 2 x QVGA RGBD cameras | Gimballed VGA RGBD camera | IMU        | Gas detector | 12 | 365  |

## ROBOTIKA_KLOUBAK: Medium yaw-hinged skid-steer UGV

![Robotika_Kloubak_small.png](https://github.com/osrf/subt/wiki/images/robotika-kloubak.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/ROBOTIKA_KLOUBAK_SENSOR_CONFIG_1) |  2 x 2D long range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 2 x HD wide cameras | 2 x IMUs  | Gas detector |  | 0 | 290  |
| [#2](https://subtchallenge.world/openrobotics/models/ROBOTIKA_KLOUBAK_SENSOR_CONFIG_2) |  2 x 2D long range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 2 x HD wide cameras | 2 x IMUs  | Gas detector |  | 12 | 340  |

## ROBOTIKA_FREYJA: Small skid-steer UGV

![Robotika_Freyja_small.png](https://github.com/osrf/subt/wiki/images/robotika-freyja.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/ROBOTIKA_FREYJA_SENSOR_CONFIG_1) |  2 x 2D long range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 4 x VGA wide cameras | IMU  | Gas detector |  | 0 | 315  |
| [#2](https://subtchallenge.world/openrobotics/models/ROBOTIKA_FREYJA_SENSOR_CONFIG_2) |  2 x 2D long range (30m, 270-deg FOV) lidar  | 2 x VGA RGBD cameras | 4 x VGA wide cameras | IMU  | Gas detector |  | 6 | 340  |

## X2: Small skid-steer UGV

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

![x3-small.jpg](https://github.com/osrf/subt/wiki/images/x3-small.jpg)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
| [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%201) |                       | QVGA camera          | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 80   |
| [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%202) |                       | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 90   |
| [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%203) |                       | QVGA RGBD camera     | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 90   |
| [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%204) |                       | VGA RGBD camera      | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 100  |
| [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%205) |  | VGA RGBD camera | IMU   | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 0 | 110  |

## MARBLE_QAV500: Small UAV

![MARBLE_QAV500_small.png](https://github.com/osrf/subt/wiki/images/marble-qav500.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/MARBLE_QAV500_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  |  VGA RGBD camera | 2 x ToF depth cameras  | IMU | Gas detector | Air pressure sensor, Magnetometer |  0 | 200  |

## CERBERUS_M100: Medium UAV

![CERBERUS_M100_small.png](https://github.com/osrf/subt/wiki/images/cerberus-m100.png)

| Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|                       
| [#1](https://subtchallenge.world/openrobotics/models/CERBERUS_M100_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  |  HD wide camera | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 0 | 195  |

## EXPLORER_DS1: Medium UAV

![EXPLORER_DS1_small.png](https://github.com/osrf/subt/wiki/images/explorer-ds1.png)

|Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 |  Breadcrumbs | Cost |
|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|-----|
|[#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_DS1_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 3 x QVGA RGBD cameras   | IMU        | Gas detector |  Air pressure sensor, Magnetometer  |             | 0 | 230 |

## X4: Large UAV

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
