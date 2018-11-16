Ein paar persönliche Anmerkungen zur Installation von Linux(Gastsystem) unter Window(Hostsystem):
* Geräte -> Gasterweiterungen einlegen
* Unter Linux(Gast) Installationsprogramm ausführen
     * Das führt generell zu einem Fehler. In der Fehlermeldung stehen die Pakete, die nachinstalliert werden müssen. Z.B.
          * perl
          * make
          * gcc
* Checken, ob die Pakete wirklich fehlen. Das geht am besten mit apt-get, oder wer gerne mit einer GUI arbeitet, der nutzt Synaptik (basiert auf apt-get und kann mittels _sudo apt-get install synaptic_ installiert werden)
* fehlende Pakete nachinstallieren
* reboot
* Installationsprogramm erneut ausführen
* reboot
* Geräte -> Gemeinsame Ordner -> Gemeinsame Ordner
     * Hier das Shared Folder definieren, indem der Pfad im Windows(Host)-Filesystem deklariert wird
* In Linux(Gast) mittels Terminal und dem Befehl _sudo usermod -aG docker <username>_ den Benutzer mit Namen <username> in die Gruppe docker hinzufügen
* reboot


Fertig