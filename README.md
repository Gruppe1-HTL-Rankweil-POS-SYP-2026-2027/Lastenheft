# Lastenheft

Projektname: Gruppe1-TurtleBot-Burger

Gruppe: Gruppe1

Namen:
- GALABURDA Alexei
- NEICOVCEN Vladislav
- REICHART Tobias
- SCHAFFER Christof

Klasse: 4AHIF

Datum: TODO

## Inhaltsverzeichnis

TODO

## Requirements

TODO: Prio durchgehen

### A1: Steuerung

Autor: Tobias

Begrifferklärung:
- Sollgeschwindigkeit:
    - Einstellbarer Wert den man mit W und S ändern kann
- Fahrgeschwindigkeit:
    - lineare Velocity
    - Geschwindigkeit mit der der Roboter fährt
    - Bei Drücken von Pfeiltaste nach Oben oder Unten wird die Fahrgeschwindigkeit auf die (bei Unten negative) Sollgeschwindigkeit gesetzt

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| FA-01 | In einem Terminal in dem der Node **keyboard_teleop** ausgeführt wird, werden alle Tasteninputs ohne das nach jedem Input Enter gedrückt werden muss, gelesen. | FA | Muss | POS-A1 | Die Tasteneingaben werden eingelesen, ohne das man danach Enter drücken muss.|
| FA-02 | Der Node **keyboard_teleop** kann durch Drücken der Taste q beendet werden. | FA | Muss | POS-A1 | Wenn im Terminal in dem **keyboard_teleop** läuft q gedrückt wird, wird **keyboard_teleop** beendet. |
| FA-03 | Wenn **keyboard_teleop** beendet wird, ist das Terminal wieder normal benutzbar. | FA | Muss| POS-A1 | Wenn **keyboard_teleop** beendet wird, kann das Terminal wieder normal benutzt werden.|
| FA-04 | Die Bewegungen des Roboters werden durch drücken der Leertaste auf dem verbunden Computer gestoppt. | FA | Muss | POS-A1 | Wenn die Leertaste gedrückt wird, werden die Bewegungen des Roboters gestoppt und er bleibt stehen. |
| FA-05 | Die Sollgeschwindigkeit des Roboters kann im **keyboard_teleop** Terminal zur Laufzeit mithilfe der Tasten W und S in 10% (% von der maximalen Geschwindigkeit die der Roboter fahren kann (0.22m/s)) Schritten geändert werden. | FA  | Muss      | POS-A1 | Wenn man W drückt, wird die Sollgeschwindigkeit um 10% der maximalen Geschwindigkeit die der Roboter fahren kann erhöht. Wenn man S drückt, wird die Sollgeschwindigkeit um 10% verkleinert. Die Sollgeschwindigkeit ist im Intervall [0m/s;0.22m/s]                                                                                                                                    |
| FA-06 | **keyboard_teleop** zeigt in der Ausgabe an, was die aktuelle **Soll**- und **Fahr**geschwindigkeit ist. | FA  | Muss | POS-A1 | Wenn man **keyboard_teleop** ausführt, kann man sehen, was die aktuelle Soll und Fahrgeschwindigkeit ist. |
| FA-07 | **keyboard_teleop** zeigt in der Ausgabe an, was die Winkelgeschwindigkeit ist. | FA | Muss | POS-A1 | Wenn man **keyboard_teleop** ausführt, kann man sehen, was die aktuelle Winkelgeschwindigkeit ist |
| FA-08 | Wenn im **keyboard_teleop** Terminal des verbundenen Computers die Pfeiltaste nach oben oder die Pfeiltaste nach unten gedrückt wird, wird die Fahrgeschwindigkeit (linear velocity x) auf (bei Pfeiltaste nach unten negative) **Sollgeschwindigkeit** gesetzt. | FA | Muss | POS-A1 | Wenn man Pfeiltaste nach oben drückt, fährt der Roboter mit der Sollgeschwindigkeit nach vorne. Wenn man Pfeiltaste nach unten drückt, fährt der Roboter mit der Sollgeschwindigkeit nach hinten. Der Roboter bleibt erst stehen, wenn q (**keyboard_teleop** beenden) oder Leertaste (Alle movements beenden) gedrückt wird. |
| FA-09 | Wenn im **keyboard_teleop** Terminal des verbundenen Computers die Pfeiltaste nach links oder nach rechts gedrückt wird, wird die Winkelgeschwindigkeit auf (bei rechts -) 1 rad/s gesetzt. | FA | Muss | POS-A1 | Wenn man die Pfeiltaste nach links drückt, dreht sich der Roboter nach links. Wenn man die Pfeiltaste nach rechts drückt dreht der Roboter sich nach rechts. Der Roboter hört sich erst auf zu drehen, wenn Leertaste oder q gedrückt wird. |
| FA-10 | Wenn mehrere Bewegungstasten nacheinander gedrückt werden, die die gleiche Achse kontrollieren, zählt nur die zuletzt gedrückte. | FA | Muss | POS-A1 | Wenn man zuerst Pfeiltaste nach rechts und danach Pfeiltaste nach links drückt, dann dreht sich der Roboter nach links. Das gleiche mit Pfeiltaste nach oben/unten. |
| FA-11 | Wenn die Fahrgeschwindigkeit negativ (Roboter fährt rückwärts) ist, wird die Winkelgeschwindigkeit mit -1 multipliziert. | FA | Muss | POS-A1 | Wenn man die Pfeiltaste nach links und die Pfeiltaste nach unten gleichzeitig drückt, dann bewegt sich der Roboter nach hinten und nach links, das Gleiche bei Pfeiltaste nach rechts und Pfeiltaste nach unten, nur nach hinten rechts. Bei Pfeiltaste nach Oben und Pfeiltaste nach links oder nach rechts soll der Roboter sich Vorwärts und in die Richtung der Pfeiltaste bewegen. |
| FA-12 | Das Movement wird in **geometry_msgs/Twist** Nachrichten (lineare und angulare Velocity) mit ca. **10 Hz** auf den Topic **/cmd_vel_key** veröffentlicht. | FA | Muss | POS-A1 | Auf dem Topic /cmd_vel_key wird in ca. 10 Hz Abständen die lineare und angulare Velocity in **geometry_msgs/Twist** Nachrichten gepulished. |

