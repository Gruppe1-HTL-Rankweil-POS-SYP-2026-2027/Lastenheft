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

| ID    | Anforderung                                                                                                                                                                                                                                                      | Typ | Priorität | Quelle | Abnahmekriterium                                                                                                                                                                                                                                                                                                                                                                        |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | --------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FA-01 | **TODO: Braucht man das?** Ein Computer kann sich per DDS von ROS2 zu dem Roboter verbinden.                                                                                                                                                                     | FA  | Muss      | POS-A1 | Ein Computer kann sich mit dem Roboter verbinden                                                                                                                                                                                                                                                                                                                                        |
| FA-02 | In einem Terminal in dem **keyboard_teleop** ausgeführt wird, werden alle Tasteninputs ohne das nach jedem Input Enter gedrückt werden muss, gelesen.                                                                                                            | FA  | Muss      | POS-A1 | Die Tasteneingaben werden eingelesen, ohne das man danach Enter drücken muss.                                                                                                                                                                                                                                                                                                           |
| FA-03 | Der Node **keyboard_teleop** kann durch Drücken der Taste q beendet werden.                                                                                                                                                                                      | FA  | Muss      | POS-A1 | Wenn im Terminal in dem **keyboard_teleop** läuft q gedrückt wird, wird **keyboard_teleop** beendet.                                                                                                                                                                                                                                                                                    |
| FA-04 | Wenn **keyboard_teleop** beendet wird, ist das Terminal wieder normal benutzbar.                                                                                                                                                                                 | FA  | Muss      | POS-A1 | Wenn **keyboard_teleop** beendet wird, kann das Terminal wieder normal benutzt werden.                                                                                                                                                                                                                                                                                                  |
| FA-05 | Die Bewegungen des Roboters werden durch drücken der Leertaste auf dem verbunden Computer gestoppt.                                                                                                                                                              | FA  | Muss      | POS-A1 | Wenn die Leertaste gedrückt wird, werden die Bewegungen des Roboters gestoppt und er bleibt stehen.                                                                                                                                                                                                                                                                                     |
| FA-06 | **TODO: Ist das noch benötigt?** Die Fahrgeschwindigkeit (linear velocity) des Roboters beträgt maximal der Sollgeschwindigkeit (**TODO: Oder Parameter mit max geschwindigkeit**).                                                                              | FA  | Muss      | POS-A1 | Die Fahrgeschwindigkeit des Roboters kann nicht größer als die in Sollgeschwindigkeit sein.                                                                                                                                                                                                                                                                                             |
| FA-07 | Die Sollgeschwindigkeit des Roboters kann im **keyboard_teleop** Terminal zur Laufzeit mithilfe der Tasten W und S in 10% (% von der maximalen Geschwindigkeit die der Roboter fahren kann (0.22m/s)) Schritten geändert werden.                                 | FA  | Muss      | POS-A1 | Wenn man W drückt, wird die Sollgeschwindigkeit um 10% der maximalen Geschwindigkeit die der Roboter fahren kann erhöht. Wenn man S drückt, wird die Sollgeschwindigkeit um 10% verkleinert. Die Sollgeschwindigkeit ist im Intervall [0m/s;0.22m/s]                                                                                                                                    |
| FA-08 | **keyboard_teleop** zeigt in der Ausgabe an, was die aktuelle **Soll**- und **Fahr**geschwindigkeit ist.                                                                                                                                                         | FA  | Muss      | POS-A1 | Wenn man **keyboard_teleop** ausführt, kann man sehen, was die aktuelle Soll und Fahrgeschwindigkeit ist.                                                                                                                                                                                                                                                                               |
| FA-09 | **keyboard_teleop** zeigt in der Ausgabe an, was die Winkelgeschwindigkeit ist.                                                                                                                                                                                  | FA  | Muss      | POS-A1 | Wenn man **keyboard_teleop** ausführt, kann man sehen, was die aktuelle Winkelgeschwindigkeit ist                                                                                                                                                                                                                                                                                       |
| FA-10 | Wenn im **keyboard_teleop** Terminal des verbundenen Computers die Pfeiltaste nach oben oder die Pfeiltaste nach unten gedrückt wird, wird die Fahrgeschwindigkeit (linear velocity x) auf (bei Pfeiltaste nach unten negative) **Sollgeschwindigkeit** gesetzt. | FA  | Muss      | POS-A1 | Wenn man Pfeiltaste nach oben drückt, fährt der Roboter mit der Sollgeschwindigkeit nach vorne. Wenn man Pfeiltaste nach unten drückt, fährt der Roboter mit der Sollgeschwindigkeit nach hinten. Der Roboter bleibt erst stehen, wenn q (**keyboard_teleop** beenden) oder Leertaste (Alle movements beenden) gedrückt wird.                                                           |
| FA-11 | Wenn im **keyboard_teleop** Terminal des verbundenen Computers die Pfeiltaste nach links oder nach rechts gedrückt wird, wird die Winkelgeschwindigkeit auf (bei rechts -) 1 rad/s gesetzt.                                                                      | FA  | Muss      | POS-A1 | Wenn man die Pfeiltaste nach links drückt, dreht sich der Roboter nach links. Wenn man die Pfeiltaste nach rechts drückt dreht der Roboter sich nach rechts. Der Roboter hört sich erst auf zu drehen, wenn Leertaste oder q gedrückt wird.                                                                                                                                             |
| FA-12 | Wenn mehrere Bewegungstasten nacheinander gedrückt werden, die die gleiche Achse kontrollieren, zählt nur die zuletzt gedrückte.                                                                                                                                 | FA  | Muss      | POS-A1 | Wenn man zuerst Pfeiltaste nach rechts und danach Pfeiltaste nach links drückt, dann dreht sich der Roboter nach links. Das gleiche mit Pfeiltaste nach oben/unten.                                                                                                                                                                                                                     |
| FA-13 | Wenn die Fahrgeschwindigkeit negativ (Roboter fährt rückwärts) ist, wird die Winkelgeschwindigkeit mit -1 multipliziert.                                                                                                                                         | FA  | Muss      | POS-A1 | Wenn man die Pfeiltaste nach links und die Pfeiltaste nach unten gleichzeitig drückt, dann bewegt sich der Roboter nach hinten und nach links, das Gleiche bei Pfeiltaste nach rechts und Pfeiltaste nach unten, nur nach hinten rechts. Bei Pfeiltaste nach Oben und Pfeiltaste nach links oder nach rechts soll der Roboter sich Vorwärts und in die Richtung der Pfeiltaste bewegen. |
| FA-14 | Das Movement wird in **geometry_msgs/Twist** Nachrichten (lineare und angulare Velocity) mit ca. **10 Hz** auf den Topic **/cmd_vel_key** veröffentlicht.                                                                                                        | FA  | Muss      | POS-A1 | Auf dem Topic /cmd_vel_key wird in ca. 10 Hz Abständen die lineare und angulare Velocity in **geometry_msgs/Twist** Nachrichten gepulished.                                                                                                                                                                                                                                             |

