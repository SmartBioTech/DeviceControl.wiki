Each class contains list of available device types with link to their implementation. There can be found command interpreter with particular command `ID`s and documentation of individual commands. The table also contains extra initialisation parameters (if applicable).

| Class | Type | Extra |
|---|---|---|
PSI | [PBR](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/PSI/java/classes/PBR.py#L8) | |
| | [GAS](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/PSI/java/classes/GAS.py#L7) | |
| | [GMS](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/PSI/java/classes/GMS.py#L7) | |
| Phenometrics | [PBR](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/Phenometrics/classes/PBR.py#L61) | `host_port: str`,<br> `encryption_key: str` |
| SEDtronic | [TH_IB2](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/SEDtronic/classes/TH_IB2.py#L9) | | 
| | [U1W_TVSL](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/SEDtronic/classes/U1W_TVSL.py#L9) | |
| MettlerToledo | [SICS](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/MettlerToledo/classes/SICS.py#L9) | 

In addition to enumerated classes, there is an extra class called `test` which mimics class `PSI` (supports the same devices and commands) by implementing a virtual deice for testing. We refer to [integration test](https://github.com/SmartBioTech/DeviceControl/blob/master/tests/test_integration.py) for examples of initialisation of `test` devices.