### A2: MOTOR

Autor: Christof

Editor (Verbesserung der Rechtschreibung, ...): Tobias

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| FA-13 | Der Node **motor_controller** abonniert den Topic **/cmd_vel_key** | FA | Muss | POS-A2 | Der Node erhält die Daten die auf dem Topic **/cmd_vel_key** gesendet werden und kann sie auslesen. |
| FA-14 | Der Node **motor_controller** abonniert den Topic **/scan** | FA | Muss | POS-A2 | Der Node erhält die Daten die auf dem Topic **/scan** gesendet werden und kann sie auslesen. |
| FA-15 | Man kann per Parameter entscheiden, ob **geometry_msgs/TwistStamped** oder **geometry_msgs/Twist** veröffentlicht werden. | FA | Muss | POS-A2 | Der Node erhält die Daten die auf dem Topic **/scan** gesendet werden und kann sie auslesen. | 
| FA-16 | **motor_controller** veröffentlicht **geometry_msgs/TwistStamped** oder **geometry_msgs/Twist** Nachrichten mit den überprüften Geschwindigkeiten auf dem Topic **/cmd_vel** | FA | Muss | POS-A2 | Der Node veröffentlicht **geometry_msgs/TwistStamped** oder **geometry_msgs/Twist** Nachrichten mit den überprüften Geschwindigkeiten auf dem Topic **/cmd_vel** |
| FA-17 | Man kann die maximale Lineare- und Angularegeschwindigkeit per Parameter einstellen. | FA | Muss | POS-A2 | Es gibt je ein Parameter zur Anpassung der maximalen Linearen- und Angularengeschwindigkeit |
| FA-18 | Wenn länger, als eine per Parameter festlegbare Zeit, keine Nachricht auf **/cmd_vel_key** empfangen wird, wird der Roboter gestoppt (Watchdog). | FA | Muss | POS-A2 | Der Roboter stoppt bei keinem Erhalten von Nachrichten auf **/cmd_vel_key** (z.B. Beendung von Node **keyboard_teleop**) innerhalb der gewünschten Zeit |
| FA-19 | Vorwärtsfahrt wird gesperrt, wenn ±30° vor dem Roboter ein Hindernis näher als ein per Parameter einstellbarer Abstand ist. | FA | Muss | POS-A2 | Roboter kann nicht nach Vorne fahren, wenn in einem Winkel von ±30° ein Hinderniss näher als ein per Parameter eingestellter Abstand ist. |
| FA-20 | Wenn ±30° vor dem Roboter ein Hindernis näher als ein per Parameter einstellbarer Abstand ist, bleibt Drehen und Rückwärtsfahren weiterhin möglich. | FA | Muss | POS-A2 | Wenn ein Hinderniss vor dem Roboter ist, kann er sich immernoch drehen und nach hinten fahren. |
| FA-21 | Alle Parameter die **motor_controller** hat, werden in einer **YAML-Datei** gespeichert und per **Launch-Datei** geladen. | FA | Muss | POS-Gemeinsame-Anforderung-an-alle-Nodes | Man kann die Werte der Parameter in einer **YAML-Datei** festlegen und muss sie nicht im Start-Command angeben. |

### A3: Lidar