### A2: MOTOR

Autor: Christof

| ID    | Anforderung                                                                                                                 | Typ | Priorität | Quelle | Abnahmekriterium                                                                         |
| ----- | --------------------------------------------------------------------------------------------------------------------------- | --- | --------- | ------ | ---------------------------------------------------------------------------------------- |
| FA-15 | Abonniert /cmd_vel_key                                                                                                      | FA  | Muss      | POS-A2 | Fehler wenn /cmd_vel_key nicht lesbar                                                    |
| FA-16 | Abonniert /scan                                                                                                             | FA  | Muss      | POS-A2 | Fehler wenn /scan nicht lesbar                                                           |
| FA-17 | Veröffentlicht geometry_msgs/TwistStamped auf /cmd_vel                                                                      | FA  | Muss      | POS-A2 | man bekommt bei /cmd_vel die richtigen daten                                             |
| FA-18 | man kann maximale lineare und Winkelgeschwindichkeiten in einem Parameter ändern                                            | FA  | Muss      | POS-A2 | es gibt Parameter zur anpassung der Maximalen Winkel und Linearen-Geschwindichkeit       |
| FA-19 | wenn länger als eine in einem Parameter festlegbare Zeit keinen Bfehl kommt wird gestoppt                                   | FA  | Muss      | POS-A2 | Der Roboter stoppt nach beenden der Steuerung inerhalb der gewünschten Zeit              |
| FA-20 | Vorwärtsfahrt wird gesperrt, wenn vorne (±30°) ein Hindernis näher als ein in einem Parameter einstellbarer Abstand ist.    | FA  | Muss      | POS-A2 | Roboter stoppt wen inerhalb des gewünschten bereichs vor ihm ein Hinderniss erkannt wird |
| FA-21 | wenn roboter Wegen eines Hindernisses vor ihm nicht weiterfahren kann, bleibt drehen und Rückwärtsfahren weiterhin möglich. | FA  | Muss      | POS-A2 | Roboter kann trotz hinderniss vor ihm nach hinten fahren der sich drehen                 |

