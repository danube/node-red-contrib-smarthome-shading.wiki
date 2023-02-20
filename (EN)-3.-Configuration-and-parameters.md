This configuration node holds all parameters for your shading. You can create several different configuration nodes. Then, choose the according configuration node in your node setting.

# Parameters
### Name
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-name-en.png" width="600"></kbd></div>

This is the name, with which you identify your set of parameters. If you plan to have more than one such configuration sets, it is recommended to give a specific name. You may use some values, so that you are able to identify specific parameters you set. If you habe only one single configuration node, you may leave this field empty. A default value "Shading configuration" will then be used.

## Blind
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-blind-en.png" width="600"></kbd></div>

| Option | Description | Default |
|-|-|-|
| Shading position | This value defines the position between completedy opened and completely closed in percent, where 0% is opened/up and 100% is closed/down. Usually, this position is that one, where the blind provides a good sunshade, with gaps between the blades for ventilation. | 80 |

## Height Feedback
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-heightfeedback-en.png" width="600"></kbd></div>

Use this function, if your drive delivers a height feedback message. You gain the following benefits:
- Move from closed to shade to open and vice versa with a single click on your pushbuttons, depending on the actual drive position.
- You have the possibility to monitor the drive runtime (see option 'Maximum runtime').
- If 'Window Switch' is enabled, you will find the option 'Preserve shade position' there.
- If 'Window Switch' is enabled, you find some more options under 'Security'.
- The node status shows the actual drive position in %.

| Option | Description | Default |
|-|-|-|
| Enable | Set this option, if your drive provides a position feedback signal. With the options below, you can configure the expected message. | Disabled |
| Topic | `msg.topic` of the message containing the position feedback. | If left blank: 'heightfeedback'. |
| Maximum runtime | Set the maximum time the drive needs to go from open to close. | 60 (seconds) |

## Pushbutton
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-pushbutton-en.png" width="600"></kbd></div>

A connected pushbutton must send a message, where `msg.payload` is `true`, when the pushbutton is pressed and `false`, when the pushbutton is released. `msg.topic` can be configured below. If you have no pushbutton, you can ignore this section.

Learn more about operating with pushbuttons in chapter [1.1. Operating with pushbuttons]((EN)-1.1.-Operating-with-pushbuttons).

| Option | Description | Default |
|-|-|-|
| Topic: Move up | `msg.topic` of the message, when the down button is pressed or released. | If left blank: "buttonup". |
| Topic: Move down | `msg.topic` of the message, when the up button is pressed or released. | If left blank: "buttondown". |
| Doubleclick time | Each button can be single- or double-pressed. A single press moves the blind between the three default positions (open/shade/close). A double-press will move the blind either completely up or completely down, depending on the button pressed. This is the time in miliseconds, the node waits between the presses. | 400 |

## Position commands
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-positioncommands-en.png" width="600"></kbd></div>

Commands are supported to move the shade in one of three predefined positions: open, shade and close. `msg.payload` will be ignored, as long as `msg.topic` contains one of the following strings.
| Option | Description | Default |
|-|-|-|
| Topic: Open | `msg.topic` of the message, to move to open position. | If left blank: "commandopen" |
| Topic: Shade | `msg.topic` of the message, to move to shade position. | If left blank: "commandshade" |
| Topic: Close | `msg.topic` of the message, to move to close position. | If left blank: "commandclose" |
| Topic: Height position | `msg.topic` of the message, to move the drive to a designated position. `msg.payload` of the same message must be of type 'number' and has to contain a value between 0 (up) und 100 (down).  | If left blank: "commandheight" |

## Output
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-outputs-en.png" width="600"></kbd></div>

The node has several outputs. Three of them provide jog control signals: Open, close and stop. They are used for jogging the drive with the pushbuttons.
- Long-pressing the open pushbutton will trigger the output "open".
- Long-pressing the close pushbutton will trigger the output "close".
- Releasing any of the buttons after a long-press will trigger the output "stop".

Define `msg.payload` for each of these outputs.
| Option | Description | Default |
|-|-|-|
| Payload: Open | `msg.payload` of the message been sent on the open output, when you long-press the open pushbutton. | boolean, "true" |
| Payload: Close | `msg.payload` of the message been sent on the close output, when you long-press the close pushbutton. | boolean, "true" |
| Payload: Stop | `msg.payload` of the message been sent on the stop output, when you release the open or close pushbutton, after you long-pressed any of them. | boolean, "true" |

## Automatic
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-automatic-en.png" width="600"></kbd></div>

