1. Den Rowcus auf die Halterung stellen. Das Licht beginnt zu leuchten. Nach 1-2 Minuten beginnt das blaue (bei Rowcus3 und Rowcus4 grün) Licht zu leuchten. Das "Knacken" der Lautsprecher beim Aufstarten ist normal.

2. Das Handy mit dem WLAN "RowcusX", wobei X die Nummer deines Rowcus ist, verbinden. Das Passwort ist "rowcusrowcus"

(Falls Rowcus im normalen Modus verwendet wird, kann Schritt 3 übersprungen werden)

3. Bluetooth am Handy einschalten und in der Flic-App überprüfen, dass der Flic-Button korrekt verbunden ist.

4. Vom Handy aus die Webseite `http://192.168.4.1:5000` öffnen. (am besten gleich als Lesezeichen / auf dem Homescreen speichern)

5. Gewünschte Modi wählen (siehe unten)

# Betriebsmodi

## Standart

Rowcus piept, so wie die aktuelle Konfiguration geladen ist. Ein Handy ist dazu nicht notwendig und die obigen Schritte 2-4 können weggelassen werden. Rowcus draufsetzen, aufs blaue Licht warten und losfahren! Die Konfiguration wird vom letzten Mal übernommen.

## Sensitivity Levels

Die Parameter des Algorithmus, welche die Objekte als gefährlich / ungefährlich einstuft, können variiert werden. Klicke dazu auf dem Handy (Webseite `http://192.168.4.1:5000` geöffnet) auf den Link **Run Rowcus with different sensitivity levels**. Danach können 3 verschiedene Sensitivitätsstufen eingestellt werden oder in den erweiterten Optionen die genauen Parameterwerte bestimmt werden.

## Level indication

Dieser Modus dient zur Erfassung von Szenarien. Der Algorithmus ist dabei komplett abgeschaltet. Wie Rowcus piepen soll, wird einzig durch die App oder durch den Flic-Button bestimmt.

Um den Modus zu starten, klicke auf der Startseite der App auf **Collect data with danger level indication**. Der Algorithmus beendet sich nun.

Ein Szenario (oder "Run") ist eine kurze Sequenz von einer interessanten Situation. z.B. auf ein anderes Boot zufahren, an einem anderen Boot vorbeifahren, am Steg anlegen, einem Schwimmer ausweichen, Schwemmholz ausweichen etc.

Um einen solchen Run zu starten, halte den Flic gedrückt. Rowcus gibt ein Signal von sich, sobald der Start des Runs registriert wurde. Danach kannst du deine Situation fahren. Durch drücken des Flics (oder der Tasten auf der App) zeigst du Rowcus, wie er zu piepen hat. Um einen Run abzuschliessen, musst du den Flic nochmals lange gedrückt halten.

**Halten**: Run starten resp. Run beenden.

**Einfach-Klick**: Eskalieren = Erhöhen der Warnstufe (von _nichts_ zu _warnen_; von _warnen_ zu _Notstopp_). Falls man schon im _Notstopp_-Modus ist, kann durch einfach-klicken zu _nichts_ zurückgekehrt werden.

**Doppel-Klick**: Deeskalieren = Verringern der Warnstufe (von _Notstopp_ zu _warnen_; von _warnen_ zu _nichts_). Falls man schon im _nichts_-Modus ist, kann durch doppel-klicken zu _Nostopp_ gewechselt werden.

**Dreifach-Klick**: Run verwerfen. Wenn du einen Fehler gedrückt hast, kannst du den Run mit einem Dreifach-Klick verwerfen. Die Klicks in diesem Run werden nicht gespeichert und du kannst nun erneut einen Run starten.

**Bemerkung**: Ein Run kann gut auch gar keinen Klick enthalten, sondern nur "Run starten" und "Run beenden". z.B. wenn an einem Objekt vorbeigefahren wird und man zeigen möchte, dass Rowcus dann nie piepen soll.

## Snooze

Der Algorithmus läuft in dieszem Modus auf einem sehr sensitiven Level ( = er piept (zu) oft). Durch einfaches Klicken des Flics (oder des Buttons in der App) kann Rowcus für einige Sekunden stummgeschaltet werden, wenn er fälschlicherweise gepiept hat.

**Bemerkung:** Falls Rowcus vor einem Schwan / Ente warnt, diese bitte nicht snoozen (da wir nicht fälschlicherweise Schwimmer ignorieren möchten - welche auf dem Radar ähnlich aussehen). Falls möglich, den Snooze-Modus auch wieder verlassen vor dem Anlegen am Steg. Dazu muss man jedoch das Handy bedienen und oben auf "Back" klicken. Falls dies aus rudertechnischen Gründen nicht gemacht werden kann, bitte den Steg einfach nicht snoozen, sondern Rowcus piepen lassen.

# Nach dem Gebrauch

Nach hohem Wellengang (wenn der Rowcus überspült wurde), müssen die drei Imbus-Schrauben aufgeschraubt werden und der Deckel (mit der ganzen Elektronik) ca. 1cm herausgehoben werden und so gelagert werden. Beim erneuten Zusammensetzen so zirkeln, dass ein (von aussen nicht sichtbarer) Stift in ein Loch im Boden eingeführt wird (braucht etwas Fingerspitzengefühl!). Bitte keine rohe Gewalt anwenden.

# Troubleshooting

Falls ein Problem auftaucht, welches nicht hier aufgelistet wurde, dann erstelle ein neues "Issue" auf folgender Seite: [https://github.com/sennluzi/Rowcus_Public/issues](https://github.com/sennluzi/Rowcus_Public/issues). Du kannst dich auch mit Kai und Luzi in Verbindung setzen.

**Wenn ich den Rowcus auf die Halterung stelle, stellt das Licht entweder gar nicht an, oder erlischt wieder, bevor das blaue Licht erscheint**

Lade den Rowcus ganz auf. Falls das Problem dann immer noch existiert, setze dich mit Kai oder Luzi in Verbindung.

**Das blaue Licht beginnt zu blinken**

Der Rowcus hat keine Batterie mehr. Falls die Batterie jedoch voll geladen sein sollte und das Licht trotzdem blinkt, setze dich mit Kai oder Luzi in Verbindung.

**Der Rowcus knackt kurz bevor das blaue Licht angeht**

Dies ist normal und kann ignoriert werden.

**Das WLAN "RowcusX" erscheint nicht**

Stelle sicher, dass Rowcus voll aufgestartet ist (grünes Licht leuchtet). Falls es dann immer noch nicht erscheint, setze dich mit Kai oder Luzi in Verbindung.

**Rowcus piept nicht (auch kein Aufstart-Sound)**

Die Lautstärke ist möglicherweise auf 0 eingestellt. Starte Rowcus bis das blaue Licht leuchtet, warte noch weitere 10s und verbinde dich mit dem Smartphone mit dem Rowcus-Wifi (siehe Schritte 1+2 oben). Öffne die App (Schritt 4 oben). Klicke auf **Run Rowcus with different sensitivity levels** und scheibe den "Volume"-Schieberegler auf die gewünschte Lautstärke (0=stumm, 1=volle Lautstärke)