Autor: Vladislav

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| FA-22 | Im Terminal müssen 8 Werte angezeigt werden. Anzahl gültiger Messpunkte, nächstes Objekt mit Entfernung & Winkel, kleinster Abstand je Sektor (vorne, hinten, links, rechts) und die gefahrene Strecke, die aus /odom gelesen wird. | FA | Muss | POS-A3 | Im Terminal werden die Werte die mit der Umgebung ca. übereinstimmen angezeigt. |
| FA-23 | Die Werte aus FA-22 müssen im Terminal aktualisiert werden und nicht jedesmal neu ausgegeben werden. | FA | Muss | POS-A3 | Die Werte müssen ein mal im Terminal angezeigt werden und aktualisiert werden. |
| FA-24 | Die Werte aus FA-22 müssen mindestens 5 mal pro Sekunde im Terminal aktualisiert werden. | FA  | Muss | POS-A3 | Die Werte werden mindestens 5 mal pro Sekunde aktualisiert. |
| FA-25 | Ungültige Werte (inf, NaN, Werte außerhalb  range_min/range_max) sollten als "Ungültiger Wert" angezeigt werden. | FA | Muss | POS-A3 | Wenn ein ungültiger Wert (inf, NaN, Werte außerhalb  range_min/range_max) erkannt wird, wird anstatt den Wert "Ungültiger Wert" ausgegeben. |

### A4: Kamera

Autor: Vladislav

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| FA-26 | Wenn eine Bildquelle vorhanen ist, sollte einmal pro Sekunde ein Bild gemacht werden und im Viewer angezeigt werden. | FA | Muss | POS-A4 | Im Viewer sollte jede Sekunde ein neues bild, welches von der Kamera gemacht wird, angezeigt werden. |
| FA-27 | Topic und Bildtyp sind Parameter, welche in config.yaml eingestellt werden können. | FA | Muss | POS-A4 | Nach dem ändern und speichern von den Parametern, sollten sie geupdated werden. |
| FA-28 | Mit einem Knopf im Viewer, kann das aktuelle Bild in einem ausgewählten Pfad gespeichert werden. | FA | Muss | POS-A4 | Nach dem drücken des Knopfes, erscheint das Bild im ausgewählten Pfad. |

### B1: Einfache Odometrie-Kartierung

Autor: Vladislav

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| FA-29 | `/scan` und `/odom` sollen als Eingabedaten für Karte benutzt werden. | FA | Muss | POS-B1 | Wenn die Karte aus `/scan` und `/odom` gemacht wird. |
| FA-30 | Die Karte ist ein Raster und soll aus Zellen gemacht werden, deren größe einstellbar ist. | FA | Muss | POS-B1 | Die Karte wird aus einstellbaren Zellen gemacht. |
| FA-31 | Jede Zelle kann einen Wert haben. -1 steht für unbekannt, 0 steht für frei und ein wert von 1 - 100 zeigt an wie viel von der Zelle belegt ist. | FA | Muss | POS-B1 | Jede Zelle zeigt den richtigen Wert an. |
| FA-32 | Jeder gültige Messpunkt wird aus dem Roboter-Koordinatensystem in das Karten-Koordinatensystem umgerechnet. | FA | Muss | POS-B1 | Das Roboter-Koordinatensystem wird ohne Fehler in das Karten-Koordinatensystem umgerechnet. |
| FA-33 | Für die umrechnung der Koordinatensysteme, werden Position und Ausrichtung (mit der Yaw ansicht) aus der Odometrie verwendet. | FA | Muss | POS-B1 | Die Daten für die umrechnung sind die Position und Ausrichtung von der Yaw ansicht, aus der Odometrie. |
| FA-34 | Die Zelle die am Messpunkt liegt, ist eine **belegte** Zelle. Die restlichen Zellen zwischen dem Roboter und dem Messpunkt sind **frei**. | FA | Muss | POS-B1 | Nur die Zelle am Messpunkt ist eine belegte Zelle, die restlichen sind frei. |
| FA-35 | Die Karte wird durchgehen live aktualisiert. | FA | Muss | POS-B1 | Die Karte akutalisiert sich. |
| FA-36 | Die Karte kann lokal als Bild gespeichert werden. | FA | Muss | POS-B1 | Z.B. per Knopfdruck wird die Karte lokal gespeichert. (z.b. als *CoolesBild.png*) |
| FA-37 | Die Karte wird unter `/map_baseline` veröffentlicht, damit sie nicht mit `/map` von slam_toolbox kollidiert. | FA | Muss | POS-B1 | Man findet die Karte unter `/map_baseline`. |
| FA-38 | Es sollen folgende Parameter existieren, Zellgröße, Kartengröße, Kartenursprung, maximale Reichweite und Sendeintervall. | FA | Muss | POS-B1 | Die Parameter existieren und speichern die richtigen Werte. |
| FA-39 | Die aktuelle Karte wird entweder periodisch oder per Anfrage, durch den `map_uploader`, ans Backend gesendet. | FA | Muss | POS-B1 | Das Backend kriegt die aktuelle Karte. |

**TODO:** Hinweise zur Umsetzung aufschreiben.

### B2: SLAM mit slam_toolbox

