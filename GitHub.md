## Versionskontrollsystem
Bei der Erstellung eines Projektes kann ein Fehler, wochenlange Arbeit ruinieren. Die Software Git hilft uns hier Speicherpunkte zu erzeugen zu denen man jederzeit wieder zurückkehren kann.

Über die Webseite [GitHub](https://github.com/) können wir dieses Projekt, allen interessierten Usern zur Verfügung stellen. Um jedoch selber Änderungen wieder nach GitHub hochzuladen, bedarf es einer Anmeldung auf diesem Server.

## Git installieren und einrichten
Hier [Git](https://git-scm.com/) runterladen und installieren.  
Änderungen in den Voreinstellungen sollten wohl überdacht sein!

**Git Bash** aus dem Startmenü starten  
die Identität mit folgenden Zeilen:  
git config --global user.name "Max Mustermann"  
git config --global user.email max@mustermann.de  

Überprüfen der gemachten Einstellungen:  
git config --list  

## Godot-Projekt-Ordner anlegen
Godot speichert seine Projekte im Verzeichnis Eigene Dateien(Documents).
Um hier ein wenig Ordnung reinzubringen, speicher ich alle Godot-Projekte zusammen in einem Ordner. Ganz originell, nenne ich dieses Verzeichnis “godot“.

Wenn ich in Godot => Menü(Editor) ⇒ Menüpunkt(Editoreinstellungen)
Im Dialogfenster : Filesystem ⇒ Directories ⇒
Default Project Path = C:\Users\???\Documents\Godot
Künftig werden alle neuen Projekte in diesen Ordner gespeichert.

## Projekt von GitHub(global) runter laden

### ohne die Möglichkeit Änderungen später hochzuladen:

git clone https://github.com/Maurehago/godot_castle.git Documents/Godot/godot_castle

wir können zwar die oben aufgeführte Zeile mit [Strg]+[C] kopieren, jedoch nicht in Git Bash einfügen. Doch mit der [RMT] können wir über das Pulldown Menü den Punkt “Einfügen“ auswählen und so uns die Abtipperei sparen. Nach einem [Return] sollte der download beginnen.

### Mit der Möglichkeit Änderungen später hochzuladen:
Bei GitHub anmelden auf die folgende Seite gehen:  
https://github.com/Maurehago/godot_castle

## Projekt von GitHub runter laden.
Godot speichert seine Projekte im Verzeichnis Eigene Dateien(Documents). Um hier ein wenig Ordnung reinzubringen, speicher ich alle Godot-Projekte zusammen in einem Ordner. Ganz originell, nenne ich dieses Verzeichnis “godot“.

Wenn ich in Godot => Menü(Editor) ⇒ Menüpunkt(Editoreinstellungen)
Im Dialogfenster : Filesystem ⇒ Directories ⇒  
Default Project Path = C:\Users\???\Documents\Godot
Einstelle, werden künftig alle neuen Projekte in diesen Ordner gespeichert.

git clone https://github.com/Maurehago/godot_castle.git Documents/Godot/godot_castle

wir können zwar die oben aufgeführte Zeile mit [Strg]+[C] kopieren, jedoch nicht in Git Bash einfügen. Doch mit der [RMT] können wir über das Pulldown Menü den Punkt “Einfügen“ auswählen und so uns die Abtipperei sparen. Nach einem [Return] sollte der download beginnen.
![](https://github.com/Maurehago/godot_castle/blob/master/wiki/GitHub01.png)

## Eine Idee einwerfen (Issues)
## Eigenen Zweig anlegen (Bruch)
## Änderungen speichern(Commit)
=> bezug auf Issues
## Zu älteren ständen wechseln
## Eigenen Zweig von Master aktualisieren
## Eigenen Zweig nach GitHub laden