### A3: Lidar

Autor: Vladislav

| ID    | Anforderung                                                                                                                                                                                                                         | Typ | Priorität | Quelle | Abnahmekriterium                                                                                                                            |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| FA-22 | Im Terminal müssen 8 Werte angezeigt werden. Anzahl gültiger Messpunkte, nächstes Objekt mit Entfernung & Winkel, kleinster Abstand je Sektor (vorne, hinten, links, rechts) und die gefahrene Strecke, die aus /odom gelesen wird. | FA  | Muss      | POS-A3 | Im Terminal werden die Werte die mit der Umgebung ca. übereinstimmen angezeigt.                                                             |
| FA-23 | Die Werte aus FA-22 müssen im Terminal aktualisiert werden und nicht neu ausgegeben werden.                                                                                                                                         | FA  | Muss      | POS-A3 | Die Werte müssen ein mal im Terminal angezeigt werden und aktualisiert werden.                                                              |
| FA-24 | Die Werte aus FA-22 müssen mindestens 5 mal pro Sekunde im Terminal aktualisiert werden.                                                                                                                                            | FA  | Muss      | POS-A3 | Die Werte werden mindestens 5 mal pro Sekunde aktualisiert.                                                                                 |
| FA-25 | Ungültige Werte (inf, NaN, Werte außerhalb  range_min/range_max) sollten als "Ungültiger Wert" angezeigt werden.                                                                                                                    | FA  | Muss      | POS-A3 | Wenn ein ungültiger Wert (inf, NaN, Werte außerhalb  range_min/range_max) erkannt wird, wird anstatt den Wert "Ungültiger Wert" ausgegeben. |

### A4: Kamera

Autor: Vladislav

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|-|-|-|-|-|-|
| FA-26 | Wenn eine Bildquelle vorhanen ist, sollte einmal pro Sekunde ein Bild gemacht werden und im Viewer angezeigt werden. | FA | Muss | POS-A4 | Im Viewer sollte jede Sekunde ein neues bild, welches von der Kamera gemacht wird, angezeigt werden. |
| FA-27 | Topic und Bildtyp sind Parameter, welche in config.yaml eingestellt werden können. | FA | Muss | POS-A4 | Nach dem ändern und speichern von den Parametern, sollten sie geupdated werden. |
| FA-28 | Mit einem Knopf im Viewer, kann das aktuelle Bild in einem ausgewählten Pfad gespeichert werden. | FA | Muss | POS-A4 | Nach dem drücken des Knopfes, erscheint das Bild im ausgewählten Pfad. |

### B1: Einfache Odometrie-Kartierung

Autor: Vladislav

| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium |
|-|-|-|-|-|-|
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
| ID | Anforderung | Typ | Priorität | Quelle | Abnahmekriterium | STATUS |
|-|-|-|-|-|-|-|
| FA-B012 |  Die `slam_toolbox` ist in der `Simulation` und am `physischen Roboter` Installiert und Startet. | FA | Muss | POS-B2 | `slam_toolbox` startet in der `Simulation` und am `physischen Roboter`. | [] |
| FA-B013 |  Die Eingaben sind `/scan` und die `TF-Transformationen`. | FA | Muss | POS-B2 | Als Eingaben wird `/scan` und die `TF-Transformationen` verwendet. | [] |
| FA-B014 |  Es wird geprüft, ob die Frames `odom`, `base_link` und der `Lidar-Frame?` vorhanden sind. | FA | Muss | POS-B2 | Die Frames `odom`, `base_link` und der `Lidar-Frame` sind  vorhanden. | [] |
| FA-B015 |  In der Simulation muss `use_sim_time` aktiviert sein; am echten Roboter wird die reale ROS-Zeit verwendet. | FA | Muss | POS-B2 | In der Simulation ist `use_sim_time` aktiviert, am echten Roboter wird die reale ROS-Zeit verwendet. | [] |
| FA-B016 |  `slam_toolbox` veröffentlicht die Karte als `nav_msgs/OccupancyGrid` auf `/map` | FA | Muss | POS-B2 | `nav_msgs/OccupancyGrid` wird auf `/map` gepublished. | [] |
| FA-B017 |  Die korrigierte Transformation `map` -> `odom` wird von `slam_toolbox` bereitgestellt. | FA | Muss | POS-B2 | Die korrigierte Transformation `map` -> `odom` wird von `slam_toolbox` bereitgestellt. | [] |
| FA-B018 |  Zeigt die Karte mit `RViz2` an. Prüft dabei Fixed Frame map und fügt Map, LaserScan und TF hinzu. | FA | Muss | POS-B2 | Map, LaserScan und TF wurde hinzugefügt, außerdem die Prüfung des Fixed Frame map mithilfe eines screenshots und ggf zusätzlicher erklärung belegt. | [] |
| FA-B019 |  Fahrt eine Route, die an einem Ort vorbeiführt und später in dessen Nähe zurückkehrt. Dokumentiert, ob eine Loop Closure sichtbar wird und wie sie die Karte verändert. | FA | Muss | POS-B2 | Ein Video oder mehrer Bilder mit zusätzlichem Ton oder Text in dem erklärt wird, ob eine Loop Closure sichtbar wird und wie sie die Karte verändert.  | [] |
| FA-B020 |  Vergleicht die SLAM-Karte aus B2 mit der Odometrie-Baseline aus B1: Wandversatz, geschlossene Ecken, Drift und Kartenqualität. | FA | Muss | POS-B2 | Mit Bildern muss der unterschied zwischen der SLAM-Karte aus B2 und der Odometrie-Baseline aus B1, gezeigt und erläutert werden, besonders Wandversatz, geschlossene Ecken, Drift und Kartenqualität muss dabei herausgehoben werden.  | [] |
| FA-B021 |  Die finale Karte wird über den Map-Saver gespeichert. Geprüft wird, dass Kartenbild und YAML-Metadaten erzeugt werden. | FA | Muss | POS-B2 | Prüfergebnisse müssen in Forme mehreren Screenshots dargestellt und bewiesen werden.  | [] |


### C: Backend mit FastAPI

Autor: Alexei

