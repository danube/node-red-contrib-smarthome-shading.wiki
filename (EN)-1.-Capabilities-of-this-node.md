Control your shading and blinds with the help of this node. Connect window switches and push buttons. Configure automatic movement and security measures.
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-example-1.png" width="600"></kbd></div>

# Examples of controllable systems
<kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-rollershutter.jpg" width="400"></kbd>
<kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-venetianblind.jpg" width="400"></kbd>

# Parameters
There are only a few parameters, which you can set to every node individually.
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-main-en.png" height="180"></kbd></div>
Most parameters are collected in a parameter set called "shading configuration".
<div><kbd><a href="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-all-en.png"><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-all-en.png" height="1000"></a></kbd></div>
You can create multiple such shading configuration sets and then assign various shading nodes.

- [Learn here about the node parameters]((EN)-2.-node)
- [Learn here about the shading configuration parameters]((EN)-3.-Configuration)

# Warning and error codes
Warnings and errors will be sent both to the integrated Node-RED debugger and the terminal, so it may be a good idea to have focus to at least one of them. If a warning or an error happens, it will be sent to there with a leading identifier. This starts either with "W" for warnings or "E" for errors. Example: "E007: Invalid James Bond detected, replace!".

- [Here's the list of codes supported by this node.]((EN)-4.-Warnings-and-errors)

# Caution
Please test the function of each sensor at least once before launching automatic mode. This may help you saving time searching for problems.