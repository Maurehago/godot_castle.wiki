# Vitrine
Mit dieser Methode stellen Wir beispielsweise in der 3D-Burg, die 2D-Grundtechniken im Kellerraum 07 dar. Gut dort steigt der Level nicht, sondern er fällt, aber es geht um die Methode. In diesem Raum sind Vitrinen untergebracht und wenn man sich vor eine dieser stellt, kann man mit den Tasten [1]oder[2]oder[3] eine der beschriebenen Szenen laden. An dieser Stelle verlässt man die Szene Burg und gelangt in die neu geladene Szene. 

Diese Szenen sind in der Regel selbst erklärend oder es sind kurze Infotexte eingefügt.

Über die Taste [TAB] wechseln wir in einen sogenannten SzenenReder. Hier erhalten wir Einblick in die Node-Struktur. Die einzelnen Nodes sind anklickbar und so erhalten wir die damit verknüpften Skripte und dessen Parameter aus dem Inspektor. Durch erneutes drücken der Taste [TAB] gelangen wir wieder in die Beispiel-Szene.

Mit der Taste[Ende] (oberhalb der Cursortasten) gelangen wir wieder in die Burg und können dort unseren Weg fortsetzen.
![Tasten_AutoLoad](https://github.com/Maurehago/godot_castle/blob/master/wiki/Tastatur_de.png)
Im späteren Verlauf sollen in der Bibliothek Tutorials zu finden sein, welche mit einer Datenbank Katalogisiert werden.

Ab hier wird es für Nutzer der Burg uninteressant, für dessen Ersteller aber um so interessanter.

Das wechseln in eine Externe Szene erfolgt über die Skriptzeile:
get_node("/root/AutoLoad").zu_nebenszene(Szenenname)
Hierdurch wird die aktuelle Position in der Burg gesichert und so ein zurückkommen ermöglicht.

In der eigenen Szene, kann man bezugnehmend zu seinem Thema, gerne Godot alles abverlangen. So ist es Offensichtlich was Godot leistet und was nicht. Alle Szenen außerhalb von der Burg werden mit der Taste[Ende] verlassen und führen automatisch wieder am alten Ort in der Burg zurück. Genau so sollte der SzenenReder über die Taste [TAB] aufrufbar sein.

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