Automating your shades may be wanted in several installations. Options below offer you several options to automate the shading behavior.
| Option | Description | Default |
|-|-|-|
| Enable | When enabled, the node periodically checks the sun position according to the coordinates you provide. You have the possibility to define what happens on sunrise and sunset. Enable this option to see any of the parameters below. | Disabled |
| Latitude / Longitude | Provide latitude and longitude of the installation. If unknown, use one of the mapping tools from the internet or check [latlong.net](https://www.latlong.net/). | empty |
| Hard lock | Hardlock gives you the possibility to suppress any automatic movement. The variable must be available either in the flow or global context data and must be `true` or `false`. Note, that it is still possible to move the drive with the pushbuttons and the position commands. | Disabled |

## Window switch
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-windowswitch-en.png" width="600"></kbd></div>

If you have a window switch installed, you can configure below the expected message. Additional security settings offer you a configuration, how the window position affects automatic movements.
| Option | Description | Default |
|-|-|-|
| Enable | To configure the window switch message, you must enable this option. | Disabled |
| Topic | Define the `msg.topic` of the message containing the window switch position value. | If left blank: "switch" |
| Payload: Opened | Define the `msg.payload` of the message, when the window is opened. | number, "1" |
| Payload: Closed | Define the `msg.payload` of the message, when the window is closed. | number, "3" |
| Tilted sensor | Check this option, if your window is equipped with a tilt sensor. | Disabled |
| Payload: Tilted | Define the `msg.payload` of the message, when the window is tilted. | number, "2" |
| Preserve shade position | *This option is only available, if 'Height Feedback' is enabled.*<br>Enabling this option has two consequent effects.<br>**Effect 1:** When the window is not closed and you send the blind to close position, it will stop in shade position instead.<br>**Effect 2:** When the blind is closed and you open the window, the blind will automatically move into shade position. When you close the window again, the shade will move into close position again. | Disabled |

## Security
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-security-en.png" width="600"></kbd></div>

This section is only available, if both the options "Height Feedback" and "Window Switch" are enabled.
These parameters are essential to prevent accidents or lock you out of your house. Note, that the limitations set below to not affect operation via pushbuttons.

| Option | Description | Default |
|-|-|-|
| Lowering allowed if window is tilted | The blind is allowed to lower, when the window is tilted. | Disabled |
| Lowering allowed if window is opened | The blind is allowed to lower, when the window is opened. | Disabled |
| Ignore window state if msg.commandforce = true | With the position commands, you can send the drive to one of the pre-defined positions. If you have configured a window switch, going down may not be allowed, depending on the window state. Use this checkbox, to allow a position command message to override the window state. While `msg.topic` defines the position to go (see above), set `msg.commandforce = true` in the position command message. | Disabled |

## Events
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-events-en.png" width="600"></kbd></div>

### Re-enable automatic conditions
When you manually move the blind (either with the pushbuttons or by sending a command message), automatic mode is disabled. The node icon will change and `payload.context.autoLocked` in the status-output is `true`. Check, with which of the options below you allow automatic mode to be re-enabled.
| Option | Description | Default |
|-|-|-|
| Message with msg.topic = 'auto' | Automatic will be re-enabled, if `msg.topic = auto`. | Disabled |
| Both pushbuttons are pressed simultaneously | Automatic will be re-enabled, when you press both pushbuttons at the same time. As a fact, you will first press and hold one button and then press the other one. As you may also long-press a pushbutton, you only have a limited time between pressing the first and the second pushbutton. This time is defined in the "Pushbutton" section above as "Doubleclick time". I.e. if it is set to 500ms, you must press the second pushbutton not later than 500ms after you pressed the first pushbutton. | Disabled |
| Sunrise | Automatic will be re-enabled on sunrise. | Disabled |
| Sunset | Automatic will be re-enabled on sunset. | Disabled |
### Open conditions
| Option | Description | Default |
|-|-|-|
| Sunrise | If checked and automatic mode is active, the blind will move to open position on sunrise. | Disabled |
| Sunset | If checked and automatic mode is active, the blind will move to open position on sunset. | Disabled |
### Shade conditions
| Option | Description | Default |
|-|-|-|
| Sunrise | If checked and automatic mode is active, the blind will move to shade position on sunrise. | Disabled |
| Sunset | If checked and automatic mode is active, the blind will move to shade position on sunset. | Disabled |
### Close conditions
| Option | Description | Default |
|-|-|-|
| Sunrise | If checked and automatic mode is active, the blind will move to close position on sunrise. | Disabled |
| Sunset | If checked and automatic mode is active, the blind will move to close position on sunset. | Disabled |