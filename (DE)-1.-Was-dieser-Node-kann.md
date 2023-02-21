Steuere Deine Beschattung mit diesem Node. Verbinde Fensterschalter und Taster. Konfiguriere automatische Bewegungen und Sicherheitsmaßnahmen.
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-example-1.png" width="600"></kbd></div>

# Beispiele von steuerbaren Systemen
## Rollladen
<kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-rollershutter.jpg" width="400"></kbd>

## Raffstroe
<kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/photo-venetianblind.jpg" width="400"></kbd>

# Parameter
Es gibt nur wenige Parameter, die Du dem Node selbst vergeben kannst.
<div><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-main-de.png" height="180"></kbd></div>
Die meisten Parameter sind in den sogenannten "shading configuration" Parameter zusammengefasst.
<div><kbd><a href="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-all-de.png"><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-config-set-all-de.png" height="1000"></a></kbd></div>
Du kannst mehrere solcher Parameter-Sets erstellen und diese dann unterschiedlichen Nodes zuweisen.

- [Erfahre mehr über die Node Parameter]((DE)-2.-node)
- [Erfahre mehr über die shading configuration Parameter]((DE)-3.-Konfiguration)

# Warnungs- und Fehlercodes
Warnungen und Fehler werden sowohl an das Node-RED Logbuch als auch die Debugging Konsole gesendet. Es ist also eine gute Idee, immer eines davon im Auge zu behalten. Falls ein Ereignis eintritt, wird ein kurzer Text mit einer vorangestellten Identifikationsziffer ausgegeben. Diese startet entweder mit einem "W" für Warnungen oder "E" für Fehler (Error). Beispiel: "E007: Ungültiger James Bond erkant, ersetzen!".

- [Hier findest Du eine Liste aller unterstützten Codes.]((DE)-4.-Warnungen-und-Fehler.md)

# Achtung
Bitte teste und betätige jeden Sensor zumindest einmal, bevor Du in den Automatikbetrieb übergehst. Dadurch ersparst Du Dir ggf. viel Ärger mit Fehlersuche.