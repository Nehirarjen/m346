##  Die drei zusätzlichen Konfigurationen im Template

* ssh_pwauth: false: Verhindert die Anmeldung per SSH mit einem Passwort. Dadurch wird die Anmeldung über SSH-Schlüssel verwendet.

* disable_root: true: Verhindert eine direkte Anmeldung als Root-Benutzer.

* package_update: true: Aktualisiert die Paketlisten automatisch beim Start der VM