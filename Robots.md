Four robot platforms are available at the time of the SubT kickoff in September 2018. The number of available robots will grow over time. Two of these four robots are skid-steer UGVs and the remaining two are UAVs.

Each platform is available with 4 to 6 different sensor configurations. Notice that all the configurations have a Gas detector; which returns true when the robot is in a room that is emitting gas.

The credit value of each platform changes according to the sensor payloads present, as listed below.

## X1: Large skid-steer UGV

![x1-small.jpg](https://github.com/osrf/subt/wiki/images/x1-small.jpg)
                                                                                                    
| Platform | Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 | Cost |
|----------|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|
|    X1   | [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%201)       | 2D short range (5m) lidar  | QVGA camera     | IMU        | Gas detector |                    |              | 270 |
|    X1   | [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%202)       | 2D long range (30m) lidar   | HD camera      | IMU        | Gas detector |                    |              | 300 |
|    X1   | [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%203)       | 3D medium range (100m) lidar | QVGA camera   | IMU        | Gas detector |                    |              | 320 |
|    X1   | [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%204)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 370 |
|    X1   | [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%205)       | HD camera             | HD camera            | IMU        | Gas detector |                    |              | 290 |
|     X1  | [#6](https://subtchallenge.world/openrobotics/fuel/models/X1%20CONFIG%206)       | 3D long range (300m) lidar   |  HD camera         | IMU        | Gas detector |         Front point lidar (40m)           |       Rear point lidar (40m)       | 380 |
|    X1(coming soon)   | [#7](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%207)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 420 |
|    X1(coming soon)   | [#8](https://app.ignitionrobotics.org/openrobotics/fuel/models/X1%20Config%208)       | 3D medium range (100m) lidar | QVGA camera   | IMU        | Gas detector |                    |              | 370 |
| EXPLORER_X1  | [#1](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_X1_SENSOR_CONFIG_1)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 390 |
| EXPLORER_X1(coming soon)  | [#2](https://www.subtchallenge.world/openrobotics/fuel/models/EXPLORER_X1_SENSOR_CONFIG_2)       | 3D medium range (100m) lidar   | 4 x QVGA RGBD cameras   | IMU        | Gas detector |               |             | 440 |


## HUSKY: Large skid-steer UGV

![CoSTAR_Husky_small.png](https://github.com/osrf/subt/wiki/images/costar-husky.png)

| Platform | Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 | Cost |
|----------|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|                       
| COSTAR_HUSKY | [#1](https://subtchallenge.world/openrobotics/models/COSTAR_HUSKY_SENSOR_CONFIG_1) |  3D medium range (100m) lidar  | QVGA RGBD camera        | IMU        | Gas detector |  Front point lidar (40m)  |             | 335  |
| COSTAR_HUSKY(coming soon) | [#2](https://subtchallenge.world/openrobotics/models/COSTAR_HUSKY_SENSOR_CONFIG_2) |  3D medium range (100m) lidar  | QVGA RGBD camera        | IMU        | Gas detector |  Front point lidar (40m)  |             | 385  |


## X2: Small skid-steer UGV

![x2-small.jpg](https://github.com/osrf/subt/wiki/images/x2-small.jpg)

| Platform | Configuration  | Payload 1             | Payload 2            | Payload 3    | Payload 4           | Payload 5    | Payload 6 | Cost |
|----------|---------------------------------------------------------------------------------------|-----------------------|----------------------|------------|--------------|--------------------|--------------|-----|
|   X2    | [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%201)       | 2D short range (5m) lidar  | QVGA camera     | IMU        | Gas detector |                    |              | 150  |
|   X2    | [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%202)       | 2D short range (5m) lidar  | HD camera       | IMU        | Gas detector |                    |              | 160  |
|   X2    | [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%203)       | 2D long range (30m) lidar   | QVGA camera    | IMU        | Gas detector |                    |              | 170  |
|   X2    | [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%204)       | 2D long range (30m) lidar   | HD camera      | IMU        | Gas detector |                    |              | 180  |
|   X2    | [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%205)       | HD camera             | HD camera            | IMU        | Gas detector |                    |              | 170  |
|   X2    | [#6](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%206)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 250  |
|   X2    | [#7](https://subtchallenge.world/openrobotics/fuel/models/X2%20CONFIG%207)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |           Front point lidar (40m)         |       Rear point lidar (40m)       | 260  |
|   X2(coming soon)    | [#8](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%208)       | 3D long range (300m) lidar   | HD camera     | IMU        | Gas detector |                    |              | 275  |
|   X2(coming soon)    | [#9](https://app.ignitionrobotics.org/openrobotics/fuel/models/X2%20Config%209)       | 2D long range (30m) lidar   | HD camera      | IMU        | Gas detector |                    |              | 205  |
|   ROBOTIKA_X2    | [#1](https://subtchallenge.world/openrobotics/fuel/models/ROBOTIKA_X2_SENSOR_CONFIG_1)       |  2D long range (30m) lidar  |   640x360 RGBD camera   | IMU        | Gas detector |                    |              | 190  |
|   SSCI_X2    | [#1](https://subtchallenge.world/openrobotics/fuel/models/SSCI_X2_SENSOR_CONFIG_1)       |  2D long range (25m, 360-deg FOV) lidar  |  2 x VGA RGBD cameras   | IMU        | Gas detector |   Upward point lidar (40m)  |              | 230  |
|   SOPHISTICATED_ENGINEERING_X2    | [#1](https://subtchallenge.world/openrobotics/fuel/models/SOPHISTICATED_ENGINEERING_X2_SENSOR_CONFIG_1)       |  wide-FOV HD camera  |  wide-FOV HD camera   | IMU        | Gas detector |         |              | 180  |
| **X3** *Small UAV* ![x3-small.jpg](https://github.com/osrf/subt/wiki/images/x3-small.jpg)                                                                                                   |
|   X3    | [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%201) |                       | QVGA camera          | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 80   |
|   X3    | [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%202) |                       | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 90   |
|   X3    | [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%203) |                       | QVGA RGBD camera     | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 90   |
|   X3    | [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%204) |                       | VGA RGBD camera      | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 100  |
|   X3    | [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X3%20UAV%20Config%205) |  | VGA RGBD camera | IMU   | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 110  |
| **X4** *Large UAV* ![x4-small.jpg](https://github.com/osrf/subt/wiki/images/x4-small.jpg)                                                                                                    |
|   X4    | [#1](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%201) |                       | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 130  |
|   X4    | [#2](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%202) |                       | QVGA RGBD camera     | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 130  |
|   X4    | [#3](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%203) | 2D short range (5m) lidar  | QVGA camera          | IMU   | Gas detector | Air pressure sensor, Magnetometer |  | 130  |
|   X4    | [#4](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%204) | 2D long range (30m) lidar   | HD camera            | IMU  | Gas detector | Air pressure sensor, Magnetometer |  | 160  |
|   X4    | [#5](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%205) | HD camera             | HD camera            | IMU        | Gas detector | Air pressure sensor, Magnetometer |  | 150  |
|   X4    | [#6](https://app.ignitionrobotics.org/openrobotics/fuel/models/X4%20UAV%20Config%206) |  | QVGA RGBD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 140  |     
|   SOPHISTICATED_ENGINEERING_X4    | [#1](https://subtchallenge.world/openrobotics/fuel/models/SOPHISTICATED_ENGINEERING_X4_SENSOR_CONFIG_1) | wide-FOV HD camera | wide-FOV HD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer |  | 160  |                                                                                                 |
|   SSCI_X4    | [#1](https://subtchallenge.world/openrobotics/fuel/models/SSCI_X4_SENSOR_CONFIG_1) | 3D medium range (100m) lidar | HD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 200  |   
|   SSCI_X4    | [#2](https://subtchallenge.world/openrobotics/fuel/models/SSCI_X4_SENSOR_CONFIG_2) | 2D long range (25m, 360-deg FOV) lidar | VGA RGBD camera | IMU  | Gas detector | Air pressure sensor, Magnetometer | 2 x long range (40m) point lidars (top and bottom) | 185  |  