| ID     | Anforderung                                                                                                                                                                                                        | Typ | Priorität | Quelle | Abnahmekriterium                                                                                                                                                                                      |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --- | --------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FA-40  | Das Backend muss über `POST /maps` eine neue Karte im JSON-Format entgegennehmen und speichern.                                                                                                                    | FA  | Muss      | POS-C  | Eine gültige Anfrage liefert den Statuscode 201 und die ID der neuen Karte. Die Karte ist danach über `GET /maps/{id}` abrufbar.                                                                      |
| FA-41  | Das Backend muss über `GET /maps` eine Liste aller gespeicherten Karten ohne Rasterdaten liefern.                                                                                                                  | FA  | Muss      | POS-C  | Die Antwort hat den Statuscode 200 und enthält alle gespeicherten Karten mit ihren Metadaten. Kein Eintrag enthält Rasterdaten. Ohne gespeicherte Karten ist die Liste leer.                          |
| FA-42  | Das Backend muss über `GET /maps/{id}` genau eine Karte mit allen Metadaten und Rasterdaten liefern.                                                                                                               | FA  | Muss      | POS-C  | Die Antwort hat den Statuscode 200. Metadaten und Rasterdaten stimmen mit den gespeicherten Daten überein.                                                                                            |
| FA-43  | Das Backend muss über `DELETE /maps/{id}` eine gespeicherte Karte löschen.                                                                                                                                         | FA  | Muss      | POS-C  | Die Antwort hat den Statuscode 204. Ein anschließendes `GET /maps/{id}` liefert 404 und die Karte fehlt in `GET /maps`.                                                                               |
| FA-44  | Das Backend muss über `GET /health` seinen Status liefern.                                                                                                                                                         | FA  | Muss      | POS-C  | Bei laufendem Backend hat die Antwort den Statuscode 200 und enthält ein Statusfeld (z. B. `{"status": "ok"}`).                                                                                       |
| FA-45  | Eine Karte muss mindestens aus folgenden Feldern bestehen: ID, Name, Erstellungszeitpunkt, Quelle (`odometry_baseline` oder `slam_toolbox`), Frame, Zellgröße, Breite, Höhe, Ursprung (x, y, yaw) und Rasterdaten. | FA  | Muss      | POS-C  | Die Antwort von `GET /maps/{id}` enthält jedes dieser Felder.                                                                                                                                         |
| FA-46  | Das Backend muss die ID einer neuen Karte selbst vergeben.                                                                                                                                                         | FA  | Muss      | POS-C  | Zwei nacheinander gespeicherte Karten haben unterschiedliche IDs. Eine in der Anfrage mitgeschickte ID wird nicht übernommen.                                                                         |
| FA-47  | Das Backend muss alle Eingaben mit Pydantic-Modellen validieren und fehlerhafte Daten ablehnen.                                                                                                                    | FA  | Muss      | POS-C  | Eine Anfrage mit fehlendem Pflichtfeld oder falschem Datentyp liefert den Statuscode 422. Es wird keine Karte gespeichert.                                                                            |
| FA-48  | Das Backend muss prüfen, ob die Rasterdaten zur Kartengröße passen: Die Anzahl der Zellen muss Breite × Höhe entsprechen und jede Zelle muss den Wert -1 oder einen Wert von 0 bis 100 haben.                      | FA  | Soll      | POS-C  | Eine Anfrage mit falscher Zellenanzahl oder einem Wert außerhalb des Bereichs liefert den Statuscode 422.                                                                                             |
| FA-49  | Das Backend muss bei Zugriff auf eine nicht vorhandene Karten-ID einen Fehler melden.                                                                                                                              | FA  | Muss      | POS-C  | `GET /maps/{id}` und `DELETE /maps/{id}` mit einer unbekannten ID liefern den Statuscode 404.                                                                                                         |
| FA-50  | Das Backend muss die Karten in einer Datenbank (SQLite) dauerhaft speichern.                                                                                                                                       | FA  | Muss      | POS-C  | Nach einem Neustart des Backends liefert `GET /maps` dieselben Karten wie vor dem Neustart.                                                                                                           |
| FA-51  | Die schreibenden Endpunkte (`POST /maps`, `DELETE /maps/{id}`) müssen durch einen API-Schlüssel im HTTP-Header geschützt sein.                                                                                     | FA  | Muss      | POS-C  | Eine Anfrage ohne oder mit falschem Schlüssel liefert den Statuscode 401 und ändert keine Daten. Mit richtigem Schlüssel wird die Anfrage ausgeführt. Lesende Endpunkte funktionieren ohne Schlüssel. |
| FA-52  | Der API-Schlüssel muss über eine Umgebungsvariable oder eine nicht eingecheckte Datei konfiguriert werden.                                                                                                         | FA  | Muss      | POS-C  | Im Repository steht kein Schlüssel, nur eine Vorlage (`.env.example`). Nach dem Ändern der Umgebungsvariable und einem Neustart gilt der neue Schlüssel.                                              |
| FA-53  | Das Backend muss eine automatisch erzeugte API-Dokumentation unter `/docs` bereitstellen.                                                                                                                          | FA  | Muss      | POS-C  | `/docs` ist im Browser erreichbar und zeigt alle fünf Endpunkte.                                                                                                                                      |
| NFA-01 | Das Backend muss in einem eigenen GitHub-Repository liegen und auf jedem Rechner mit Python ohne ROS startbar sein.                                                                                                | NFA | Muss      | POS-C  | Auf einem Rechner ohne ROS-Installation startet das Backend nach der Anleitung in der README und `GET /health` liefert 200.                                                                           |
| NFA-02 | Das Backend muss automatisierte Tests mit pytest und dem FastAPI-Testclient haben.                                                                                                                                 | NFA | Muss      | POS-C  | `pytest` läuft ohne Fehler durch. Es gibt mindestens einen Test pro Endpunkt und je einen Test für die Fehlerfälle 401, 404 und 422.                                                                  |
| NFA-03 | Das Datenformat einer Karte muss in der README dokumentiert sein.                                                                                                                                                  | NFA | Muss      | POS-C  | Die README enthält je eine Beispiel-Anfrage und eine Beispiel-Antwort für `POST /maps`.                                                                                                               |
|        |                                                                                                                                                                                                                    |     |           |        |                                                                                                                                                                                                       |
|        |                                                                                                                                                                                                                    |     |           |        |                                                                                                                                                                                                       |
| FA-54  | Der Node `map_uploader` muss die ausgewählte Kartenaufnahme (Baseline oder SLAM) per HTTP-Anfrage `POST /maps` an das Backend senden.                                                                              | FA  | Muss      | POS-C  | Nach dem Auslösen einer Aufnahme erscheint die Karte mit der richtigen Quelle in `GET /maps`.                                                                                                         |
| FA-55  | Die Backend-Adresse und der API-Schlüssel müssen Parameter des Nodes `map_uploader` sein.                                                                                                                          | FA  | Muss      | POS-C  | Nach dem Ändern der Backend-Adresse in der Parameterdatei und einem Neustart des Nodes sendet er an die neue Adresse. Der Schlüssel steht nicht im Repository.                                        |
| FA-56  | Wenn das Backend nicht erreichbar ist, darf der Node `map_uploader` nicht abstürzen. Er muss den Fehler melden und das Senden später erneut versuchen.                                                             | FA  | Muss      | POS-C  | Bei gestopptem Backend läuft der Node weiter und gibt eine Fehlermeldung im Log aus. Nach dem Start des Backends wird die Karte ohne Neustart des Nodes übertragen.                                   |

