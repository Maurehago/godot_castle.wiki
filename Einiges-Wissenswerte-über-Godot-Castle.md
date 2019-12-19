Diese Burg wurde gebaut um aufzuzeigen, was mit Godot möglich ist und wie man es macht! Also von ganz einfach hin zu ganz schwer, von 2D über 3D, von Low- bis HighPoly.
Bevor der Aufschrei ertönt, ja die Burg benutzt LowPoly-Material. Die gesamte Burg ist in eine Szene zusammengefasst. Da kommen einige Polygone zusammen. Ein weiterer Grund ist, einfach sollte jeder irgendwie hinbekommen und an diesem Gemeinschaftsprojekt sollten so viele wie möglich mitmachen. Die die sich Profi nennen und sich unterfordert fühlt, können gerne in ihrem Raum die Burg-Szene verlassen und dort aus dem Vollen schöpfen.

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

## SzenenReder
Der SzenenReder ließt die angegebene Datei “Szenenname.tscn“ aus. Zusätzlich ist es möglich einen Text in der Formatierung “BBCode“ anzufügen. Hierbei erhält die Datei den Namen “Szenenname.bbc“. Bei der BBC-Formatierung sind neben Schrift-Formatierung auch das einbinden von Bildern und Verlinkungen möglich. Nähere Angaben unter:
[BBC-Formatierung](https://docs.godotengine.org/en/3.1/tutorials/gui/bbcode_in_richtextlabel.html "Godot-Anleitung BBC")

