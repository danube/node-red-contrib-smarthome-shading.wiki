Control your shading and blinds with the help of this node. Connect window switches and push buttons. Configure automatic movement and security measures.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-example.png" width="600"></kbd></div>

# What woks
The node supports actors, which allow simple rising and lowering. Such systems are roller shutter or similar.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-rollershutter.jpg" width="400"></kbd></div>
These systems can be easily controlled with rising/lowering/stop sgnals or a destination setpoint.

# What doesn't work
Not yet supported are other systems like venetian blinds, which require an additional control signal.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-venetianblind.jpg" width="400"></kbd></div>
In the case of venetian blinds, these require a signal to move the blade angle. Of course, you may use the node also for schalike systems. In such a case, you need to externally care about these additional signals. It is planned that with version 2.0 such systems are supported.

# Parameters
There are only a few parameters, which you can set to every node individually.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-main-en.png"></kbd></div>
Most parameters are collected in a parameter set called "shading configuration".
<div align="center"><kbd><a href="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-de.png"><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-en.png" height="1000"></a></kbd></div>
You can create multiple such shading configuration sets and then assign various shading nodes.

- [Learn here about the node parameters]((EN)-2.-node)
- [Learn here about the shading configuration parameters]((EN)-3.-Configuration)

# Warning and error codes
Warnings and errors will be sent both to the integrated Node-RED debugger and the terminal, so it may be a good idea to have focus to at least one of them. If a warning or an error happens, it will be sent to there with a leading identifier. This starts either with "W" for warnings or "E" for errors. Example: "E007: Invalid James Bond detected, replace!".

- [Here's the list of codes supported by this node.]((EN)-4.-Warnings-and-errors)

# Questions or wishes
Please contact me, if you have any question. Let me know, if something is not clear or you have found a bug, a typo or something else. I'm happy for any opportunity to improve the solutions, as I use them by myself.

- [Raise an issue on GitHub](https://rebrand.ly/wasfiit)
- [Talk to me in Discord](https://rebrand.ly/cb4glqq)