### D: Viewer

Autor: Alexei

| ID      | Anforderung                                                                                                                                      | Typ | Priorität | Quelle | Abnahmekriterium                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --- | --------- | ------ | ----------------------------------------------------------------------------------------------------------- |
| FA-D01  | Der Viewer muss die Liste aller gespeicherten Karten über `GET /maps` vom Backend abrufen und anzeigen.                                          | FA  | Muss      | POS-D  | Nach dem Öffnen des Viewers stehen alle Karten aus `GET /maps` in der Liste.                                |
| FA-D02  | Wenn eine Karte ausgewählt wird, muss der Viewer ihr Raster grafisch anzeigen: unbekannte, freie und belegte Zellen in unterschiedlichen Farben. | FA  | Muss      | POS-D  | Nach dem Klick auf eine Karte wird sie als Bild angezeigt: unbekannt hellgrau, frei weiß, belegt schwarz.   |
| FA-D03  | Zur ausgewählten Karte müssen Name, Erstellungszeit, Zellgröße und Größe angezeigt werden.                                                       | FA  | Muss      | POS-D  | Neben der Karte stehen Name, Erstellungszeit, Zellgröße in Metern und Größe (Breite × Höhe).                |
| FA-D04  | Die Kartenliste muss per Schaltfläche oder Taste aktualisiert werden können.                                                                     | FA  | Muss      | POS-D  | Eine neu gespeicherte Karte erscheint nach einem Klick auf „Aktualisieren“ oder der Taste `R` in der Liste. |
| FA-D05  | Wenn das Backend nicht erreichbar ist, muss der Viewer eine verständliche Fehlermeldung anzeigen.                                                | FA  | Muss      | POS-D  | Bei gestopptem Backend erscheint die Meldung „Backend nicht erreichbar“. Der Viewer stürzt nicht ab.        |
| NFA-D01 | Der Viewer muss in einem eigenen GitHub-Repository liegen und ohne ROS lauffähig sein.                                                           | NFA | Muss      | POS-D  | Auf einem Rechner ohne ROS startet der Viewer nach der Anleitung in der README.                             |


