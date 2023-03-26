Der Node ist mit fünf Ausgängen ausgestattet, die im Folgenden beschrieben werden.

<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-outputs.png"></kbd></div>

Die Ausgänge 1-3 sind für einen Tippbetrieb vorgesehen. Damit soll der Antrieb seine Fahrt beginnen, sobald entweder "Open" oder "Close" gesendet wurde. Die Fahrt soll durch ein Senden des Ausgangs "Stop" beendet werden.

| Ausgang | Hover-Titel | Beschreibung der Funktion |
|-|-|-|
| 1 | Open | Der Ausgang wird eine Nachricht ausgeben, wenn ein Fahrbefehl in die Richtung "Auf" ausgeführt werden soll, wenn keine Zielposition vorliegt (andernfalls wird der Ausgang "Command" beschrieben). Das `msg.topic` ist unveränderbar `open`, das `msg.payload` enthält den Wert, der mit dem Parameter "Ausgänge" -> "Payload: Auf" vorgegeben wurde. |
| 2 | Close | Der Ausgang wird eine Nachricht ausgeben, wenn ein Fahrbefehl in die Richtung "Ab" ausgeführt werden soll, wenn keine Zielposition vorliegt (andernfalls wird der Ausgang "Command" beschrieben). Das `msg.topic` ist unveränderbar `close`, das `msg.payload` enthält den Wert, der mit dem Parameter "Ausgänge" -> "Payload: Ab" vorgegeben wurde. |
| 3 | Stop | Der Ausgang wird eine Nachricht ausgeben, wenn ein Fahrbefehl gestoppt werden soll. Das `msg.topic` ist unveränderbar `stop`, das `msg.payload` enthält den Wert, der mit dem Parameter "Ausgänge" -> "Payload: Stop" vorgegeben wurde. |
| 4 | Command | Der Ausgang wird eine Nachricht ausgeben, wenn ein definiertes Ziel (in %) angefahren werden soll, wobei sich der Node nicht mehr weiter um die Positionierung kümmert. Diese Aufgabe ist vom Antrieb durchzuführen. Eventuell wird allerdings nach Erreichen der Zielposition ein neuer Istwert vom Node erwartet (falls "Istposition Höhe" aktiviert ist). Das `msg.topic` ist unveränderbar `command`, das `msg.payload` enthält den Wert in % (0% = ganz offen, 100% = ganz geschlossen), der vom Antrieb angefahren werden soll. |
| 5 | Status | Dieser Ausgang enthält ein JSON Objekt mit mehreren internen Werten des Nodes, die eventuell für weitere Applikationen von Interesse sein könnten. Dies sind der Kontext, die Konfiguration sowie die Sonnendaten des Nodes. |