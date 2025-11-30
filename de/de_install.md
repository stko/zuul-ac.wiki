# Wie baue ich Zuul in mein Haus ein?

Jetzt wird's technisch: Zuul kann auf zwei Arten arbeiten:
* als  eine Art Software- Baugruppe, die man zu seiner bestehenden Smart-Home- Anlage hinzufügt
* oder als ein eigenständiges Produkt für einfache Tür-auf-Anwendungen

Es handelt sich um ein Python- Script, was per Websocket mit dem Smart-Home kommuniziert und so mit den gängigen Open-Source Anwendungen (OpenHab,NodeRed, FHEM, HomeAssistant, IOBroker usw.) kompatibel sein dürfte.

## Erzeugen unseres eigenen Tür- Telegram- Bots


Zuerst braucht man natürlich den Telegram Messenger und einen eigenen Account. Weil man im Browser viel einfacher Texte aus dem Chat kopieren kann als auf dem Handy, empfehle ich zur weiteren Installation das [Web-Interface von Telegram](https://web.telegram.org)


Wenn Telegram einsatzbereit ist, sucht man in den Kontakten nach ```botfather```, dem Telegram- eigenen Bot- Verwalter, und startet einen Chat mit diesem Bot.

Mit dem Kommando ```/newbot``` wird die Generierung unseres eigenen Bots gestartet und man muß ein paar Fragen beantworten. 

Den ```Usernamen```, den man dabei angibt, sollte man sich natürlich merken, damit man den eigenen Bot später in Telegram auch wiederfindet.


Am Ende wird dann der sog. ```HTTP API Token``` angezeigt. Diese lange Zeichenkette ist quasi der Ausweis, mit der sich unser Zuul- Programm dann beim Telegram Service anmeldet, um als Bot agieren zu können. Darum kopiert man diese Zeichenkette aus dem Chat- Fenster und speichert sie am besten in einer separaten Textdatei.




Mit diesem Token ausgerüstet, können wir jetzt installieren und konfigurieren.

## Installation

Zuul läuft entweder ganz konventionell als Sammlung von Python- Scripten, kann aber auch als Docker Image angelegt und als Container gestartet werden. 


### Als Python - Script



Hiermit kopieren wir alle Zuul- Dateien auf unsere Platte
```
git clone https://github.com/stko/zuul-ac.git
```


Wir wechseln ins neue Verzeichnis und starten Zuul

```
cd zuul-ac
python3 zuulac.py
```


### Als Docker - Image
Wenn man Zuul als Dockerimage installieren möchte, reicht der Aufruf

```
docker build -t zuulac  https://github.com/stko/zuul-ac.git
```

Danach kann das Image gestartet gestartet werden

```
docker run  --mount source=zuul,target=/config -p 8000:8000 --name zuulac zuulac 
```

Wenn der Container noch mit einem anderen Container kommunizieren soll (also eher der Normalfall), dann muß man ihn noch dem entsprechenden Netzwerk zuordnen mit dem --network parameter

```
docker run  --mount source=zuul,target=/config -p 8000:8000 --network=nodered_default --name zuulac  zuulac 
```

Um ihn im Hintergrund zu parken, fehlt letztlich noch der --detach (oder -d) Parameter

```
docker run  --mount source=zuul,target=/config -p 8000:8000 --detach --network=nodered_default --name zuulac zuulac 
```

oder für docker-compose hier der Eintrag für die docker-compose.yml:

```
services:
  zuulac:
    image: "zuulac"
    ports:
      - "8000:8000"
    volumes:
      - zuul:/config
    depends_on:
      - nodered
    restart: always

volumes:
  zuul:
```

## Konfigurieren über das Web- Interface

In der Ursprungs- Konfiguration kann man Zuul über seinen eingebauten Webserver auf Port http://localhost:8000/ erreichen. 

Dort kann man dann, wenn man Zuul als normales Python- Script gestartet hat, die Parameter des Webservers ändern und danach das Programm nochmal neu starten, um die Webserver-Änderungen wirksam werden zu lassen.

Läuft aber Zuul als Docker- Container, sollte man die Webserver- Parameter **nicht** ändern.


Wenn man dann mit den Webserver- Einstellungen fertig und zufrieden ist, trägt man bei ```Telegram Bot Token``` den  beim Anlegen des eigenen Bots erzeugten API Token ein. Beim Speichern wird der Bot damit gestartet, man muß das Programm selber dazu nicht nochmal neu starten.


Damit ist der Bot schonmal online und kann jetzt unter seinem ```Usernamen``` in den Telegram- Kontakten gesucht und gefunden werden.


Er kennt aber seinen Herrn und Meister noch nicht.

Wenn man nun also einen Chat mit dem Bot startet, spricht einen der Bot als "Unbekannter User (1234567890)" an. Wichtig ist dabei die Nummer in der Klammer(), denn das ist unsere **eigene** interne Telegram- ID.

Man nimmt sich also seine eigene dort angezeigte ID und trägt sie in der Web- Konfiguration als Admin- Nummer ein. 

Jeder User, der dort als Admin eingetragen ist, hat immer einen gültigen Schlüssel, d.h. er kann immer die Tür öffnen und seinen Schlüssel weiter verleihen.

Wenn man sich selber eingetragen und gespeichert hat und nochmal irgendwas an den Bot schreibt, sollte dieser nun statt "unbekannter User" nun das normale Schlüssel-Menü anbieten.


Damit ist die grundsätzliche Installation und Konfiguration abgeschlossen, ab jetzt kann man Zuul ganz einfach über den Telegram Messenger bedienen, Schlüssel verleihen, zurück holen usw.


Um aber nun auch eine echte Tür öffnen zu können, braucht man noch eine Verbindung zwischen Zuul und dem eigenen Smart-Home.

## Smart-Home Anbindung

Zuul kommuniziert mit dem Smart-Home über Web-Sockets, oder genauer gesagt, Zuul wartet auf eingehende Verbindungen auf dem in der Konfiguration hinterlegten Port.

Diese Verbindung arbeitet in beide Richtungen, d.h. Zuul beantwortet nicht nur Anfragen, sondern schickt selber auch welche. Das Smart-Home muß also auch selber über den Websocket hereinkommende Anfragen beantworten können.

Genauere Informationen über den Datenaustausch finden sich in der [Backend- Beschreibung](en_backend)




### NodeRED
Für NodeRED findet sich im NodeRED Verzeichnis ein fertiger Flow als Beispiel

## Als Einzelanwendung
Wenn eine Anbindung an ein Smart- Home nicht nötig erscheint, kann Zuul auch für sich selber laufen. Es gibt da das Skript [zuul_standalone_example.py](https://github.com/stko/zuul-ac/blob/master/zuul_standalone_example.py), was zeigt, wie man ein kleines eigenes Steuerungsprogramm mit Zuul im Hintergrund programmiert.

Dieses Beispiel kann als `zuul_standalone.py' kopiert und auf die individuellen Anforderungen der eigenen Anwendung angepasst werden.

### Installation eines Raspberry Pi mit Ansible
Als ein Anwendungsbeispiel für die oben genannte Einzelanwendung gibt es ein passendes [Ansible](www.ansible.com) Playbook im `ansible` Ordner, welches einen jungfräulichen Raspberry mit einem kompletten Zuul-AC Setup versieht.

Dieses Beispiel beinhaltet das Skript `zuul_standalone.py`. Dieses liest QRCodes von einem seriellen QRCode Reader (z.B. GM861) am UART an GPIO 14/15.

Nach erfolgreicher User- Authentifizierung wird der Ausgang GPIO 2 für drei Sekunden auf High gesetzt (um einen Türöffner anzusteuern)

Als Hardwware findet sich im `hardware` Ordner ein 3D Gehäuse Modell, wo ein Raspi Zero und der QR-Code Leser reinpassen.

Ebenso findet sich dort ein Schaltbild für eine elektronische Schaltung zum Schalten eines Türöffners. ACHTUNG: Das Design der Schaltung ist NUR für Wechselspannung- Stromversorgung des Türöffners ausgelegt, NICHT für Gleichspannungs- Versorgung!

Nachdem die Installation durchgelaufen ist, kopiert man nur noch, falls notwendig, sein selbst angepasstes `zuul_standalone.py` in den `/home/pi/installdir/zuulac` -Ordner. Nach einem Neustart startet auch die eigene Anwendung.