Autor: Christof

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium | STATUS |
|-|-|-|-|-|-|-|
| FA-40 |  Die `slam_toolbox` ist in der `Simulation` und am `physischen Roboter` Installiert und Startet. | FA | Muss | POS-B2 | `slam_toolbox` startet in der `Simulation` und am `physischen Roboter`. | [] |
| FA-41 |  Die Eingaben sind `/scan` und die `TF-Transformationen`. | FA | Muss | POS-B2 | Als Eingaben wird `/scan` und die `TF-Transformationen` verwendet. | [] |
| FA-42 |  Es wird geprüft, ob die Frames `odom`, `base_link` und der `Lidar-Frame?` vorhanden sind. | FA | Muss | POS-B2 | Die Frames `odom`, `base_link` und der `Lidar-Frame` sind  vorhanden. | [] |
| FA-43 |  In der Simulation muss `use_sim_time` aktiviert sein; am echten Roboter wird die reale ROS-Zeit verwendet. | FA | Muss | POS-B2 | In der Simulation ist `use_sim_time` aktiviert, am echten Roboter wird die reale ROS-Zeit verwendet. | [] |
| FA-44 |  `slam_toolbox` veröffentlicht die Karte als `nav_msgs/OccupancyGrid` auf `/map` | FA | Muss | POS-B2 | `nav_msgs/OccupancyGrid` wird auf `/map` gepublished. | [] |
| FA-45 |  Die korrigierte Transformation `map` -> `odom` wird von `slam_toolbox` bereitgestellt. | FA | Muss | POS-B2 | Die korrigierte Transformation `map` -> `odom` wird von `slam_toolbox` bereitgestellt. | [] |
| FA-46 |  Zeigt die Karte mit `RViz2` an. Prüft dabei Fixed Frame map und fügt Map, LaserScan und TF hinzu. | FA | Muss | POS-B2 | Map, LaserScan und TF wurde hinzugefügt, außerdem die Prüfung des Fixed Frame map mithilfe eines screenshots und ggf zusätzlicher erklärung belegt. | [] |
| FA-47 |  Fahrt eine Route, die an einem Ort vorbeiführt und später in dessen Nähe zurückkehrt. Dokumentiert, ob eine Loop Closure sichtbar wird und wie sie die Karte verändert. | FA | Muss | POS-B2 | Ein Video oder mehrer Bilder mit zusätzlichem Ton oder Text in dem erklärt wird, ob eine Loop Closure sichtbar wird und wie sie die Karte verändert.  | [] |
| FA-48 |  Vergleicht die SLAM-Karte aus B2 mit der Odometrie-Baseline aus B1: Wandversatz, geschlossene Ecken, Drift und Kartenqualität. | FA | Muss | POS-B2 | Mit Bildern muss der unterschied zwischen der SLAM-Karte aus B2 und der Odometrie-Baseline aus B1, gezeigt und erläutert werden, besonders Wandversatz, geschlossene Ecken, Drift und Kartenqualität muss dabei herausgehoben werden.  | [] |
| FA-49 |  Die finale Karte wird über den Map-Saver gespeichert. Geprüft wird, dass Kartenbild und YAML-Metadaten erzeugt werden. | FA | Muss | POS-B2 | Prüfergebnisse müssen in Forme mehreren Screenshots dargestellt und bewiesen werden.  | [] |


### C: Backend mit FastAPI

