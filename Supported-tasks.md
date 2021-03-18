Each class contains list of available task types. The table contains extra initialization parameters and their description.

| Class | Type | Extra parameters |
|---|---|---|
| General | PBR_general_pump | `'min_od': int` - lowed OD bound,<br>`'max_od': int` - upper OD bound,<br>`'device_id': str` - ID of target device,<br>`'measure_all_task_id': str` - associated measurement task,<br>`'pump_on_command': dict`- command to turn on pump,<br>`'pump_off_command': dict` - command to turn off pump | 
|  | measure_all_desync | `'device_id': str` - ID of target device,<br>`'frequency_to_commands': {int: commands}` - commands executed in given time period | Asynchronous periodical measurement of chosen variables. It is necessary to provide a dictionary, where for each time period particular variables are given<br>      -> `{time_period_1: {"variable_X": command_X, "variable_Y": command_Y, ...},`<br>          `time_period_2: {"variable_Z": command_Z, "variable_W": command_W, ...},`<br>`          ...}` | 
|  | periodic_regime | `'device_id': str` - ID of target device,<br>`'intervals': [int]` - list of time periods,<br>`'commands': [commands]` - list of commands to be executed for each period |
| PSI | PBR_measure_all | `'device_id': str` - ID of target device,<br>`'sleep_period': float` - measurement period,<br>`'max_outliers': int` - maximum number of outliers on row,<br>`'pump_id': int` - control pump ID,<br>`'lower_tol': int` - lower outlier tolerance,<br>`'upper_tol': int` - upper  outlier tolerance,<br>`'od_attribute': int` - OD channel to be used |
|  | GAS_measure_all | `'device_id': str` - ID of target device,<br>`'sleep_period': float` - measurement period |
|  | GMS_measure_all | `'device_id': str` - ID of target device,<br>`'sleep_period': float` - measurement period |
| MettlerToledo | Balance_measure_weight | `'device_id': str` - ID of target device,<br>`'sleep_period': float` - measurement period |
| SEDtronic | U1W_TVSL_measure_all | `'device_id': str` - ID of target device,<br>`'sleep_period': float` - measurement period |
|  | TH_IB2_measure_all | `'device_id': str` - ID of target device,<br>`'sleep_period': float` - measurement period |

We refer to [integration test](https://github.com/SmartBioTech/DeviceControl/blob/master/tests/test_integration.py) for examples of tasks on `test` device.
