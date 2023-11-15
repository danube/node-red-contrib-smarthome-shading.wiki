Once the node has been published, a status will be shown directly underneath. This status combines an icon and text.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-status.png"></kbd></div>

# Icon

| Icon | Description |
|-|-|
| ![grey dot](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-greydot.png) | Automatic function is unchecked in the node settings. Learn [here]((EN)-3.-Configuration-and-parameters#automatic) how to enable.|
| ![red ring](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-redring.png) | Automatic function is checked in the node settings, but the automatic mode itself is inactive. Conditions that reactivate the automatic mode can be selected in the settings (see "[Re-enable automatic conditions]((EN)-3.-Configuration-and-parameters#re-enable-automatic-conditions)").|
| ![green dot](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-greendot.png) | Automatic function is checked in the node settings and the node operates in automatic mode. That means that an automatic movement can happen at any time. |

# Text

| Text | Description |
|-|-|
| Auto off | Will only be shown together with ![grey dot](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-greydot.png), that is, when the automatic function is unchecked in the node settings. |
| 🌜/🌞 hh:mm | Will only be shown together with ![red ring](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-redring.png) or ![green dot](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-greendot.png), that is, if the automatic function is checked in the node settings. 🌜 means that the sunset is imminent, sun on the other hand stands for an imminent sunrise. The time of the respective event is being shown at the end.
| Drive at n% | This shows in which position the drive is. It is only displayed if the "Height feedback" option is enabled and an actual value of the shading has been received. |