Autor: Alexei

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| FA-50  | Das Backend muss über `POST /maps` eine neue Karte im JSON-Format entgegennehmen und speichern.                                                                                                                    | FA  | Muss      | POS-C  | Eine gültige Anfrage liefert den Statuscode 201 und die ID der neuen Karte. Die Karte ist danach über `GET /maps/{id}` abrufbar.                                                                      |
| FA-51  | Das Backend muss über `GET /maps` eine Liste aller gespeicherten Karten ohne Rasterdaten liefern.                                                                                                                  | FA  | Muss      | POS-C  | Die Antwort hat den Statuscode 200 und enthält alle gespeicherten Karten mit ihren Metadaten. Kein Eintrag enthält Rasterdaten. Ohne gespeicherte Karten ist die Liste leer.                          |
| FA-52  | Das Backend muss über `GET /maps/{id}` genau eine Karte mit allen Metadaten und Rasterdaten liefern.                                                                                                               | FA  | Muss      | POS-C  | Die Antwort hat den Statuscode 200. Metadaten und Rasterdaten stimmen mit den gespeicherten Daten überein.                                                                                            |
| FA-53  | Das Backend muss über `DELETE /maps/{id}` eine gespeicherte Karte löschen.                                                                                                                                         | FA  | Muss      | POS-C  | Die Antwort hat den Statuscode 204. Ein anschließendes `GET /maps/{id}` liefert 404 und die Karte fehlt in `GET /maps`.                                                                               |
| FA-54  | Das Backend muss über `GET /health` seinen Status liefern.                                                                                                                                                         | FA  | Muss      | POS-C  | Bei laufendem Backend hat die Antwort den Statuscode 200 und enthält ein Statusfeld (z. B. `{"status": "ok"}`).                                                                                       |
| FA-55  | Eine Karte muss mindestens aus folgenden Feldern bestehen: ID, Name, Erstellungszeitpunkt, Quelle (`odometry_baseline` oder `slam_toolbox`), Frame, Zellgröße, Breite, Höhe, Ursprung (x, y, yaw) und Rasterdaten. | FA  | Muss      | POS-C  | Die Antwort von `GET /maps/{id}` enthält jedes dieser Felder.                                                                                                                                         |
| FA-56  | Das Backend muss die ID einer neuen Karte selbst vergeben.                                                                                                                                                         | FA  | Muss      | POS-C  | Zwei nacheinander gespeicherte Karten haben unterschiedliche IDs. Eine in der Anfrage mitgeschickte ID wird nicht übernommen.                                                                         |
| FA-57  | Das Backend muss alle Eingaben mit Pydantic-Modellen validieren und fehlerhafte Daten ablehnen.                                                                                                                    | FA  | Muss      | POS-C  | Eine Anfrage mit fehlendem Pflichtfeld oder falschem Datentyp liefert den Statuscode 422. Es wird keine Karte gespeichert.                                                                            |
| FA-58  | Das Backend muss prüfen, ob die Rasterdaten zur Kartengröße passen: Die Anzahl der Zellen muss Breite × Höhe entsprechen und jede Zelle muss den Wert -1 oder einen Wert von 0 bis 100 haben.                      | FA  | Soll      | POS-C  | Eine Anfrage mit falscher Zellenanzahl oder einem Wert außerhalb des Bereichs liefert den Statuscode 422.                                                                                             |
| FA-59  | Das Backend muss bei Zugriff auf eine nicht vorhandene Karten-ID einen Fehler melden.                                                                                                                              | FA  | Muss      | POS-C  | `GET /maps/{id}` und `DELETE /maps/{id}` mit einer unbekannten ID liefern den Statuscode 404.                                                                                                         |
| FA-60  | Das Backend muss die Karten in einer Datenbank (SQLite) dauerhaft speichern.                                                                                                                                       | FA  | Muss      | POS-C  | Nach einem Neustart des Backends liefert `GET /maps` dieselben Karten wie vor dem Neustart.                                                                                                           |
| FA-61  | Die schreibenden Endpunkte (`POST /maps`, `DELETE /maps/{id}`) müssen durch einen API-Schlüssel im HTTP-Header geschützt sein.                                                                                     | FA  | Muss      | POS-C  | Eine Anfrage ohne oder mit falschem Schlüssel liefert den Statuscode 401 und ändert keine Daten. Mit richtigem Schlüssel wird die Anfrage ausgeführt. Lesende Endpunkte funktionieren ohne Schlüssel. |
| FA-62  | Der API-Schlüssel muss über eine Umgebungsvariable oder eine nicht eingecheckte Datei konfiguriert werden.                                                                                                         | FA  | Muss      | POS-C  | Im Repository steht kein Schlüssel, nur eine Vorlage (`.env.example`). Nach dem Ändern der Umgebungsvariable und einem Neustart gilt der neue Schlüssel.                                              |
| FA-63  | Das Backend muss eine automatisch erzeugte API-Dokumentation unter `/docs` bereitstellen.                                                                                                                          | FA  | Muss      | POS-C  | `/docs` ist im Browser erreichbar und zeigt alle fünf Endpunkte.                                                                                                                                      |
| NFA-01 | Das Backend muss in einem eigenen GitHub-Repository liegen und auf jedem Rechner mit Python ohne ROS startbar sein.                                                                                                | NFA | Muss      | POS-C  | Auf einem Rechner ohne ROS-Installation startet das Backend nach der Anleitung in der README und `GET /health` liefert 200.                                                                           |
| NFA-02 | Das Backend muss automatisierte Tests mit pytest und dem FastAPI-Testclient haben.                                                                                                                                 | NFA | Muss      | POS-C  | `pytest` läuft ohne Fehler durch. Es gibt mindestens einen Test pro Endpunkt und je einen Test für die Fehlerfälle 401, 404 und 422.                                                                  |
| NFA-03 | Das Datenformat einer Karte muss in der README dokumentiert sein.                                                                                                                                                  | NFA | Muss      | POS-C  | Die README enthält je eine Beispiel-Anfrage und eine Beispiel-Antwort für `POST /maps`.                                                                                                               |
|        |                                                                                                                                                                                                                    |     |           |        |                                                                                                                                                                                                       |
|        |                                                                                                                                                                                                                    |     |           |        |                                                                                                                                                                                                       |
| FA-64  | Der Node `map_uploader` muss die ausgewählte Kartenaufnahme (Baseline oder SLAM) per HTTP-Anfrage `POST /maps` an das Backend senden.                                                                              | FA  | Muss      | POS-C  | Nach dem Auslösen einer Aufnahme erscheint die Karte mit der richtigen Quelle in `GET /maps`.                                                                                                         |
| FA-65  | Die Backend-Adresse und der API-Schlüssel müssen Parameter des Nodes `map_uploader` sein.                                                                                                                          | FA  | Muss      | POS-C  | Nach dem Ändern der Backend-Adresse in der Parameterdatei und einem Neustart des Nodes sendet er an die neue Adresse. Der Schlüssel steht nicht im Repository.                                        |
| FA-66  | Wenn das Backend nicht erreichbar ist, darf der Node `map_uploader` nicht abstürzen. Er muss den Fehler melden und das Senden später erneut versuchen.                                                             | FA  | Muss      | POS-C  | Bei gestopptem Backend läuft der Node weiter und gibt eine Fehlermeldung im Log aus. Nach dem Start des Backends wird die Karte ohne Neustart des Nodes übertragen.                                   |
| FA-67 | Wenn der Node `map_uploader` auf die HTTP-Anfrage `POST /maps` eine erfolgreiche Antwort (201) erhält, soll er die ID der erstellten Karte loggen. | FA  | Soll | Eigen | Wenn `map_uploader` eine erfolgreiche Antwort (201) auf `POST /maps` erhält, loggt er die ID der im Backend erstellten Karte. |

