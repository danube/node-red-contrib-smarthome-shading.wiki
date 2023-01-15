Steuere Deine Beschattung mit diesem Node. Verbinde Fensterschalter und Taster. Konfiguriere automatische Bewegungen und Sicherheitsmaßnahmen.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-example.png" width="600"></kbd></div>

Rollo | Raffstroe
-|-
![](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-rollershutter.jpg) | ![](https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-venetianblind.jpg)


<kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-rollershutter.jpg" width="400"></kbd> | <kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-venetianblind.jpg" width="400"></kbd>

# Was geht
Derzeit werden Aktoren unterstützt, die ein einfaches Hoch- und Runterfahren erlauben. Darunter fallen einfache Beschattungssysteme, wie zum Beispiel Rollläden.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-rollershutter.jpg" width="400"></kbd></div>
Diese Systeme lassen sich durch Signale wie hoch/runter/stopp sowie einer Zielposition komfortabel ansteuern.

# Was nicht geht
Noch nicht unterstützt werden derzeit andere Systeme wie Raffstore. Damit sind Systeme gemeint, die zusätzlich ein Steuersignal benötigen.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-venetianblind.jpg" width="400"></kbd></div>
Im Fall von Raffstore ist dies ein Sollwert für den Blattwinkel. Der Node kann natürlich für alle Systeme angewandt werden. Im Fall eines Raffstores muss dann allerdings die Sollposition des Blattwinkels extern umgesetzt werden. Es ist geplant, dass diese Systeme ab der Version 2.0 ebenfalls unterstützt werden.

# Parameter
Es gibt nur wenige Parameter, die Du dem Node selbst vergeben kannst.
<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-main-de.png" height="180"></kbd></div>
Die meisten Parameter sind in den sogenannten "shading configuration" Parameter zusammengefasst.
<div align="center"><kbd><a href="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-de.png"><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-de.png" height="1000"></a></kbd></div>
Du kannst mehrere solcher Parameter-Sets erstellen und diese dann unterschiedlichen Nodes zuweisen.

- [Erfahre mehr über die Node Parameter]((DE)-2.-node)
- [Erfahre mehr über die shading configuration Parameter]((DE)-3.-Konfiguration)

# Warnungs- und Fehlercodes
Warnungen und Fehler werden sowohl an das Node-RED Logbuch als auch die Debugging Konsole gesendet. Es ist also eine gute Idee, immer eines davon im Auge zu behalten. Falls ein Ereignis eintritt, wird ein kurzer Text mit einer vorangestellten Identifikationsziffer ausgegeben. Diese startet entweder mit einem "W" für Warnungen oder "E" für Fehler (Error). Beispiel: "E007: Ungültiger James Bond erkant, ersetzen!".

- [Hier findest Du eine Liste aller unterstützten Codes.]((DE)-4.-Warnungen-und-Fehler.md)

// TODO
- Hinweis: Jeder Sensor sollte vor Produktivitätsbeginn einmal betätigt werden