Bei dem Projekt Godot-Castle sollen ja mehrere User die Einrichtung der Räume vorantreiben. Damit wir uns hierbei nicht gegenseitig ins Gehege kommen, können User sich einen Raum reservieren. Dieser Raum hat eine eigene Szene und liegt in einem eigenen Verzeichnis wodurch es somit zu keinerlei Überschneidungen mit anderen Usern kommen kann.

Im Projektverzeichnis befindet sich das Verzeichnis Burg.

	Burg
		Dach
		Obergeschoss
		Stock
		Erdgeschoss
		Keller
			K00
			K01
			usw.

Du hast jetzt mit dem Bauherrn Beispielsweise abgesprochen, dass Du dich um den Kellerraum K01 kümmerst. 

Somit veränderst Du NUR Daten aus dem Verzeichnis Burg/Keller/K01

In diesem Verzeichnis befindet sich ebenfalls eine Szene mit der gesamten Etage. Du stellst jedoch Deine Gegenstände ausschließlich, in den für Dich vorgesehen Raum!

Du kannst Dich in diesem Raum auf zweierlei Arten austoben. Zum einen kannst Du den Raum mit Möbeln ausstatten. (Vielleicht ein wenig Absprache im Discord-Kanal betreiben, wenn alle Räume eine Folterkammer beinhalten, könnte es langweilig werden.)


# Vitrine
Zum anderen hat jeder Raum eine Godot-entsprechende Thematik zugewiesen. Die entsprechende Zuweisung der Thematik findest Du hier im [GitHub Wiki](https://github.com/Maurehago/godot_castle/wiki/Keller). Hierfür werden eigenständige Szenen benötigt, welche diesem Thema entsprechen und als schulungsmaterial dienen soll.

Diese Szenen werden in Vitrinen ausgestellt, welche noch zusätzlich in den Räumen Platz finden müssen.
Eine zu verwendende Vitrine findest Du im Verz:

project\preflab\vitrine_01

Die in diesem Verzeichnis enthaltene Szene, kann so in Deine Szene in Godot gezogen und platziert werden.
Im Inspektor finden wir drei Zeilen unter Script Variables, in der wir bis zu drei Schulungs-Szenen in diese Vitrine einbinden können. Die entsprechende Pfadangabe lautet:

res://Burg/Keller/K??/Szene??.tscn

Die vierte Zeile ist für eine PNG-Grafik vorgesehen, welche in der Vitrine ausliegt und verdeutlicht welche Schulungs-Szenen enthalten sind.
Die entsprechende Pfadangabe lautet:

res://Burg/Keller/K??/bild.png

Damit wir es ermöglichen die Schulungs-Szene wieder zu verlassen, müssen wir dieser noch ein Skript mitgeben, welches wir wie folgt erweitern:

	func _process(delta):
		if Input.is_action_pressed("SzeneReader"):
			get_node("/root/AutoLoad").zu_SzeneReader()
		if Input.is_action_pressed("Hauptlevel"):
			get_node("/root/AutoLoad").zu_hauptszene()

Hierdurch können wir in der Schulungs-Szene mit der Taste [Q] wieder zurück zur Burg gelangen oder mit der Taste [TAB] uns den Szenenbaum und die dazugehörigen Skripte ansehen. Mit [TAB] wechseln wir zwischen Schulungs-Szene und Szenenbaum hin und her.
