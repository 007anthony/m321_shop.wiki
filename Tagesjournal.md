# 12.12.2024
## Was habe ich gemacht?
Heute habe ich meine Architektur fertig gestellt und habe diese ich diese hier [im Wiki dokumentiert](/007anthony/m321_shop/wiki/Architektur). Ebenfalls habe ich das Projekt aufgesetzt und habe den Eureka Server eingerichtet.

## Wo hatte ich Probleme?
Als ich ein Dockerfile für den Eureka Server einrichten wollte, habe ich zuerst das OpenJDK Image genutzt. Dieses hatte jedoch kein Maven. Ich hätte das Image auf Maven wechseln müssen, jedoch habe ich mich dazu entschieden ein Eureka Server Docker Image aus Dockerhub zu verwenden. Da der Eureka Server kein Custom Code beinhaltet und ich die Standardkonfigurationen verwende.

## Was werde ich nächstes mal machen?
Nächstes mal habe ich mir noch vorgenommen eine Planung zu machen, da diese heute leider vergessen gegangen ist. Doch es lohnt sich noch, da ich noch nicht wirklich angefangen hatte. Ebenfalls möchte ich mit den ersten Services beginnen.

# 19.12.2024
## Was habe ich gemacht?
Heute habe ich mir überlegt, wie die Microservices aussehen sollten. Dafür habe ich eine neue Seite erstellt. Ich habe damit begonnen User Stories zu definieren. Danach habe zu jedem Microservice ein ERD erstellt. Zum Schluss habe ich noch alle Endpunkte definiert, die ich brauchen werde.

## Wo hatte ich Probleme?
Ich wollte direkt beginnen mit dem Implementieren. Ich wusste aber nicht ganz womit ich anfangen sollte. Daher bin ich ein Schritt zurückgegangen und habe definiert, was ich eigentlich brauche.

## Was werde ich nächstes mal machen?
Nächstes mal werde ich die erstellten Issues noch überarbeiten. Jedes Issue wird eine Beschreibung erhalten. Als nächstes werde ich mir noch überlegen wie lange ich für ein Issue brauche und werde so einen Zeitplan erstellen. Dafür werde ich ein Project verwenden.

# 27.12.2024
## Was habe ich gemacht?
Heut habe ich die [Dokumentation der Microservices](/007anthony/m321_shop/wiki/Microservices) fertig gestellt. Ich habe hier dokumentiert, wie die Microservices aussehen sollten. Zu jedem Issue habe ich noch ein Issue erstellt. Ebenfalls habe ich mit der Benutzerregistrierung begonnen.

## Wo hatte ich Probleme
Ich habe beim erstellen des ERDs gemerkt, dass meine anfängliche Idee nicht ganz aufgeht. Also habe ich mithilfe von ChatGPT eine neue Idee ausgearbeitet.

## Was werde ich nächstes mal machen?
Nächstes mal möchte ich weiter mit dem Usermanagement machen

# 01.01.2024
## Was habe ich gemacht?
Heute habe ich mich um die Authentisierung gekümmert. Nun ist es möglich über ein JWT Token über den Usermanager erstellen zu lassen und diesen auch validieren zu lassen. Für die Validierung haben ich ein Security Filter erstellt.

## Wo hatte ich Probleme
Beim erstellen von Security Filter hatte ich viele Probleme. Da ich nicht mehr genau wusste, wie man einen Security Filter erstellt. Ebenfalls musste ich mich nochmals einlesen, um zu verstehen wofür man AuthenticationProvider braucht und was der Unterschied zu einem AuthenticationManager ist. Beim erstellen vom JWT Token hatte ich ein Problem beim auslesen vom Private und Public key. Ebenfalls habe ich vergessen die Authentication im SecurityContext zu setzen. Daher konnte ich auf keine geschützten Endpunkte zugreifen. Mit der Hilfe von Google und ChatGPT konnte ich meine Probleme lösen. Zum Schluss hatte ich noch einige 500 Errors bei Fehlern vom validieren vom JWT. Diese konnte ich jedoch leicht lösen.

## Was werde ich nächstes mal machen?
Nächstes mal werde ich alle Enpunkte beenden, die jeder eingeloggte User erreichen können sollte. Damit ich später dann endlich mit den Admin Endpunkten starten kann.

