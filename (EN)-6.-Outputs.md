The Node is equipped with five outputs, which are described below.

<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-outputs.png"></kbd></div>


Die Ausgänge 1-3 sind für einen Tippbetrieb vorgesehen. Damit soll der Antrieb seine Fahrt beginnen, sobald entweder "Open" oder "Close" gesendet wurde. Die Fahrt soll durch ein Senden des Ausgangs "Stop" beendet werden.


Outputs 1-3 are intended for jog mode. The drive has to start its movement as soon as either "Open" or "Close" has been sent. The movement will be terminated by sending the output "Stop".

| Output | Hover title | Description of function |
|-|-|-|
| 1 | Open | The output will send a message if a movement command is to be executed in the direction `up` if no target position is present (otherwise the output `command` will be raised). The `msg.topic` is unmodifiable `open`, the `msg.payload` contains the value given by the parameter "Outputs" -> "Payload: Open". |
| 2 | Close | The output will send a message if a movement command is to be executed in the direction `down` if no target position is present (otherwise the output `command` will be raised). The `msg.topic` is unmodifiable `close`, the `msg.payload` contains the value given by the parameter "Outputs" -> "Payload: Close". |
| 3 | Stop | The output will send a message if a current movement should stop. The `msg.topic` is unmodifiable `stop`, the `msg.payload` contains the value given by the parameter "Outputs" -> "Payload: Stop". |
| 4 | Command | The output will send a message when a defined target (in %) is to be approached, whereby the node no longer cares about positioning. This task is to be performed by the drive. Possibly, however, a new actual position is expected from the node after the drive reaches the target position (if "Height feedback" is enabled). The `msg.topic` is unmodifiable `command`, the `msg.payload` contains the setpoint value in % (0% = fully open, 100% = fully closed), which should be approached by the drive. |
| 5 | Status | This output contains a JSON object with several internal values of the node, which might be of interest for further applications. These are the context, the configuration and the sun data of the node. |