### Non Functional Requirements

Autor: Tobias

| ID     | Anforderung                                                                                                               | Typ | Priorität | Quelle | Abnahmekriterium                                                                                                                                                                       |
| ------ | ------------------------------------------------------------------------------------------------------------------------- | --- | --------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFA-04 | Wenn der Roboter sich bewegt, muss es immer eine Person mit Zugriff auf die Bremse geben.                                 | NFA | Muss      | POS-8  | Wenn der Roboter sich bewegt, muss eine Person immer aktiv an der Steuerung stehen, um im Notfall die Bremse (Leertaste, q, STRG+C) betätigen zu können.                               |
| NFA-05 | Der Roboter wird nur auf freien Flächen ohne Gefahren von physischen Abstürzen (nicht Programmabsturz) bewegt.            | NFA | Muss      | POS-8  | Wenn der Roboter gefahren wird, muss von den beaufsichtigenden Personen sichergestellt werden, dass es keine Gefahren gibt, wo der Roboter abstürzen kann (wie Kanten, Treppen, etc.). |
| NFA-06 | Der Akku des Roboters wird nur mit einem für den Turtlebot3 Burger bestimmten Ladegerät geladen werden.                   | NFA | Muss      | POS-8  | Der Akku wird nicht mit 3rd Party Ladegeräten geladen werden, nur mit einem mitgelieferten Ladegerät für den Turtlebot3 Burger.                                                        |
| NFA-07 | Der Akku des Roboters wird nur unter Beaufsichtigung einer Person geladen, damit im Notfall schnell reagiert werden kann. | NFA | Muss      | POS-8  | Während des Ladens muss immer eine Person anwesend sein, die im Fall von Problemen (z.B. Aufblähen des Akkus) eingreifen kann.                                                         |
| NFA-08 | Beschädigte oder aufgeblähte Akkus werden nicht für den Roboter verwendet.                                                | NFA | Muss      | Eigen  | Vor Verwendung eines Akkus wird dieser auf visuelle Schäden überprüft, wenn dieser in irgendeiner Weise beschädigt ist, wird dieser nicht verwendet und gemeldet.                      |

## 5. Use Cases und User Stories
### 5.1 User Stories

Autor: Tobias

| ID | User Story | Use Case ID |
|---|---|---|
| US-01 | Als **Bediener des Roboters** möchte ich, dass **Karten erstellt und an das Backend gesendet werden**, damit **diese später wieder angesehen werden können.** | Use Case ID |
| US-02 | Als **Bediener des Roboters** möchte ich **den Roboter steuern können**, um **eine Karte von einem größeren Bereich zu erstellen.** | Use Case ID |
| US-03 | Als **Kartenbetrachter** möchte ich **einen Viewer**, um **Karten im Browser anzusehen.** | Use Case ID |
| US-04 | Als **Bediener des Roboters** möchte ich **einen automatischen Stopp, wenn vor dem Roboter etwas näher als ein einstellbarer Abstand ist**, um **zu verhindern, dass der Roboter durch Kollisionen beim Vorwärtsfahren beschädigt wird.** | Use Case ID |
| US-05 | Als **Benutzer des Gesamtsystems** möchte ich **für jeden Teil eine Dokumentation**, um **Informationen zu bekommen, wie man die Packages, das Backend und den Viewer benutzt.** | Use Case ID |

### 5.2 Use Cases:
### 5.3 Use Case Diagramm:
### 5.4 Use Case Beschreibung:


## Aktivitätsdiagramm

Autor: Alexei

