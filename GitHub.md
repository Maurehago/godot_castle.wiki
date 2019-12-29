## Versionskontrollsystem
Bei der Erstellung eines Projektes kann ein Fehler, wochenlange Arbeit ruinieren. Die Software Git hilft uns hier Speicherpunkte zu erzeugen zu denen man jederzeit wieder zurückkehren kann. Unter Windows können wir den git-Befehl mit seinen Parametern entweder in Git Bash, der Eingabeaufforderung oder der Powershell eingeben und ausführen. Wie der Workflow bei anderen Betriebssystemen ist, kann ich leider nicht beschreiben. Jedoch glaube ich, dass es vergleichbar ist.

Über die Webseite [GitHub](https://github.com/Maurehago/godot_castle) können wir dieses Projekt, allen interessierten Usern zur Verfügung stellen. Jeder kann es downloaden und in Godot inportieren.

Um an diesem Projekt mitzuarbeiten und das Ergebnis seiner Arbeit wieder nach GitHub hochzuladen, bedarf es eines eigenen Accounts auf diesem GitHub-Server. Der Workflow ist über einen Fork, eine lokale Arbeitskopie, auf dem eigenen Rechner zu erstellen an der Du arbeiten kannst. Alle hierfür notwendigen Schritte, versuche ich nachfolgend zu Beschreiben.

## Git installieren und einrichten
Hier [Git](https://git-scm.com/) runterladen und installieren.  
Änderungen in den Voreinstellungen sollten wohl überdacht sein!

**Git Bash** aus dem Startmenü starten  
Start => Git => Git Bash  
die Identität mit folgenden Zeilen einmalig einrichten:  
```
git config --global user.name "Max Mustermann" 
git config --global user.email max@mustermann.de  
```

Überprüfen der gemachten Einstellungen:  
```
git config --list  
```

## Godot-Projekt-Ordner anlegen
Die hier vorgestellte Vorgehensweise bezieht sich auf das Betriebssystem Windows und ist als Empfehlung zu verstehen. Weichst Du von diesem Weg ab, musst Du entsprechend den Pfad in der weiteren Beschreibung anpassen.

Godot speichert seine Projekte im Verzeichnis Eigene Dateien(Documents).
Um hier ein wenig Ordnung reinzubringen, speicher ich alle meine Godot-Projekte zusammen in einem Ordner. Ganz originell, nenne ich dieses Verzeichnis “Godot“.

Wenn ich in Godot => Menü(Editor) ⇒ Menüpunkt(Editoreinstellungen) auswähle gelange ich in ein Dialogfenster dort:  
Filesystem ⇒ Directories ⇒ Default Project Path = C:\Users\???\Documents\Godot

die drei ? muss Du entsprechend deines User-namens auf meinem System anpassen.
Künftig werden alle neuen Projekte in diesen Ordner gespeichert.

## Projekt von GitHub(global) runter laden
Bei GitHub anmelden auf die folgende Seite gehen:  
https://github.com/Maurehago/godot_castle  
Oben rechts sind diese Buttons zu sehen, hier klicken wir auf “Fork“ und erstellen uns eine eigene Kopie des Projektes.
![](https://github.com/Maurehago/godot_castle/blob/master/wiki/GitHub01.png)  
Dieser Vorgang wird eine kurze Zeit in Anspruch nehmen. Diese Kopie wird sich von der Originalseite hauptsächlich dadurch unterscheiden, dass oben links Dein Name gefolgt von /godot_castle steht. 
![](https://github.com/Maurehago/godot_castle/blob/master/wiki/GitHub02.png)  
Rechts befindet sich ein grüner Button “Clone or download“ diesen einmal drücken wodurch sich ein Dialogfenster öffnet
![](https://github.com/Maurehago/godot_castle/blob/master/wiki/GitHub03.png)  
Neben den Link befindet sich der markierte Button, welchen wir einmal drücken und hierdurch den Link in die Zwischenablage packen.

In den **Git Bash** wechseln und dort:
* “git clone “ eingeben
* danach [RMT] über das Pulldown Menü den Punkt “Einfügen“ auswählen
* dann die Zeile mit “ Documents/Godot/godot_castle“ vervollständigen
* [Return]

Die Zeile sollte so aussehen, wobei die ??? den eigenen Namen ersetzen.  
```
git clone https://github.com/???/godot_castle.git Documents/Godot/godot_castle
```
Eine goldene Regel besagt, man soll nie im Master direkt Änderungen vornehmen. Dies hier ist aber bereits eine Kopie des Masters. Und insofern würde ich hier an der lokalen Kopie direkt arbeiten. Also an unserem lokalen Master.

## Das Projekt in Godot importieren
Nach dem starten von Godot gelangen wir in das Fenster Godot Engine – Projektverwaltung. Dort klicken wir auf den Button“Import“ auf der rechten Seite. Im Dialogfenster drücken wir auf den Button “Durchsuchen“.
In der Liste der Verzeichnisse & Dateien suchen wir das Verzeichnis “godot_castle“ welches wir auswählen. Wir befinden uns jetzt im Projektverz von Godot Castle die für Godot benötigten Dateien finden wir in project weswegen wir dieses Verzeichnis als weiteres anklicken. Nun klicken wir die Datei projekt.godot mit einem doppelt [LMT] an.
Jetzt noch den Button “Importieren & Bearbeiten“ und wir finden uns wenig später im Editor wieder.

## Git mitteilen wo das Projekt ursprünglich herkommt
Im **Git Bash** zunächst ins Projektverzeichnis wechseln und die Quelle festlegen. 

```
cd Documents\Godot\godot_castle  
git remote add upstream https://github.com/maurehago/godot_castle  
git fetch upstream
```

## Eine Idee einwerfen (Issues)
An dieser Stelle könnten wir fleißig am Projekt herumbasteln und nach belieben die lokalen Daten abändern. Da wir aber die Änderungen nachher wieder zurückfließen lassen möchten, ist es sinnvoll zunächst zu fragen ob diese Änderungen überhaupt erwünscht sind.

Hier kommen die Issues ins Spiel.
Auf der Webseite https://github.com/maurehago/godot_castle ist oben im Menü ein Reiter mit Issues zu sehen, auf den klicken wir jetzt. Die Seite zeigt uns jetzt alle Issues(Aufgaben) welche noch zu erledigen sind. Diese Liste können wir noch erweitern mit dem 
grünen Button “new Issues“.
In das Eingabeformular geben wir Titel und eine Beschreibung ein
Abschließen wir die Aufgabe mit dem grünen Button“Submit new issue“.

Merken sollten wir uns die Nummer hinter dem Titel und dem #.

## Änderungen speichern(Commit)
Wann immer wir einige zusammenhängende Änderungen vorgenommen haben, sollten wir diese sowohl speichern als auch an Git übermitteln. Hierzu müssen wir Git mitteilen, um welche geänderten Dateien es sich handelt. Um sich die Arbeit zu erleichtern geben wir einfach folgendes an:
```
git add .
```
Als nächsten Schritt müssen wir dann noch die Änderungen mit Commit(überstellen) übertragen.
```
git commit -a -m “Beschreibung“
```
Erledigen wir mit diesen Änderungen auch eine Issues(Aufgabe) können wir dessen Nummer im Beschreibungstext mit angeben:
```
git commit -a -m “Beschreibung fix: #4“
```
Hierdurch wird die Aufgabe unter Issues automatisch geschlossen, wenn dieser Fork mit dem Master zusammengebracht wird.

## Zu älteren Ständen zurückspringen
Wozu betreiben wir den ganzen aufwand eigentlich? Bauen wir versehentlich ein Fehler ein, können wir zu jedem älteren Commit-Speicherpunkt zurückspringen. Deswegen ist es auch so wichtig Aussagekräftige Commit “Beschreibungen“ zu machen. Wenn wir bereits einige Commits gemacht haben, können wir dies ganz einfach testen.
```
git log
```
listet alle vorhandenen Commits auf. Und diese Liste kann sehr lang sein. Deswegen wird die Ausgabe jede Seite angehalten. Mit [Return] blättern wir eine Seite weiter und gelangen so immer weiter zum Anfang des Projekts. Die Auflistung können wir mit [q] abbrechen. 

Diese Auflistung hat folgende Zeilen:  
commit Hashtag  
Autor  
Datum  
Beschreibungen  

Bei der Angabe des Hashtag brauchen wir nur die ersten 4-5 Nummern oder Buchstaben angeben.
```
git checkout Hashtag
```
und schon ist das gesamte Projektverzeichnis auf diesen Zeitpunkt zurück gesetzt.

Wollen wir von diesem Punkt weitermachen und alle NEUEREN Speicherpunkte löschen:  
!!!!Achtung hier gibt es kein zurück mehr!!!
```
git reset --hard Hashtag
```
## Eigenen Zweig von Master aktualisieren
Genauso wie sich die lokale Kopie durch Deine Änderungen erweitert, genauso finden durch andere User Erweiterungen an dem Master- Repository statt. Um jetzt die lokale Kopie auf den aktuellsten Stand zu bringen, müssen wir nur folgende Schritte durchführen:
```
git remote -v
git fetch upstream
git merge upstream/master
```
## Eigenen Zweig nach GitHub laden
Alles was jetzt noch fehlt ist, unsere lokalen Änderungen nach Fertigstellung unserer Aufgabe, wieder zurück in unseren online Fork zu schreiben. Danach stellen wir eine Anfrage an das Master-Repository, zwecks zusammenfügen dieser beiden.
```
git push origin
```
Auf GitHub melden wir uns bei unserem Fork an und drücken da den Button “Pull request“. 
Dieser Button befindet sich unterhalb des grünen Buttons, auf der rechten Seite.

Nun kann es einige Zeit dauern, bis ein Admin sich die Änderungen angesehen hat und beide Versionen zusammenbringt. Wenn dies geschehen ist, sollte man die Punkte unter “Eigenen Zweig von Master aktualisieren“ nochmals durcharbeiten. 