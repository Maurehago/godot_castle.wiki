Innerhalb der Burg, ist es auch gut zu wissen, wie das Player-AddOn grundsätzlich funktioniert. Dieses AddOn beinhaltet ein  LoD (Level of Detail). Je nach Entfernung zu den jeweiligen Räumen, werden diese in unterschiedlichen Detailstufen angezeigt. Funktionieren tut das ganze so:
![LOD-Bereiche](https://github.com/Maurehago/godot_castle/blob/master/wiki/LOD.png)  

Um den Spieler herum existieren drei Sichtweiten.
Befindet sich das Objekt innerhalb des Bereiches LOD0, ist es bereits sehr nahe und es sollte dann ein sehr detailliertes Mesh benutzen. Viele Details gleich rechenintensiv. Ist das Objekt jedoch weiter weg, zum Beispiel im Bereich LOD1, können wir gröbere Modelle Verwenden. Entsprechend können wir im LOD2 die Modelle wenn sie klein sind, ganz weglassen oder bei größeren Objekten diese entsprechend Detaillos darstellen.

Befindet sich in einem Raum eine LOD_area können wir die darin enthaltenen Objekte entsprechend drei mal Modellieren und in die jeweiligen Verzeichnisse ablegen. Befindet sich das LOD_area beispielsweise innerhalb von LOD0 werden die Modelle Angezeigt, welche sich im gleichnamigen Verzeichnis befinden. Selbiges Verhalten bei den anderen beiden LOD-Bereichen.

Der Player benutzt hierbei die Kollisionen, welche wir nicht mehr zusätzlich in Anspruch nehmen können. Um aber dennoch auf das unmittelbare Umfeld Einfluss zu nehmen, stellt das AddOn zwei Funktionen bereit, welche einen Ray-Strahl in Sichtrichtung verwendet. Dieser Strahl ist in etwa eine Armlänge lang.

Kollidiert dieser Strahl mit einem Kollisionsobjekt, schaut das Player-Skript ob das  Kollisionsobjekt eine Funktion mit dem Namen “func player_interact(player)“ hat. Ist dies der Fall, wird diese Funktion aufgerufen. Und zwar in jedem Frame, solange die Kollision stattfindet.

Wenn der Player zusätzlich wehrend der Kollision die Maustaste (oder die Taste, die für "interact" eingestellt ist) drückt, wird nach einer Funktion im Kollisionsobjekt mit dem namen "do_action" gesucht, und auch wie "player_interact" aufgerufen, mit dem Player als Parameter. Die "player_interact" funktion kann auch einen Text als Returnwert zurückliefern. ist dieser vorhanden, wird der Text angezeigt.