| ID      | Anforderung                                                                                                                                      | Typ | Priorität | Quelle | Abnahmekriterium                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --- | --------- | ------ | ----------------------------------------------------------------------------------------------------------- |
| FA-D01  | Der Viewer muss die Liste aller gespeicherten Karten über `GET /maps` vom Backend abrufen und anzeigen.                                          | FA  | Muss      | POS-D  | Nach dem Öffnen des Viewers stehen alle Karten aus `GET /maps` in der Liste.                                |
| FA-D02  | Wenn eine Karte ausgewählt wird, muss der Viewer ihr Raster grafisch anzeigen: unbekannte, freie und belegte Zellen in unterschiedlichen Farben. | FA  | Muss      | POS-D  | Nach dem Klick auf eine Karte wird sie als Bild angezeigt: unbekannt hellgrau, frei weiß, belegt schwarz.   |
| FA-D03  | Zur ausgewählten Karte müssen Name, Erstellungszeit, Zellgröße und Größe angezeigt werden.                                                       | FA  | Muss      | POS-D  | Neben der Karte stehen Name, Erstellungszeit, Zellgröße in Metern und Größe (Breite × Höhe).                |
| FA-D04  | Die Kartenliste muss per Schaltfläche oder Taste aktualisiert werden können.                                                                     | FA  | Muss      | POS-D  | Eine neu gespeicherte Karte erscheint nach einem Klick auf „Aktualisieren“ oder der Taste `R` in der Liste. |
| FA-D05  | Wenn das Backend nicht erreichbar ist, muss der Viewer eine verständliche Fehlermeldung anzeigen.                                                | FA  | Muss      | POS-D  | Bei gestopptem Backend erscheint die Meldung „Backend nicht erreichbar“. Der Viewer stürzt nicht ab.        |
| NFA-D01 | Der Viewer muss in einem eigenen GitHub-Repository liegen und ohne ROS lauffähig sein.                                                           | NFA | Muss      | POS-D  | Auf einem Rechner ohne ROS startet der Viewer nach der Anleitung in der README.                             |


### Non Functional Requirements

Autor: Tobias

| ID     | Anforderung                                                                                                               | Typ | Priorität | Quelle | Abnahmekriterium                                                                                                                                                                       |
| ------ | ------------------------------------------------------------------------------------------------------------------------- | --- | --------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFA-04 | Wenn der Roboter sich bewegt, muss es immer eine Person mit Zugriff auf die Bremse geben.                                 | NFA | Muss      | POS-8  | Wenn der Roboter sich bewegt, muss eine Person immer aktiv an der Steuerung stehen, um im Notfall die Bremse (Leertaste, q, STRG+C) betätigen zu können.                               |
| NFA-05 | Der Roboter wird nur auf freien Flächen ohne Gefahren von physischen Abstürzen (nicht Programmabsturz) bewegt.            | NFA | Muss      | POS-8  | Wenn der Roboter gefahren wird, muss von den beaufsichtigenden Personen sichergestellt werden, dass es keine Gefahren gibt, wo der Roboter abstürzen kann (wie Kanten, Treppen, etc.). |
| NFA-06 | Der Akku des Roboters wird nur mit einem für den Turtlebot3 Burger bestimmten Ladegerät geladen werden.                   | NFA | Muss      | POS-8  | Der Akku wird nicht mit 3rd Party Ladegeräten geladen werden, nur mit einem mitgelieferten Ladegerät für den Turtlebot3 Burger.                                                        |
| NFA-07 | Der Akku des Roboters wird nur unter Beaufsichtigung einer Person geladen, damit im Notfall schnell reagiert werden kann. | NFA | Muss      | POS-8  | Während des Ladens muss immer eine Person anwesend sein, die im Fall von Problemen (z.B. Aufblähen des Akkus) eingreifen kann.                                                         |
| NFA-08 | Beschädigte oder aufgeblähte Akkus werden nicht für den Roboter verwendet.                                                | NFA | Muss      | Eigen  | Vor Verwendung eines Akkus wird dieser auf visuelle Schäden überprüft, wenn dieser in irgendeiner Weise beschädigt ist, wird dieser nicht verwendet und gemeldet.                      |

## Use Cases und User Stories
## Aktivitätsdiagramm

Autor: TODO

![Diagramme/Aktivitätsdiagramm_1.png](Diagramme/Aktivitätsdiagramm_1.png)

![Diagramme/Aktivitätsdiagramm_2.png](Diagramme/Aktivitätsdiagramm_2.png)

## Sequenzdiagramm

Autor: Tobias

![Diagramme/sequenzdiagramm.png](Diagramme/sequenzdiagramm.png)

## Komponentendiagramm
## ER-Diagramm

Autor: Vladislav

![Diagramme/ERM.png](Diagramme/ERM.png)

## Ressourcenplan
## Zeitplan
