Der Node ist mit fünf Ausgängen ausgestattet, die im Folgenden beschrieben werden.

<div align="center"><kbd><img src="https://github.com/danube/node-red-contrib-smarthome-shading/blob/master/files/screenshot-node-outputs.png"></kbd></div>

Die Ausgänge 1-3 sind für einen Tippbetrieb vorgesehen. Damit soll der Antrieb seine Fahrt beginnen, sobald entweder "Open" oder "Close" gesendet wurde. Die Fahrt soll durch ein Senden des Ausgangs "Stop" beendet werden.

| Ausgang | Hover-Titel | Beschreibung der Funktion |
|-|-|-|
| 1 | Open | Der Ausgang wird eine Nachricht ausgeben, wenn ein Fahrbefehl in die Richtung "Auf" ausgeführt werden soll, wenn keine Zielposition vorliegt (andernfalls wird der Ausgang "Command" beschrieben). Das `msg.topic` ist unveränderbar `open`, das `msg.payload` enthält den Wert, der mit dem Parameter "Ausgänge" -> "Payload: Auf" vorgegeben wurde. |
| 2 | Close | Der Ausgang wird eine Nachricht ausgeben, wenn ein Fahrbefehl in die Richtung "Ab" ausgeführt werden soll, wenn keine Zielposition vorliegt (andernfalls wird der Ausgang "Command" beschrieben). Das `msg.topic` ist unveränderbar `close`, das `msg.payload` enthält den Wert, der mit dem Parameter "Ausgänge" -> "Payload: Ab" vorgegeben wurde. |
| 3 | Stop | Der Ausgang wird eine Nachricht ausgeben, wenn ein Fahrbefehl gestoppt werden soll. Das `msg.topic` ist unveränderbar `stop`, das `msg.payload` enthält den Wert, der mit dem Parameter "Ausgänge" -> "Payload: Stop" vorgegeben wurde. |
| 4 | Command | Der Ausgang wird eine Nachricht ausgeben, wenn ein definiertes Ziel (in %) angefahren werden soll, wobei sich der Node nicht mehr weiter um die Positionierung kümmert. Diese Aufgabe ist vom Antrieb durchzuführen. Eventuell wird allerdings nach Erreichen der Zielposition ein neuer Istwert vom Node erwartet (falls "Istposition Höhe" aktiviert ist). Das `msg.topic` ist unveränderbar `command`, das `msg.payload` enthält den Wert in % (0% = ganz offen, 100% = ganz geschlossen), der vom Antrieb angefahren werden soll. |
| 5 | Status | Dieser Ausgang enthält ein JSON Objekt. Dieses wird im [folgenden beschrieben](#der-status-ausgang). |

# Der Status Ausgang

Der fünfte Ausgang stellt ein Objekt zur Verfügung, welches Daten zur Verfügung stellt, die in weiterer Folge von einer anderen Applikation verwendet werden können.

## Das `config` Object

Neben der Debugging Checkbox besitzt der Node nur ein Dropdown zur Zuweisung eines Konfigurations-Sets. Dieses Objekt enthält alle Werte des zugewiesenen Sets.

## Das `context` Object

Es gibt einige Variablen, die der Node intern speichert. Diese können hier für eine externe Verwendung weitergereicht werden.

| Name | Datentyp | Beschreibung |
|-|-|-|
| windowState | Number | Enthält den Zustand des Fensters. 1 = offen, 2 = gekippt, 3 = geschlossen. |
| autoLocked | Bool | Wenn true, ist die Automatik deaktiviert und es werden keine Automatik Operationen ausgeführt. |
| stateButtonOpen | Bool | Taster "öffnen" wurde gedrückt und noch nicht losgelassen. |
| stateButtonClose | Bool | Taster "schließen" wurde gedrückt und noch nicht losgelassen. |
| stateButtonRunning | Bool | Ein Taster wurde gedrückt und die jeweilige Aktion wird durchgeführt. |
| buttonCloseTimeoutHandle | Number | Timer Handle für den "Schließen" Taster Einzelklick Timer. |
| buttonOpenTimeoutHandle | Number | Timer Handle für den "Öffnen" Taster Einzelklick Timer. |

## Das `sunTimes` Object

Dieses enthält den Rückgabewert von `suncalc.getTimes(now, config.lat, config.lon)` (wobei `now = new Date()`). Siehe https://www.npmjs.com/package/suncalc#reference für weitere Details.

## Der `reason` String

Dieser String soll darauf hinweisen, weshalb eine Nachricht gesendet wurde.

| Reason | Beschreibung |
|-|-|
| `movingWoFeedback` | Istposition Höhe wurde nicht ausgewählt. Eine Bewegung in jede Richtung wird als sicher eingestuft. |
| `movingUpIsSecure` | Es wurde noch keine Istposition vom Antrieb empfangen. Da die Zielposition 0 (also oben) ist, wird diese Fahrt als sicher eingestuft. |
| `goingDownWoKnownPosition` | Es wurde noch keine Istposition vom Antrieb empfangen. In order for the node to function properly, the drive will receive a setpoint eventhough this may result in a downward movement. An additional warning ("W007") will be sent to the console. |
| `winPosAllowsLowering` | The drive receives a setpoint below the actual position and the actual window position allows that movement. |
| `risingOrUnchanged` | The drive receives a setpoint equal or above the actual position. |
| `startup` | Providing the status object on startup. |
| `openDblclick` | The open button has been pressed twice within the configured doubleclick time frame. |
| `openLongclick` | The open button has been long pressed. |
| `openSingleclickShade` | The open button has been pressed once and the drive will move to shade positio.n|
| `openSingleclickOpen` | The open button has been pressed once and the drive will move to open positio.n|
| `closeDblclick` | The close button has been pressed twice within the configured doubleclick time frame. |
| `closeLongclick` | The close button has been long pressed. |
| `closeSingleclickShade` | The close button has been pressed once and the drive will move to shade positio.n|
| `closeSingleclickClose` | The close button has been pressed once and the drive will move to close position. |
| `buttonRelease` | A pressed button has been released. |
| `anyMsg` | This message arrives, if any message has been received. |
| `sunrise` | This message only indicates the sunset event. |
| `sunset` | This message only indicates the sunset event. |