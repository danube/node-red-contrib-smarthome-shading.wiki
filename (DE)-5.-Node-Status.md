Wenn der Node veröffentlicht wurde, wird unterhalb einen Status angezeigt.

<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-status.png"></kbd></div>
Der Status setzt sich zusammen aus einem Icon und einem Text.

# Icon
| Symbol | Bedeutung |
|-|-|
| ![green dot](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/icon-greendot.png) | Die Automatik-Funktion ist in den Einstellungen nicht gewählt. |
| RED RING | Die Automatik-Funktion ist in den Einstellungen gewählt, der Automatikmodus ist allerdings inaktiv. Bedingungen, die den Automatikmodus reaktivieren, können in den Einstellungen gewählt werden (siehe "[Reaktiviere Automatik Ereignisse]((DE)-3.-Konfiguration-und-Parameter#reaktiviere-automatik-ereignisse)").
| GREEN DOT | Die Automatik-Funktion ist in den Einstellungen gewählt und der Node arbeitet im Automatikmodus. Das bedeutet, dass ein automatisches Verfahren je nach gewählten Einstellungen jederzeit möglich ist. |

# Text
Ein Text wird immer angeiez
| Angezeigt wird | Bedeutung |
|-|-|
| Auto off | Wird nur gemeinsam mit GREY DOT angezeigt, also wenn die Automatik-Fuktion in den Einstellungen nicht gewählt wurde. |
| 🌜/🌞 hh:mm | Wird nur gemeinsam mit RED RING oder GREEN DOT angezeigt, also wenn die Automatik-Funktion in den Einstellungen gewählt wurde. 🌜 bedeutet, dass der Sonnenuntergang bevorsteht, 🌞 steht hingegen für einen bevorstehenden Sonnenaufgang. Hinten angestellt wird die Uhrzeit des jeweiligen Ereignisses dargestellt. |
| Drive at n% | Hiermit wird dargestellt, in welcher Position sich der Antrieb befindet. Dies wird nur angezeigt, wenn die Einstellung "Istposition Höhe" aktiviert ist und ein Istwert der Beschattung empfangen wurde. |