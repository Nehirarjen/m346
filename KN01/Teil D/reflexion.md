## Reflexion: Von Hand vs. automatisiert

### Zeiten: 
* Von Hand: Das manuelle erstellen ist etwas länger gegangen, da es mehr commands waren. Also 16 Minuten.
* automatisert: Das erstellen ging nur 2 Minuten, was die Wartezeit der Installation ist, 
da alles schon im yaml file drinnen ist.

Bei der manuellen Einrichtung müssen alle Schritte einzeln ausgeführt werden. 
Dabei können Fehler entstehen, beispielsweise durch falsche Befehle, vergessene Pakete,
falsche Dateipfade oder falsch konfigurierte Benutzerrechte.  
Mit cloud-init werden die definierten Einstellungen automatisch ausgeführt, 
wodurch die Einrichtung wiederverwendbarer und weniger fehleranfällig wird. 
Wenn ich morgen zehn identische VMs benötige, müsste ich die manuelle Einrichtung zehnmal wiederholen, 
während ich bei cloud-init dieselbe Datei für alle VMs verwenden kann. 
Cloud-init spart viel Zeit, da viele Einstellungen automatisch vorgenommen werden.  
Bei sehr komplexen Konfigurationen oder späteren Änderungen können jedoch zusätzliche Skripte nötig sein.
Ausserdem können Fehler in der YAML-Datei dazu führen, dass einzelne Konfigurationsschritte nicht korrekt ausgeführt werden.  
Meine Zeitmessung zeigt, welche Variante bei dieser Aufgabe weniger Arbeitszeit benötigt.