### D: Viewer

Autor: Alexei

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium                                                                                            |
|---|---|---|---|---|---|
| FA-68  | Der Viewer muss die Liste aller gespeicherten Karten über `GET /maps` vom Backend abrufen und anzeigen. | FA  | Muss | POS-D  | Nach dem Öffnen des Viewers stehen alle Karten aus `GET /maps` in der Liste. |
| FA-69  | Wenn eine Karte ausgewählt wird, muss der Viewer ihr Raster grafisch anzeigen: unbekannte, freie und belegte Zellen in unterschiedlichen Farben. | FA | Muss | POS-D | Nach dem Klick auf eine Karte wird sie als Bild angezeigt: unbekannt hellgrau, frei weiß, belegt schwarz. |
| FA-70  | Zur ausgewählten Karte müssen Name, Erstellungszeit, Zellgröße und Größe angezeigt werden. | FA  | Muss | POS-D | Neben der Karte stehen Name, Erstellungszeit, Zellgröße in Metern und Größe (Breite × Höhe). |
| FA-71  | Die Kartenliste muss per Schaltfläche oder Taste aktualisiert werden können. | FA | Muss | POS-D | Eine neu gespeicherte Karte erscheint nach einem Klick auf „Aktualisieren“ oder der Taste `R` in der Liste. |
| FA-72  | Wenn das Backend nicht erreichbar ist, muss der Viewer eine verständliche Fehlermeldung anzeigen. | FA | Muss | POS-D  | Bei gestopptem Backend erscheint die Meldung „Backend nicht erreichbar“. Der Viewer stürzt nicht ab. |
| NFA-04 | Der Viewer muss in einem eigenen GitHub-Repository liegen und ohne ROS lauffähig sein. | NFA | Muss | POS-D | Auf einem Rechner ohne ROS startet der Viewer nach der Anleitung in der README. |


### Non Functional Requirements

Autor: Tobias

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|---|---|---|---|---|---|
| NFA-05 | Wenn der Roboter sich bewegt, muss es immer eine Person mit Zugriff auf die Bremse geben. | NFA | Muss | POS-8 | Wenn der Roboter sich bewegt, muss eine Person immer aktiv an der Steuerung stehen, um im Notfall die Bremse (Leertaste, q, STRG+C) betätigen zu können. |
| NFA-06 | Der Roboter wird nur auf freien Flächen ohne Gefahren von physischen Abstürzen (nicht Programmabsturz) bewegt. | NFA | Muss | POS-8 | Wenn der Roboter gefahren wird, muss von den beaufsichtigenden Personen sichergestellt werden, dass es keine Gefahren gibt, wo der Roboter abstürzen kann (wie Kanten, Treppen, etc.). |
| NFA-07 | Der Akku des Roboters wird nur mit einem für den Turtlebot3 Burger bestimmten Ladegerät geladen werden. | NFA | Muss | POS-8 | Der Akku wird nicht mit 3rd Party Ladegeräten geladen werden, nur mit einem mitgelieferten Ladegerät für den Turtlebot3 Burger. |
| NFA-08 | Der Akku des Roboters wird nur unter Beaufsichtigung einer Person geladen, damit im Notfall schnell reagiert werden kann. | NFA | Muss | POS-8 | Während des Ladens muss immer eine Person anwesend sein, die im Fall von Problemen (z.B. Aufblähen des Akkus) eingreifen kann. |
| NFA-09 | Beschädigte oder aufgeblähte Akkus werden nicht für den Roboter verwendet. | NFA | Muss | Eigen | Vor Verwendung eines Akkus wird dieser auf visuelle Schäden überprüft, wenn dieser in irgendeiner Weise beschädigt ist, wird dieser nicht verwendet und gemeldet. |

## Use Cases und User Stories
### User Stories

Autor: Tobias

