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
