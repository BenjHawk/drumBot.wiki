# Setup

## Virtualbox
[Download](https://www.virtualbox.org/wiki/Downloads)

* Netzwerkadapter hinzufügen
* auf bridged (Netzwerkbrücke) umstellen
## Alpine
[Standart x86_x64](https://alpinelinux.org/downloads/)
[Insatallationsanleitung](https://wiki.alpinelinux.org/wiki/Install_to_disk)

## samba
Nötige Pakete installieren `apk add samba samba-common-tools`

Neuen user im Alpine anlegen `adduser wtuser`. Im nachfolgenden Prompt Passwort* festlegen und merken ;)

Neuen user im samba server anlegen `smbpasswd -a wtuser` Wichig: für den Samba-user das selbe Passwort* verwenden.

Prüfen, ob das Verzeichnis `/home/wtuser` angelegt wurde. Unterverzeichnis erstellen `/home/wtuser/wtprojekt` und Berechtigungen ändern `chmod -r 0777 /home/wtuser/wtprojekt`

Backup von file `/etc/samba/smb.conf` anlegen. File mit folgenden Werten überschreiben:

`[global]`


`   workgroup = WORKGROUP`

`   dos charset = cp850`

`   unix charset = ISO-8859-1`

`   force user = wtprojekt`


`[wtprojekt]`

`   browseable = yes`

`   writeable = yes`

`   path = /home/wtuser/wtprojekt`

Zurück im Terminal folgende Befehle ausführen um samba bei jedem Neustart zu laden `rc-update add samba`
und samba sofort neu zu laden `rc-service samba start`

Mit `testparm` die smb.conf auf Syntax prüfen.

Der samba server läuft bereits im Hintergrund und kann in Windows angesprochen werden.

Explorer -> Rechtsklick auf Netzwerk -> Netzlaufwerk verbinden -> Ordner: `\\<Name der Alpine Maschine>\wtprojekt`

Im folgenden Prompt Benutzername wtuser und das vergebene Passwort* eintragen und nach Belieben das Häckchen setzen.

[Installationsanleitung](https://wiki.alpinelinux.org/wiki/Setting_up_a_samba-server)

## Node package manager
`apk add npm`

## Angular
`npm install -g @angular/cli`

ausführliche [Installationsanleitung](https://angular.io/guide/quickstart)

# Usermanual

## Localhost
Der localhost ist erreichbar unter der IP-Adresse des Gastsystems. Der NodeJS-Server ist also erreichbar unter
`http://IP:PORT`

Eventuell funktioniert nur der Zugriff auf die IPv6 Adresse

## IP-Adresse
`ifconfig` im Terminal ausführen. In der Ausgabe finden sich irgengwo im Text zwei IP-Adressen. Unter `eth0` findet sich die nach außen sichtbare(?) IP Adresse. Unter `lo` die lokale, die vermutlich nicht anzusprechen ist.

## Server starten
Den server startet man mit dem Befehl `ng serve -host IP -port PORT` also z.B. `alpine:/home/wtuser/wtprojekt# ng serve --host 192.168.9.1 --port 8080`