| ID | User Story | Use Case ID |
|---|---|---|
| US-01 | Als **Bediener des Roboters** möchte ich, dass **Karten erstellt und an das Backend gesendet werden**, damit **diese später wieder angesehen werden können.** | UC-01 |
| US-02 | Als **Bediener des Roboters** möchte ich **den Roboter steuern können**, um **eine Karte von einem größeren Bereich zu erstellen.** | UC-02 |
| US-03 | Als **Kartenbetrachter** möchte ich **einen Viewer**, um **Karten im Browser anzusehen.** | UC-03 |
| US-04 | Als **Bediener des Roboters** möchte ich **einen automatischen Stopp, wenn vor dem Roboter etwas näher als ein einstellbarer Abstand ist**, um **zu verhindern, dass der Roboter durch Kollisionen beim Vorwärtsfahren beschädigt wird.** | UC-04 |
| US-05 | Als **Benutzer des Gesamtsystems** möchte ich **für jeden Teil eine Dokumentation**, um **Informationen zu bekommen, wie man die Packages, das Backend und den Viewer benutzt.** | UC-05 |

### Use Cases:

#### Use Case 1:

Autor: Tobias

- ID
    - UC-01
- Name
    - Karte erstellen und an das Backend übertragen
- Akteure
    - Bediener des Roboters
    - **TODO: Sind Backend und map_uploader auch Akteuere?**
- Ziel
    - Der Akteur **Bediener des Roboters** will eine Karte erstellen und an das Backend übertragen
- Vorbedingungen
    - Verbindung mit dem Roboter
- Auslöser
    - Der Node **map_uploader** wird gestartet
- Hauptablauf
    1. Der **Bediener** wählt eine Kartenquelle (SLAM oder Baseline).
    2. Der **Bediener** fährt durch den Raum, wobei die lokale Karte aktualisiert wird, bis ein Snapshot ausgelöst wird.
    3. Der Node **map_uploader** erstellt aus der aktuellen Karte vom Quell-Topic ein JSON (Raster, Metadaten, Quelle, Zeitstempel).
    4. Der Node **map_uploader** sendet POST /maps mit X-API-KEY an Backend.
        <ol type="a">
        <li>Das Backend überprüft, ob der API-Schlüssel gültig ist.</li>
        <li>Das Backend überprüft, ob die Daten gültig sind.</li>
        <li>Das Backend speichert die Karte in der Datenbank</li>
        <li>Das Backend gibt <b>201 Created</b> mit Karten-ID zurück</li>
        </ol>
    5. Der Node **map_uploader** loggt die zurückgegebene Karten-ID
- Alternativ- und Fehlerabläufe
    - 4\. Backend nicht erreichbar:
        - 1\. map_uploader loggt den Fehler.
        - 2\. map_uploader wartet das Retry-Intervall ab und macht dann wieder **Schritt 4**
    - 4.a. API-Schlüssel ist ungültig:
        - 1\. Das Backend gibt **401 Unauthorized** zurück
        - 2\. map_uploader loggt den Fehler: **API-Schlüssel ungültig**
    - 4.b. Daten sind ungültig:
        - 1\. Das Backend gibt **422 Unprocessable Content** zurück
        - 2\. map_uploader loggt den Fehler: **Daten ungültig**
- Nachbedingung
    - Karte ist auf Backend gespeichert
- Zugehörige Requirements
    - Schritt 1 BASELINE: FA-29 - FA-39
    - Schritt 1 SLAM: FA-40 - FA-49
    - Schritt 2 Fahren: FA-01 - FA-12
    - Schritt 3: FA-39, FA-49
    - Schritt 4: FA-64
        - a: FA-61
        - b: FA-55, FA-57, FA-58
        - c: FA-60
        - d: FA-50
    - Schritt 5: FA-67
    - Fehler 4: FA-66
    - Fehler 4.a: FA-61
    - Fehler 4.b: FA-55, FA-57, FA-58

#### Use Case 2:

Autor: Tobias

- ID
    - UC-02
- Name
    - Roboter steuern
- Akteure
    - Bediener des Roboters
    - **TODO: sind keyboard_teleop und motor_controller auch akteuere?**
- Ziel
    - Der Akteur **Bediener des Roboters** will mit dem Roboter herumfahren können
- Vorbedingungen
    - Verbindung mit dem Roboter
- Auslöser
    - Die Nodes **keyboard_teleop** und **motor_controller** werden gestartet
- Hauptablauf
    1. Der **Bediener** drückt eine Taste
    2. Der Node  **keyboard_teleop** verarbeitet die Tasteneingaben zu einer Linearen und Angularen Geschwindigkeit
    3. Der Node **keyboard_teleop** erstellt eine **Twist** Nachricht mit den Geschwindigkeiten die auf **/cmd_vel_key** veröffentlicht werden
    4. Der Node **motor_controller** erhält die **Twist** Nachricht auf **/cmd_vel_key** und überprüft, ob die erhaltenen Geschwindigkeiten innerhalb der einstellbaren Parametern für maximale Geschwindigkeiten sind.
    5. Der Node **motor_controller** erhält die **LaserScan** Nachricht auf **/scan** und überprüft, ob ±30° vor dem Roboter nichts näher als ein einstellbarer Abstand ist
    6. Der Node **motor_controller** erstellt eine **TwistStamped** oder **Twist** Nachricht (einstellbar per Parameter) mit u.a. den Geschwindigkeiten die auf **/cmd_vel** veröffentlicht werden

