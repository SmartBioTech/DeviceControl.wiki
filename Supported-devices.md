Each class contains list of available device types with link to their implementation. There can be found command interpreter with particular command `ID`s and documentation of individual commands. The table also contains extra initialization parameters (if applicable).

<table>
  <tr>
    <td>Class</td>
    <td colspan="3">PSI</td>
    <td>Phenometrics</td>
    <td colspan="2">SEDtronic</td>
    <td>MettlerToledo</td>
  </tr>
  <tr>
    <td>Type</td>
    <td>[PBR](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/PSI/java/classes/PBR.py)</td>
    <td>[GAS](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/PSI/java/classes/GAS.py)</td>
    <td>[GMS](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/PSI/java/classes/GMS.py)</td>
    <td>[PBR](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/Phenometrics/classes/PBR.py)</td>
    <td>[TH_IB2](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/SEDtronic/classes/TH_IB2.py)</td>
    <td>[U1W_TVSL](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/SEDtronic/classes/U1W_TVSL.py)</td>
    <td>[SICS](https://github.com/SmartBioTech/DeviceControl/blob/e2e169849766b1eba045e4b24f05b9937edb9e3d/app/workspace/devices/MettlerToledo/classes/SICS.py)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td></td>
    <td></td>
    <td></td>
    <td>`host_port`,<br> `encryption_key`</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

In addition to enumerated classes, there is an extra class called `test` which mimics class `PSI` (supports the same devices and commands) by implementing a virtual deice for testing.