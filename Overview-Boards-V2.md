# Overview

| Boardnumber | Location          | M9N GNSS | IMU         | static pressure | dynamic pressure | comment                                      |
|-------------|-------------------|----------|-------------|-----------------|------------------|----------------------------------------------|
| 1           | Klaus             | yes      | yes         | yes             | yes              |      lab tests at home                                        |
| 2           | Klaus             | no       | yes         | yes             | yes              |      field-test ASK21 D-9181                                        |
| 3           | Florian -> Max    | yes      | yes         | yes             | yes              |                                              |
| 4           | Florian -> Max    | no       | no          | no              | no               |                                              |
| 5           | Florian           | no       | yes         | yes             | yes              |                                              |
| 6           | Florian           | no       | (yes) later | (yes) later     | (yes) later      | powersupply testing -> completion afterwards |
| 7           | Florian -> Stefan | yes      | yes         | yes             | yes              |                                              |
| 8           | Florian -> Horst  | yes      | yes         | yes             | yes              |                                              |
| 9           | Florian -> Horst  | yes      | yes         | yes             | yes              |                                              |
| 10          | Florian -> Horst  | yes      | yes         | yes             | yes              |                                              |

# Modifcations

This section provides an overview over which modifictions are applied to the prototypboards

| Boardnumber | Mod1 CANBus | Mod2 | Mod3 | Mod4 |
|-------------|-------------|------|------|------|
| 1           | ?           | no   | no   | no   |
| 2           | ?           | no   | no   | no   |
| 3           | no          | no   | no   | no   |
| 4           | no          | no   | no   | no   |
| 5           | no          | no   | no   | no   |
| 6           | no          | no   | no   | no   |
| 7           | no          | no   | no   | no   |
| 8           | yes         | no   | no   | no   |
| 9           | yes         | no   | no   | no   |
| 10          | yes         | no   | no   | no   |

## Mod 1 CANBus

Pins of the CAN connector were swapped in V2 to get the differential signal on a single twisted pair in a standard Ethernet cable. This Mod revereses this modification such that the sensor is compatible with "old" hardware


    