- Alternativ- und Fehlerabläufe
    - 1\. Keine registrierte Taste (W, A, S, D, Pfeiltasten, Leertaste, E, Q) gedrückt
        - 1\. Der Tasteninput wird registriert (keine Geschwindigkeitsveränderung)
    - 1\. Beendungstaste Q wird gedrückt
        - 1\. Der Node **keyboard_teleop** veröffentlicht eine letzte Nachricht mit nur Geschwindigkeiten von 0.0
        - 2\. Normal weiter
    - 4\. Der Node **motor_controller** erhällt länger als eine einstellbaren Abstand keine Nachrichten auf **/cmd_vel_key** (Watchdog):
        - 1\. Alle Geschwindigkeiten werden auf 0 gesetzt
        - 2\. Normal weiter
    - 4\. Die erhaltenen Geschwindigkeiten sind außerhalb der einstellbaren Parametern für maximale Geschwindigkeiten
        - 1\. Die betroffene Geschwindigkeit(en) wird/werden auf die Maximalgeschwindigkeit Reduziert 
        - 2\. Normal weiter
    - 5\. ±30° vor dem Roboter ist etwas näher als ein einstellbarer Abstand
        - 1\. Bewegung nach vorne wird blockiert, der Rest (Rückwärts, drehen) darf bleibt.
        - 2\. Normal weiter
- Nachbedingung
    - Der Roboter fährt den Tasteninputs entsprechend
- Zugehörige Requirements
    - FA-01 - FA-12
    - NFA-05 - NFA-06

#### Use Case 3:

Author: Alexei
- ID
    - UC-03
- Name
    - Karte im Browser ansehen
- Akteure
    - Kartenbetrachter
- Ziel
    - Der Akteur Kartenbetrachter will eine gespeicherte Karte im Browser ansehen
- Vorbedingungen
    - Das Backend läuft
    - Der Viewer ist gestartet und kennt die Backend-Adresse
- Auslöser
    - Der Kartenbetrachter öffnet den Viewer im Browser
- Hauptablauf
    1. Der Viewer sendet GET /maps an das Backend
    2. Das Backend gibt 200 OK mit der Liste aller Karten (ohne Rasterdaten) zurück
    3. Der Viewer zeigt die Kartenliste an
    4. Der Kartenbetrachter wählt eine Karte aus
    5. Der Viewer sendet GET /maps/{id} an das Backend
    6. Das Backend gibt 200 OK mit Metadaten und Rasterdaten zurück
    7. Der Viewer zeichnet das Raster (unbekannt hellgrau, frei weiß, belegt schwarz)
    8. Der Viewer zeigt Name, Erstellungszeit, Zellgröße und Größe an
- Alternativ- und Fehlerabläufe
    - 1\. Backend nicht erreichbar (auch bei Schritt 5):
        - 1\. Der Viewer zeigt „Backend nicht erreichbar“ an und stürzt nicht ab
    - 2\. Keine Karten gespeichert:
        - 1\. Der Viewer zeigt eine leere Liste an
    - 4\. Der Kartenbetrachter klickt „Aktualisieren“ oder drückt die Taste `R`:
        - 1\. Weiter bei Schritt 1
    - 6\. Die Karte wurde inzwischen gelöscht:
        - 1\. Das Backend gibt 404 Not Found zurück
        - 2\. Der Viewer zeigt eine Fehlermeldung an
- Nachbedingung
    - Die ausgewählte Karte wird angezeigt, die Daten im Backend bleiben unverändert
- Zugehörige Requirements
    - Schritt 1-3: FA-51, FA-68
    - Schritt 5-7: FA-52, FA-69
    - Schritt 8: FA-70
    - Fehler 1: FA-72
    - Alternativ 4: FA-71
    - Fehler 6: FA-59
    - Allgemein: NFA-04

#### Use Case 4:

TODO

- ID
- Name
- Akteure
- Ziel
- Vorbedingungen
- Auslöser
- Hauptablauf
- Alternativ- und Fehlerabläufe
- Nachbedingung
- Zugehörige Requirements

#### Use Case 5:

- ID
- Name
- Akteure
- Ziel
- Vorbedingungen
- Auslöser
- Hauptablauf
- Alternativ- und Fehlerabläufe
- Nachbedingung
- Zugehörige Requirements

### Use Case Diagramm:
### Use Case Beschreibung:

## Aktivitätsdiagramm

Autor: TODO

![Diagramme/Aktivitätsdiagramm_1.png](Diagramme/Aktivitätsdiagramm_1.png)

![Diagramme/Aktivitätsdiagramm_2.png](Diagramme/Aktivitätsdiagramm_2.png)

## Sequenzdiagramm

Autor: Tobias

![Diagramme/sequenzdiagramm.png](Diagramme/sequenzdiagramm.png)

## Komponentendiagramm

Autor: Christof
![Diagramme/ComponentDiagram.png](Diagramme/ComponentDiagram.png)

## ER-Diagramm

Autor: Vladislav

![Diagramme/ERM.png](Diagramme/ERM.png)

## Ressourcenplan
## Zeitplan
