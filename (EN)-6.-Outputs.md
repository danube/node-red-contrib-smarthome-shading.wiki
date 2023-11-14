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
| 5 | Status | This output contains a JSON object. It is [described below](#the-status-output). |

# The Status Output

Output number five provides an object, which contains a couple of data delivered by the node for further usage by your application.

## The `config` object

Besides the Debugging checkbox, the node only provides a dropdown for the configuration set. This object contains all the values of the associated set.

## The `context` object

A couple of variables are stored internally by the node. These can be forwarded to other nodes for external use.

| Name | Datatype | Description |
|-|-|-|
| windowState | Number | Holds the current window state. 1 = opened, 2 = tilted, 3 = closed. |
| autoLocked | Bool | If true, automatic mode is disabled and no automatic actions will be fired. |
| stateButtonOpen | Bool | Button open is pressed and not yet released. |
| stateButtonClose | Bool | Button close is pressed and not yet released. |
| stateButtonRunning | Bool | Any button has been pressed and action is running. |
| buttonCloseTimeoutHandle | Number | Timer handle for the close button single press timer. |
| buttonOpenTimeoutHandle | Number | Timer handle for the open button single press timer. |

## The `sunTimes` object

This is the return value of `suncalc.getTimes(now, config.lat, config.lon)` (where `now = new Date()`). See https://www.npmjs.com/package/suncalc#reference for further details.

## The `reason` string

This string should mark, why the message has been sent.

| Reason | Description |
|-|-|
| `movingWoFeedback` | No shading position feedback is configured. Movement in any direction is always considered to be secure. |
| `movingUpIsSecure` | No actual position feedback has been received yet, but the setpoint sent to the drive is zero (=up) which is always considered to be secure. |
| `goingDownWoKnownPosition` | No actual position feedback has been received yet. In order for the node to function properly, the drive will receive a setpoint eventhough this may result in a downward movement. An additional warning ("W007") will be sent to the console. |
| `winPosAllowsLowering` | The drive receives a setpoint below the actual position and the actual window position allows that movement. |
| `risingOrUnchanged` | The drive receives a setpoint equal or above the actual position. |
| `startup` | Providing the status object on startup. |
| `openDblclick` | The open button has been pressed twice within the configured doubleclick time frame. |
| `openLongclick` | The open button has been long pressed. |
| `openSingleclickShade` | The open button has been pressed once and the drive will move to shade positio.n|
| `openSingleclickOpen` | The open button has been pressed once and the drive will move to open positio.n|
| `closeDblclick` | The close button has been pressed twice within the configured doubleclick time frame. |
| `closeLongclick` | The close button has been long pressed. |
| `closeSingleclickShade` | The close button has been pressed once and the drive will move to shade positio.n|
| `closeSingleclickClose` | The close button has been pressed once and the drive will move to close position. |
| `buttonRelease` | A pressed button has been released. |
| `anyMsg` | This message arrives, if any message has been received. |
| `sunrise` | This message only indicates the sunset event. |
| `sunset` | This message only indicates the sunset event. |