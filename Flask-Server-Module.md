## Device Initiation

To initiate new device, a `POST` request to `http://<ip>:5000/device` with valid `JSON` data must be made.

```http
POST http://<ip>:5000/device
Content-Type: application/json

{
  "device_id": "<unique device id>",
  "device_class": "<target device class>",
  "address": "<target address>",
  "additional_parameter": "<parameter>"
}

###
```
All requests must provide a unique `device_id`, a valid `device_class` and an `address` on which DeviceControl can find the device. 

Furthermore, certain Device Classes may require multiple additional parameters to be passed in the POST request in order for the Device to initiate and function properly. Always check the documentation for the targeted Device Class in order to prevent errors. 

If the device was successfully initiated, a response code of 200 will be received.
If you received 400 as a response code, there was a problem with your request. You can check `device_control.log` located in the root of the repository in order to check for further hints about the error.

## Task Initiation

To initiate a certain task, a `POST` request to `http://<ip>:5000/task` with valid `JSON` data must be made.

```http
POST http://<ip>:5000/task
Content-Type: application/json

{
  "task_id": "<unique task id>",
  "task_class": "<target task class>",
  "additional_parameter": "<parameter>"
}

###
```
All requests must provide a unique `task_id` and a valid `task_class`. 

Furthermore, certain Task Classes may require multiple additional parameters to be passed in the POST request in order for the Task to initiate and function properly. In some cases, even encapsulation of other tasks is possible.  Always check the documentation for the targeted Task Class in order to prevent errors. 

Response code will be 200 on success, 400 otherwise. Check device_control.log in the root of repository for details. 


## Individual Command

Sometimes, a user might wish to invoke a certain command manually. In order to do that, a `POST` request to `http://<ip>:5000/command` with valid `JSON` data must be made.

```http
POST http://<ip>:5000/command
Content-Type: application/json

{
  "device_id": "<target device id>",
  "command_id": "<ID of the command as specified in the Device's interpreter>",
  "arguments": "[<arguments ordered as expected by the command, separated by a comma>]",
  "source": "<a signature for the command>"
}

###
```

The request must include the target device's `device_id` and valid `command_id` as specified in the device's interpreter. The `arguments` field is optional in general but must be provided if the given command requires it. Otherwise, even though the command may be accepted, it will not be executed. The `source` field is optional as well and if not provided, a default `external` signature will be saved.

## Ping

In order to check which devices are connected and which tasks are currently running, one may send a `GET` request to `http://<ip>:5000/ping`

```http
GET http://localhost:5000/ping

###
```

In response, the server will provide a `JSON` with the following pattern:

```json
{
  "devices": {
    "<device id>": true
  },
  "tasks": {
    "<task id>": true
  }
}
```

Each device will have a boolean value according to the result of its test_connection() method. Each task listed in the response should have a true value, as inactive tasks are to be autmatically deleted. The occurance of a false value indicates faulty implementation of the task and should be corrected according to the standards or reported.

## Get Data

To retrieve data concerning executed commands on a specific device, a `GET` request to `http://<ip>:5000/data?device_id=<id>` is to be made. It is vital that the `device_id` is provided in the request. 

All executed commands on the `DeviceControl` instance are identified by a unique `log_id`. To retrieve data only "higher", or more recent, than a specific command, you can pass either the command's `log_id ` or `time` (which corresponds to the command's `time_issued ` field) in the URL, 
e.g. 

`http://<ip>:5000/data?device_id=<id>&log_id=<id>` 

or

`http://<ip>:5000/data?device_id=<id>&time=<YYMMDDHHMMSS>` 

Keep in mind that only one of these options may be used at a time and ensure that the correct format is used when using the `time`argument (`YYMMDDHHMMSS`). 

The request returns a `JSON` response, which corresponds to the following syntax:

```json
[
  true, 
  null,
  {
    "<log_id_1>": [
      <time_issued>,
      <device_id>,
      <command_id>,
      <command_args>,
      <response>,
      <time_executed>,
      <source>
    ], 
    "<log_id_2>": [
      <time_issued>,
      <device_id>,
      <command_id>,
      <command_args>,
      <response>,
      <time_executed>,
      <source>
    ]
  }
]
```
The `true` and `null` values at the beginning of the response represent success of the request and the cause of failure (if such event occurs) respectively. 

## End

The option to end devices and tasks is provided to the user at `http://<ip>:5000/end` - a `POST` request with the following pattern is expected.


```http
POST http://localhost:5000/end
Content-Type: application/json

{
  "type": "<device, task or all", 
  "target_id": "<id of the task or device>"
}

###
```

To end a device, provide a string `"device"` in the type field and a valid device ID in the `target_id` field. To end a task, provide a string `"task"` in the type field and a valid task ID in the `target_id` field. Keep in mind that ending a device without ending tasks which expect the device to exists will cause these tasks to fail or the device to not be ended properly. 

To end all current devices and tasks, provide a string `"all"` in the `type` field. The `target_id` field is not necessary in this case.
