Wenn der Node veröffentlicht wurde, wird unterhalb einen Status angezeigt. Dieser setzt sich zusammen aus einem Icon und einem Text.
<div align="center"><kbd><img src="files/screenshot-node-status.png"></kbd></div>

# Symbol

| Symbol | Bedeutung |
|-|-|
| ![grey dot](files/icon-greydot.png) | Die Automatik-Funktion ist in den Einstellungen nicht gewählt. Erfahre [hier]((DE)-3.-Konfiguration-und-Parameter#automatik), wie Du diese aktivieren kannst.|
| ![red ring](files/icon-redring.png) | Die Automatik-Funktion ist in den Einstellungen gewählt, der Automatikmodus ist allerdings inaktiv. Bedingungen, die den Automatikmodus reaktivieren, können in den Einstellungen gewählt werden (siehe "[Reaktiviere Automatik Ereignisse]((DE)-3.-Konfiguration-und-Parameter#reaktiviere-automatik-ereignisse)").
| ![green dot](files/icon-greendot.png) | Die Automatik-Funktion ist in den Einstellungen gewählt und der Node arbeitet im Automatikmodus. Das bedeutet, dass ein automatisches Verfahren je nach gewählten Einstellungen jederzeit möglich ist. |

# Text

| Text | Bedeutung |
|-|-|
| Auto off | Wird nur gemeinsam mit ![grey dot](files/icon-greydot.png) angezeigt, also wenn die Automatik-Fuktion in den Einstellungen nicht gewählt wurde. |
| 🌜/🌞 hh:mm | Wird nur gemeinsam mit ![red ring](files/icon-redring.png) oder ![green dot](files/icon-greendot.png) angezeigt, also wenn die Automatik-Funktion in den Einstellungen gewählt wurde. 🌜 bedeutet, dass der Sonnenuntergang bevorsteht, 🌞 steht hingegen für einen bevorstehenden Sonnenaufgang. Hinten angestellt wird die Uhrzeit des jeweiligen Ereignisses dargestellt. |
| Drive at n% | Hiermit wird dargestellt, in welcher Position sich der Antrieb befindet. Dies wird nur angezeigt, wenn die Einstellung "Istposition Höhe" aktiviert ist und ein Istwert der Beschattung empfangen wurde. |
