Wenn der Node veröffentlicht wurde, zeigt der Node unterhalb einen Status an.

<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-status.png"></kbd></div>

Der Status setzt sich zusammen aus einem Icon und einem Text.

| Symbol | Text | Bedeutung |
|-|-|-|
| GREY DOT | Auto off | Die Automatik-Funktion ist in den Einstellungen nicht gewählt. |
| RED RING | xxx | Die Automatik-Funktion ist in den Einstellungen gewählt, der Automatikmodus ist allerdings inaktiv. Bedingungen, die den Automatikmodus reaktivieren, können in den Einstellungen gewählt werden (siehe "[Reaktiviere Automatik Ereignisse]((DE)-3.-Konfiguration-und-Parameter#reaktiviere-automatik-ereignisse)").
| GREEN DOT | xxx | Die Automatik-Funktion ist in den Einstellungen gewählt und der Node arbeitet im Automatikmodus. Das bedeutet, dass ein automatisches Verfahren je nach gewählten Einstellungen jederzeit möglich ist. |
