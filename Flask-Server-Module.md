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
  "additional_parameter": "<parameter>",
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
  "source": "<a signature for the command>",
}

###
```
