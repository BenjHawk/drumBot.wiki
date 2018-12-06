# Setup

## Virtualbox
[Download](https://www.virtualbox.org/wiki/Downloads)

* Netzwerkadapter hinzufügen
* auf bridged (Netzwerkbrücke) umstellen
## Alpine
[Standart x86_x64](https://alpinelinux.org/downloads/)
[Insatallationsanleitung](https://wiki.alpinelinux.org/wiki/Install_to_disk)

## samba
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
`ifconfig` im Terminal ausführen. In der Ausgabe finden sich irgengwo im Text zwei IP-Adressen. Unter `eth0` findet sich die IPv6 Adresse. Unter `lo` die lokale, die vermutlich nicht anzusprechen ist.