This document contains the CAN IDs for the 2023 robot. The CAN IDs are broken down into subsections in the following manner:

# Master Devices - CAN IDs 0-9
* RoboRio: CANID - 1
* Power Distribution Hub: short-form name - PDH, CANID - 5
* Pneumatic Hub: short-form name - PH, CANID - 7

# Drive System - CAN IDs 10-29
## SparkMAX Motor Controllers
### Front Left
* Drive Motor Controller: Short-form name - FLD, CANID - 10
* Angle Motor Controller: Short-form name - FLA, CANID - 11

### Front Right
* Drive Motor Controller: Short-form name - FRD, CANID - 13
* Angle Motor Controller: Short-form name - FRA, CANID - 14

### Back Left
* Drive Motor Controller: Short-form name - BLD, CANID - 16
* Angle Motor Controller: Short-form name - BLA, CANID - 17

### Back Right
* Drive Motor Controller: Short-form name - BRD, CANID - 19
* Angle Motor Controller: Short-form name - BRA, CANID - 20

## CanCoders
### Front Left
* Front Left Encoder: Short-form name - FLE, CANID - 12
### Front Right
* Front Right Encoder: Short-form name - FRE, CANID - 15
### Back Left
* Back Left Encoder: Short-form name - BLE, CANID - 18
### Back Right
* Back Right Encoder: Short-form name - BRE, CANID - 21

# Auxiliary Devices - CAN IDs 30-39
* Pigeon: CANID - 30
* CanLogger
* Other

# SubSystems - CAN IDs 40+
* Motor Controllers
* Falcons
* Sensors
----------------------------------------------
**CompBot**
* Pivot Left Motor - CANID 40
* Pivot Right Motor - CANID 42
* Telescopic TalonFX (Falcon) - CANID 45
* Tosser Motor - CANID 50
* Main Intake Motor - CANID 55
* Second Intake Motor - CANID 60
* Spin Intake Motor - CANID 62

**BabyCakes**
* Pivot Motor - CANID 40
* Telescopic TalonFX (Falcon) - CANID 45
* Tosser Motor - CANID 50
* Main Intake Motor - CANID 53
* Second Intake Motor - CANID 54
* Spin Intake Motor - CANID 55


