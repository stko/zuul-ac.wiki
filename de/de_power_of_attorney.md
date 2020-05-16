# Zugang für Hilfsdienste per Vollmacht 

Mathematik macht's möglich: Mit Zuul kannst Du Deine Tür sogar z.B. für Hilfsdienste oder Deine Packet-Station für den Lieferdienst freigeben, **ohne** das Du dies explizit mit dem jeweiligen Dienst verhandeln oder irgendwelche Dinge vorher austauschen musst.

Das setzt natürlich voraus, das Du dem Dienst soweit vertraust, dass dessen Mitarbeiter auch jederzeit Deine Tür öffnen dürfen, denn da dieses Feature primär für Hilfsdienste gedacht ist, ist es auch rund um die Uhr gültig und wird nicht durch weitere Regeln eingeschränkt. Wäre ja blöd, wenn Du um 23:00 dringend mal einen Arzt brauchst, aber die Tür nur bis 22:00 freigeschaltet wäre.

Damit der Hilfsdienst nun nicht doch die Tür eintritt, wäre die Festlegung, dass man an der Tür einmal den Zuul- QRCode **und** den Hinweis anbringst, dass die Tür auch vom Dienst yxz geöffnet werden kann.

Der Hilfsdienst sieht diesen Hinweis, scannt dann den Türcode mit einer [speziellen Web-App](https://stko.github.io/zuul-ac/sc/servicescan.html) und öffnet  die Tür mit einem Barcode, der ihn als Mitarbeiter des Hilfsdienst ausweist.

Aus der Sicht des Hilfsdienstes kann man sagen: Du brauchst nicht alle Türen zu kennen - die Tür kennt Dich...


## Die Technik dahinter 
Der technisch Interessierte möchte wahrscheinlich wissen, wie dieses Verfahren hinter den Kulissen funktioniert, darum hier eine pseudo-wissenschaftliche Erklärung:

Wie kaum anders zu erwarten, läuft das Ganze mit einem Public Key- Verfahren, im Detail dann auch noch mit elliptischen Kurven, damit die Schlüssel nicht zu lang werden und so der erzeugte Barcode auf den kleinen Handy- Displays noch lesbar bleibt.


Wir haben dabei drei Akteure: Die Tür, den Mitarbeiter und den Hilfsdienst, Alle Drei werden repräsentiert als Messenger-Kontakte, Tür und Hilfsdienst sind Zuul-Bots. Tür und Hilfsdienst haben einen Namen, der Mitarbeiter hat eine messenger-interne ID.

Beim ersten Start von Zuul beim Hilfsdienst wird ein Public/Secret- NIST192p Key Pair erzeugt (key <sub> public</sub> / key <sub>secret</sub>) sowie ein Hash (die ersten 10 Zeichen eines SHA1) über den Hilfsdienst-Namen (hash <sub>Hilfsdienst</sub>)

Der Hilfsdienst veröffentlicht dann hash <sub>Hilfsdienst</sub> und key <sub> public</sub> z.B. auf seiner Webseite als *Zertifikat*

Der Anwender, der diesen Hilfsdienst freischalten möchte, holt sich das *Zertifikat* von der Hilfsdienst- Webseite und trägt es in seiner Tür- Konfiguration ein.

Soweit die Vorbereitungen.

Jetzt steht der Mitarbeiter vor der Tür und will sie öffnen. Dazu scannt er mit der [Zuul-Zertifikats-App](https://zuul-ac.github.io/sa) den Barcode an der Tür. Diese Scan-App macht nichts anderes, als den Namen der Tür aus dem Barcode zu filtern und diesen dann als Parameter weiter an den Zuul-Bot des Hilfsdienstes zu melden. Der Zuul-Bot nimmt dies als Aufforderung, eine Vollmacht zu erstellen:

1. zum einen kennt er den Mitarbeiter, denn von dessen Handy kommt die Anforderung. Daraufhin wird dessen User-ID in einen hash <sub>Mitarbeiter</sub> gepackt
+ ebenso wird der Name der Tür auch in einen hash <sub>Tür</sub> gewandelt
+ und die aktuelle Uhrzeit wird in einen Zeitstempel gepackt.
+ dies wird noch um den hash <sub>Hilfsdienst</sub> ergänzt
+ und zu guter letzt wird dies mit dem key <sub>secret</sub> digital *signiert*


Das fertige Datenpacket enthält also folgende Aussage
* **wer** (hash <sub>Mitarbeiter</sub>)
* möchte **wann** (Zeitstempel)
* **welche** Tür öffnen (hash <sub>Tür</sub>)
* und ist dafür **von wem** (hash <sub>Hilfsdienst</sub>)
* bevollmächtigt (*Signatur*)

Dieses Datenpacket wird dann in einen QRCode gewandelt und an das Handy des Mitarbeiters geschickt. Der zeigt es dann der Tür- Kamera, und der Zuul-Bot untersucht die Daten:
* anhand des hash <sub>Hilfsdienst</sub> wird geprüft, ob ein passendes Zertifikat hinterlegt ist, was ja Grundbedingung für eine Öffnung ist
* wenn ja, wird die *Signatur* überpüft, ob das Datenpacket wirklich von dem Hilfsdienst kommt
* dann wird anhand hash <sub>Tür</sub> geprüft, ob die Vollmacht auch für diese Tür gedacht ist
* und letztlich wird anhand des Zeitstempels geprüft, ob die Vollmacht wirklich aktuell und nicht schon alt ist.


Wenn alle diese Bedingungen erfüllt sind, wird die Tür geöffnet.

Der hash <sub>Mitarbeiter</sub> wird nicht ausgewertet, weil die Tür die Mitarbeiter des Hilfsdienstes ja nicht kennen braucht. Die Tür könnte diesen Wert aber aufzeichnen, um später noch zu wissen, wer da war. Der Hash selber ist anonymisiert, es werden also keine persönlichen Daten gespeichert.
