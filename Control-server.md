Talaria exposes a built-in control server that can be used to adjust certain features.

## Device Gate
Talaria can be set to disallow incoming websocket connections.  When the gate is closed, all incoming websocket connection requests are rejected with a **503** status.  Talaria always starts with the gate open, allowing websocket connections.

The RESTful endpoint that controls this is at `/api/v2/device/gate`.  Note that the port for the control server is not the same as the port for the websocket server.

* `GET host:port/api/v2/device/gate` will return a JSON message indicating the status of the gate.  For example, `{"open": true, "timestamp": "2009-11-10T23:00:00Z"}` indicates that the gate is open and has been open since the given timestamp.  Similarly, `"open": false` indicates that the gate is closed.
* `POST/PUT/PATCH host:port/api/v2/device/gate?open=<boolean>` will raise or lower the gate.  The value of the open parameter may be anything that `golang` will parse as a boolean (see [ParseBool](https://godoc.org/strconv#ParseBool)).  This endpoint is idempotent.  Any attempt to open the gate when it is already open or close it when it is already closed results in a **200** status with a JSON message indicating no change.  If this endpoint did change the status of the gate, **201** is returned with a JSON message indicating the change.

Additionally, a prometheus metric, `xmidt_talaria_gate_status`, is exposed that indicates the status of the gate.  When this gauge is 0.0, the gate is closed.  When this gauge is 1.0, the gate is open.

## Connection Drain
TBD
