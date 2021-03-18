Each class contains list of available task types. The table contains extra initialization parameters and their description.

| Class | Type | Extra parameters |
|---|---|---|
| General | PBR_general_pump | `'min_od': int` - lowed OD bound,<br>`'max_od': int` - upper OD bound,<br>`'device_id': str` - ID of target device,<br>`'measure_all_task_id': str` - associated measurement task,<br>`'pump_on_command': dict`- command to turn on pump,<br>`'pump_off_command': dict` - command to turn off pump | |
|  | measure_all_desync | `'device_id': str` - ID of target device,<br>`'frequency_to_commands': {int: commands}` -  | |
|  | periodic_regime | | |
| PSI | PBR_measure_all |  |  |
|  | GAS_measure_all |  |  |
|  | GMS_measure_all |  |  |
| MettlerToledo | Balance_measure_weight |  |  |
| SEDtronic | U1W_TVSL_measure_all |  |  |
|  | TH_IB2_measure_all |  |  |

We refer to [intergration test](https://github.com/SmartBioTech/DeviceControl/blob/master/tests/test_integration.py) for examples of tasks on `test` device.