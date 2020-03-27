# Device Initiation

To initiate new device, a `POST` request to `http://<ip>:5000/device` with valid `JSON` data must be made.

```http
POST http://localhost:5000/device
Content-Type: application/json

{
  "device_id": "<id>",
  "device_class": "<target device class>",
  "address": "<target address>",
  "additional_parameter": "<parameter>"

}
```
All requests must provide a unique `device_id`, a valid `device_class` and an `address` on which DeviceControl can find the device. 

Furthermore, certain Device Classes may require multiple additional parameters to be passed in the POST request in orther for the Device to initiate and function properly. Always check the documentation for the targeted Device Class in order to prevent errors. 

If the device was successfully initiated, a response code of 200 will be received.
If you received 400 as a response code, there was a problem with your request. You can check `device_control.log` located in the root of the repository in order to check for further hints about the error. 

