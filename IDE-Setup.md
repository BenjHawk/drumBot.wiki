Um unser Projekt erfolgreich abzuschließen braucht jeder von uns eine funktionsfähige IDE.


Es müssen relativ viel Software und diverse Runtimelibraries installiert werden. Je nach Gusto empfiehlt sich hier der Einsatz einer Virtual Machine. Anstatt den ganzen Kram also in das primäre Betriebssystem einzubinden kann man eine VM aufsetzen innerhalb der sich die Libraries / Dependencies / Apps / etc installieren lassen. So können wir unser host Betriebssystem "sauber" halten.

Die Installation der Virtuellen Maschine erfordert einen gewissen Zeitaufwand - wenn man sich vorher noch nicht damit vertraut gemacht hat. Zwei Stunden sollte man einplanen. Danach genießt man die Vorteile einer isolierten Arbeitsumgebung.

## Virtuelle Maschine (optional)


z.B. [Virtual Box](https://www.virtualbox.org/)


z.B. [Ubuntu Image](https://www.ubuntu.com/download/desktop/thank-you?country=DE&version=18.04.1&architecture=amd64)

Sollte der Austausch von Dateien zwischen dem Host-System und der VM erwünscht sein, müssen die sogenannten **Guest Additions** installiert sein. Eine Installationsanleitung befindet sich [hier](https://www.virtualbox.org/manual/ch04.html#idm2100). Eine **Kurzanleitung** befindet sich außerdem [hier](https://github.com/BenjHawk/drumBot/wiki/VirtualBox-Guest-Additions) im Wiki.


## Visual Studio Code
VSC ist im Endeffekt ein erweiterter Texteditor.

Zu finden [hier](https://code.visualstudio.com/Download).

## Angular
Ein Java Script Framework, dass es uns erlaubt komplexeren Code übersichtlicher zu generieren.

[Download Seite]()

[Tutorial](https://angular.io/guide/quickstart)

## Node.js
Node.js ist Voraussetzung für die Ausführung von Angular.

## Docker
(K)Eine Art Virtual Machine. Die Grundidee ist von isolierten VMs wegzugehen und sich an einem modularen Konzept zu orientieren. Die theoretischen und technischen Hintergründe sind evtl. interessant, aber nicht primär relevant für unser Projekt.

[Home Page](https://www.docker.com/)

[Installation Guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository)

[Tutorial](https://training.play-with-docker.com/)

Der Erstellungsprozess des Dockerfiles wird vermutlich am Ende des Projektes stehen. Grundsätzlich gilt: läuft die App unter Ubuntu, dann läuft sie auch im Docker-Container.

## Datenbank Server
tba