# 02.01.2024
## Was habe ich gemacht?
Heute habe ich alle Endpunkte für das User Management beendet. Alles ist nun implementiert, wie [hier](/007anthony/m321_shop/wiki/Microservices#usermanager) beschrieben. Ich habe noch Test User erstellt. Diese sollten mir beim Testen helfen. Ein Testuser ist der Admin User und der andere Testuser ist ein ganz normaler User. Um die Endpunkte zu testen habe ich Postman verwendet. Ich habe noch Validierungen für alle RequestBodies hinzugefügt. Dafür habe ich die validation Library von Spring-boot genutzt. Dazu habe ich noch den CircuitBreaker implementiert. Dieser sollte eingreifen, falls die Datenbank nicht mehr reagiert.

## Wo hatte ich Probleme?
Beim reset vom Passwort hatte ich Probleme, da ich mir nicht sicher war, was ich genau gebraucht habe. Ich hatte ein Logik Problem. Beim zurücksetzen des Passworts musste man das alte Passwort eingeben. Jedoch weiss man dieses nicht, wenn man das Passwort zurücksetzen möchte. Ich hatte auch Probleme beim Errorhandling. Ich war mir nicht sicher, welche Errors passen würden und welche Responses ich im Controller geben sollte.

## Was werde ich nächstes mal machen?
Nächstes mal werde ich mit der Produktverwaltung beginnen.

# 05.01.2025
## Was habe ich gemacht?
Heute habe ich leider nciht so viel geschafft, was ich mir vorgenommen hatte. Ich habe heute der User Management "dockerisiert". Mit dem Product Management konnte ich leider nicht beginnen.

## Wo hatte ich Probleme?
Meine Probleme lagen darin, dass ich nicht genau wusste, wie ich den Parent für den Shop in den Docker Container kriege. Ich hatte die ganze Zeit Probleme, dass das Artefakt nicht gefunden werden kann. Da es lokal gebuildet wurde und der Container das lokale Repo nicht kennt. Ich habe es versucht zu lösen, in dem ich das Maven Artefakt auf Github hochlade und dieses dann runterziehe. Da ich dies noch nie zuvor gemacht habe, brauchte ich ein bisschen, bis ich alles einrichten konnte. Vorallem mit dem einrichten der User Settings brauchte ich Zeit. Als das Artefakt oben war, ist mir aufgefallen, dass es in Github Package Registry keine Möglichkeit gibt, dass ich ein Artefakt anonym herunterziehe. Ich musste mich also einloggen. Ich fand dies jedoch nervig. Also habe ich versucht beim builden vom Image direkt das POM des Parents auch in das Image zu schieben. Ich konnte aber nichts ausserhalb vom Build Kontext holen. Ich habe aber rausgefunden, wie ich dies umgehe. So konnte ich nun das Docker file erstellen. Da ich Docker secrets verwende musste ich nun noch ein Skript schreiben, dass die Werte aus dem Secrets File nimmt.

## Was mache ich das nächste mal?
Nächstes mal möchte ich die Produktverwaltung machen. Also ganz sicher alle nicht Admin funktionen und das einloggen.

# 06.01.2025
## Was habe ich heute gemacht?
Heute habe ich mit dem Produktmanager begonnen. Ich habe fast alle Besucher Endpunkte fertig gestellt. Das einzige, dass noch fehlt ist der Bilder Endpunkt. Beim erstellen der Modells sind mir einige Dinge aufgefallen, die ich ändern musste. Die Änderungen habe ich zuerst gecoded und danach im Wiki angepasst.

## Wo hatte ich Probleme?
Mit dem Filtern beim ersten Endpunkt hatte ich noch Probeleme, da ich dies noch nie in Hibernate gemacht habe. Ich habe es mit Specifications gelöst. Hiermit kann ich komplexere Abfragen machen, als die die ich mit den Methoden erstellen kann. Die Fiter zu schreiben fand ich sehr schwer. Ich musste immer wieder nachschauen. Obwohl ich es geschafft habe, die Filter zu erstellen, die ich brauche, kenne ich mich bis jetzt noch nicht mit den Specifications aus. Ich habe noch nicht ganz den Überblick, was damit gemacht werden kann, da ich bloss die Filter Funktion genutzt habe und die Filter waren ziemlich einfache Filter.

## Was mache ich das nächste mal?
Nächstes mal werde ich die Admin Endpunkte erstellen, damit ich endlich Produkte im Webservice mutieren kann. Ebenfalls werde ich das Login System mit JWT Tokens erstellen, damit ich den Endpunkt nur für Admins erreichbar machen kann.

# 07.01.2025
## Was habe ich gemacht?
Heute habe ich den Endpunkt erstellt, um ein Bild vom Server zu holen. Man kann eine ID angeben und das Bild wird mithilfe des Filenames der in der Datenbank gespeichert ist aus dem Filesystem geladen und zurückgegeben. Danach habe ich mit der JWT authentisierung auf der Produktverwaltung begonnen.

## Wo hatte ich Probleme?
Beim holen des Bildes hatte ich keine grossen Probleme. Das einzige, dass einbisschen Probleme gemacht hat, war der Pfad zum File. Ich wollte, dass man den Pfad auch konfigurieren kann. Dies sollte beim Dockerisieren später helfen. Jedoch wollte es mit dem @Value nicht auf anhieb funktionieren. Das Problem war, dass ich hatte am Anfang des Strings ein Leerzeichen drin, dadurch hat es das File nicht gefunden. Mithilfe des Debuggers konnte ich das Problem erkennen und beheben. Bei der Authentisierung hatte ich gröbere Probleme. Besser gesagt ein gröberes Problem. Dieses konnte ich bis jetzt nicht beheben. der Feign Client kann den Host nicht finden. Es gibt irgendein Problem mit dem Load balancer. Ich nehme an, dass ich etwas falsch konfiguriert habe.

## Was mache ich das nächste mal?
Nächstes mal möchte ich die Authentisierung zum laufen bringen und die Produktverwaltung abschliessen. Falls es reicht, um fertig zu werden. Werde ich auch ein Docker image von diesem Service erstellen

# 09.01.2025
## Was habe ich gemacht?
Heute konnte ich die Authentisierung des Produktverwaltungsservice beenden. Ich konnte die Produktverwaltung heute auch abschliessen. Ich werde wahrscheinlich noch die Überprüfung des JWTs direkt auf der Produktverwaltung machen, anstelle auf dem Usermanager. Ich habe mir dieses ToDo aufgeschrieben. Jedoch mach ich dies nur, wenn ich am Schluss noch Zeit habe. Ich bin heute ziemlich schnell voran gekommen.

## Wo hatte ich Probleme?
Heute hatte ich eher kleinere Fehler. Ich habe zum Beispiel einmal die Endpunkte vom Admin Controller in die anderen Controller hinzugefügt, da es nur anstrengender war, einen einzelnen Controller für die Admin Funktionalitäten zu nutzen. Dabei habe ich vergessen die URL des Endpunktes anzupassen. Daher konnte ich nicht darauf zugreifen. Dieser Fehler konnte jedoch schnell behoben werden. Ebenfalls habe ich die Condition in einem  if-statement falsch gemacht und konnte bekam daher nicht das erwartete Ergebnis zurück.

## Was mache ich das nächste mal?
Nächstes mal werde ich den Warenkorb fertig machen. Beim Warenkorb werde ich die Implementierung für die JWT verifizierung auf dem Service direkt testen, um zu schauen, was besser ist. Ebenfalls werde ich den API Gateway schreiben. Dort möchte ich ein Endpunkt hinzufügen mit dem ich ein Bild als ein Form hinzufügen kann. Ebenfalls sollte die Löschmeldung ausgeführt vom Kafka von irgendeinem Service ausgeführt werden.

# 12.01.2025
## Was habe ich gemacht?
Heute habe ich den Warenkorb Service gemacht. Ich habe alle Endpunkte, die man braucht, um einen Warenkorb zu verwalten implementiert. Ebenfalls habe ich ein Core Projekt erstellt. Dieses Projekt beinhaltet die ganze JWT Authentisierung. Diese kann ich nun auf jedem Service verwenden.

## Wo hatte ich Probleme?
Um die JWT Authentisierung auszulagern musste ich den Key an einen Ort verschieben auf den alle Services zugreifen können. Als ich das gemacht habe, hatte ich das Problem, dass das ConfigurationProperty Bean nicht erstellt werden konnte, da die Keys nicht im Classpath waren. Daher kannte die Java Applikation den Path nicht und konnte das Path Objekt nicht erstellen. Dieses Problem konnte ich lösen, indem ich im KeyModel das location Property zu String geändert haben und das Path Objekt manuell im Java Code erstellt habe. Nun konnte ich ein Absoluten Pfad zum Key angeben und es lädt es kann es vom Filesystem laden.

## Was mache ich das nächste mal?
Nächstes mal möchte ich mit dem Frontend beginnen. Ich werde die React App erstellen und den Router implementieren. Ebenfalls werde ich die ersten Seiten implementieren. Voraussichtlich werde ich die Daten hardcoden, da ich das API-Gateway noch nicht gemacht habe.

# 16.01.2025

## Was habe ich gemacht?
Heute habe ich am Frontend gearbeitet und habe gleichzeitig den API-Gateway erstellt. Dieser sollte dem Frontend die Möglichkeit bieten, Requests auf die Services zu machen. Da die Services Random Ports haben, habe ich den Eureka Server genutzt, um die Services abzufragen.

## Wo hatte ich noch Probleme?
Ich hatte Probleme damit den API-Gateway zu erstellen. Als ich den erstellt habe, hatte ich ein CORS Problem. Es hat lange gedauert, um herauszufinden an was dieses Problem liegt. Das Problem war, der Preflight Request, der die CORS-Headers nicht hatte. Ein Preflight Request, ist ein Request, der vom Browser über die OPTIONS Methode gemacht wird, um zu überprüfen, ob dei abgefragte Resource sicher ist. Dieser wurde nicht automatisch richtig gehandelt. Der API-Gateway gab ein 404 Error zurück. Ich habe das Problem gelöst, indem ich eine Route für die Options Routes erstellt habe. Nun funktioniert es auch.

## Was mache ich das nächste mal
Nächstes mal werde ich das ganze Frontend beenden. Wenn ich noch Zeit habe, werde ich das styling noch anpassen. Ebenfalls möchte ich morgen die Dokumentation der Architektur und der Microservices anpassen.

# 18.01.2025
## Was habe ich gemacht?
Heute habe ich weiter am Frontend gearbeitet. Ich habe die Authetisierung beendet und habe ebenfalls den Warenkorb hinzugefügt. Ebenfalls habe ich React Contexts hinzugefügt. Diese habe ich hinzugefügt, damit ich einheitliche States habe, die ich verändern kann und sich diese auf alle Webseiten auslöst.

## Wo hatte ich Probleme?
Heute hatte ich nicht wirklich grosse Probleme. Ich wusste nicht, wie man ein Context erstellt. Also musste ich einbisschen Recherchieren. Es ging jedoch schnell bis ich dies zum laufen gebracht habe. Ebenfalls hatte ich ein Bug mit dem Token. Diesen konnte ich aber auch schnell lösen

## Was mache ich das nächste mal?
Morgen ist der Abgabe Termin. Als werde ich morgen das ganze Projekt beenden. Ebenfalls muss ich die Dokumentation noch ergänzen.

# 19.01.2025
## Was habe ich gemacht?
Heute wollte ich die Applikation fertig stellen. Leider wurde ich nicht ganz fertig. Ich habe einen Endpunkt erstellt mit dem ich mithilfe eines multipart-forms ein Bild in das Filesystem speichere. Ebenfalls habe ich mit dem Kafka-Consumer für das Löschen des Files begonnen.

## Wo hatte ich Probleme?
Mein grösstes Problem heute war vermutlich die Zeit. Ich konnte den Kafka-Consumer zum Beispiel nicht fertig stellen. Der Code wäre da, jedoch hatte ich ein Problem, dass ich in dieser wenigen Zeit, die mir noch geblieben ist, nicht beheben konnte. Ebenfalls konnte ich das Formular im Frontend für die Erstellung von Produkten nicht machen. Stand heute muss man das Formular im Postman aufrufen.

## Was mache ich das nächste mal?
Das Projekt ist soweit abgeschlossen. Das einzige, dass ich noch machen werde, ist ein sauberes Docker-compose File zu erstellen. Denn auf dem jetzigen Stand funktionieren die Microservices nicht richtig. Ebenfalls werde ich den Kafka-Consumer auf einem separaten Branch pushen, damit dieser nichts kaputt macht.