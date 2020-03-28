To make DeviceControl as agile as possible, users have the option to implement additional Device Packages. DeviceControl can then use these implementations to communicate with new device types. 

All of these implementations are to be placed within the `custom/devices`. A `Python` package with the following structure is expected:

```
|- custom
|   |-- devices
|   |   |--<your-package>
|   |   |   |--<your-files-or whole packages>
|   |   |   |-- __init__.py
```