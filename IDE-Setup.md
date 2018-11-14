Um unser Projekt erfolgreich abzuschließen braucht jeder von uns eine funktionsfähige IDE.


Es müssen relativ viel Software und diverse Runtimelibraries installiert werden. Ich persönlich empfehle hier den Einsatz einer Virtual Machine. Anstatt den ganzen Kram also in das primäre Betriebssystem einzubinden kann man eine VM aufsetzen innerhalb der sich die Libraries / Dependencies / Apps / etc für die IDE bzw das WT-Projekt installieren lassen. So können wir unser primäres Betriebssystem "sauber" halten.

Die Installation der Virtuellen Maschine erfordert einen gewissen Zeitaufwand - wenn man sich vorher noch nicht damit vertraut gemacht hat. Zwei Stunden sollte man einplanen. Danach genießt man die Vorteile einer isolierten Arbeitsumgebung.

## Virtuelle Maschine
(optional)


z.B. [Virtual Box](https://www.virtualbox.org/)


z.B. [Ubuntu Image](https://www.ubuntu.com/download/desktop/thank-you?country=DE&version=18.04.1&architecture=amd64)

Um Dateien zwischen dem Host-System und der VM auszutauschen sollten die sogenannten **Guest Additions** installiert sein. Der Download des ISO-Files ist gut versteckt und findet sich unter folgendem [Link](http://download.virtualbox.org/virtualbox/) unter der jeweiligen Versionsnummer der installierten VM unter dem Dateinamen **VBoxGuestAdditions_5.2.22.iso**. Eine Installationsanleitung befindet sich [hier](https://www.virtualbox.org/manual/ch04.html#idm2100).


## Visual Studio Code
VSC ist im Endeffekt ein erweiterter Texteditor.

Zu finden [hier](https://code.visualstudio.com/Download).

## Angular
Ein Java Script Framework, dass es uns erlaubt komplexeren Code übersichtlicher zu generieren.

[Download Seite]()

[Tutorial](https://angular.io/guide/quickstart)

## Node.js
Noder.js ist Voraussetzung für die Ausführung von Angular. Node.js kommt mit Docker.

## Docker
Eine Art Virtual Machine. Die Grundidee ist von isolierten VMs wegzugehen und sich an einem modularen Konzept zu orientieren. Die theoretischen und technischen Hintergründe sind zwar ganz interessant, aber nicht primär relevant für unser Projekt.

[Home Page](https://www.docker.com/)

[Tutorial](https://training.play-with-docker.com/)

## Datenbank Server
tba