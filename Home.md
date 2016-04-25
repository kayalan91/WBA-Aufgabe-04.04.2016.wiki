Welcome to the WBA-Aufgabe-04.04.2016 wiki!

1. Erklären Sie die fünf wesentlichen Elemente des frühen Web, die immer noch die Kernelemente des modernen Web sind!
Uniform Ressource Locator (URL)
	HTTP
	Web Server Software
	HTML
	Browser

2.  Beschreiben Sie Vor- und Nachteile von Browser-basierten Anwendungen im Vergleich zu installierten     Anwendungen!
Vorteile:
		 
	Erreichbar von jedem internetfähigen Gerät
	Nutzbar unabhängig von OS und Browser
	Updates nur auf Serverseite, nicht auf jedem Gerät
	Zentral gespeichert -> geringere Sicherheitsbedenken
                               gegenüber lokale Speicherung

	Nachteile
		 
	Internetverbindung benötigt
	Daten werden über das Internet übertragen (Sicherheitsrisiko)
	Bedenken gegenüber Speicherung,
        Lizenzierung und Nutzung der hoch geladenen Daten
	manche WebSeiten werden in verschiedenen Browsern 
        unterschiedlich dargestellt
	u.u zusätzliche Software nötig
3. Was versteht man unter dem Begriff Request for Comment (RFC)?
Dort werden neue Protokolle veröffentlicht.
        Request for Comments. Institution für die Standartisierung von HTML / HTTP.

4Beschreiben Sie Aufbau und Rolle des Uniform Ressource Locator! 
                 
                   http://www.irgendwas.de/index.php?page=1#ojosi
		    ^             ^       ^           ^        ^ 
		 Protokoll     Domain    Path  Query-String   Fragment  


5. Was  versteht man unter dem Begriff Ressource?
	 
	i.A : "Eine Ressource ist alles und jenes über das man sprechen kann"
        Ressourcen ( Einheiten , Objekte ) die man sinnvoll in einer Repräsentation (HTML / XML-Seite)
        übertragen kann.

 6. Was versteht man unter URL, URN, URI?
	
	URL: Uniform Ressource Locator (z.B. http://irgendwas.de)
	URI: Uniform Ressource Identifer (z.B. irgendwas.de)
	URN: Uniform Ressource Name bezeichnet ein URI ortsunabhängig



7.Was ist die Rolle und sind die Vorteile des Domain Name System?

        Das DNS dient der Namensauflösung von IP-Adressen. 
        Namen kann sich der Mensch deutliche besser merken, als Zahlen.

 8.Beschreiben Sie die wesentlichen Schritte des domain name address resolution process!
	 
       Wenn die geforderte IP unbekannt ist, wird zuerst der DNS resolver gefragt,
       ob er die passende IP kennt. Wenn nicht, wird der lokale DNS Server gefragt,
       dann der DNS-Server der TLD, dann der DNS Server der SLD. 
       Wenn es noch mehr Level gibt, werden diese nacheinander abgefragt,
       bis die IP Adresse gefunden wurde.


9.Wie viele request Operationen werden zum Anzeigen einer einzelnen Web Seite ausgeführt?
	 
	mindestens 1

10.Erklären Sie den Unterschied zwischen statischen und dynamischen Web Seiten!
	 
	Eine statische Webseite wird so aufgerufen wie sie auf dem Server gespeichert ist.
	Eine dynamische Webseite wird zur Laufzeit generiert. Es werden Daten von Datenbanken eingelesen.
        Sie ist für jeden User individuell.


11.Erklären sie die Begriffe Anwendungslogik und Präsentationslogik!
        Anwendungslogik = Abgrenzung der durch die Aufgabenstellung selbst motivierten Logik 
        eines Softwaresystems von der technischen Implementierung zum Ziel hat. 
        Allerdings ist der Begriff unscharf, da eine klare Trennung oft nicht möglich ist.
        Präsentationslogik =


12. Erklären Sie das Konzept der HTTP Status Codes!
	 
	200: Anfrage erfolgreich
	301: Die angefragte Datei ist verschoben 
	304: Die angefragte Datei ist nicht neuer, als die im Cache
	307: ähnlich 301
	400: der Header oder die Anfrage hält sich nicht an die Vorgabe des HTTP
	401: Geschützte Datei
	404: Die angefragte Datei wurde nicht gefunden
	414: URI zu lang
	500: 

        Allgemein : 
   
        2xx : erfolgreiche Antworten
        3xx : weitergeleitete, relatierte Antworten
        4xx : Client-errors
        5xx : Server-errors


13. Was versteht man unter einem Servlet?
	 
        Java Klasse eine Webservers, die Anfragen von Clients entgegen nimmt und beantwortet.
        GET reagieren --> HTML zurückgegeben
        Beim HTTP Server unter bestimmter URL registiert, Aufgerufen sobald Client URL anspricht.
        Übergang statisches --> dynamisches Web


