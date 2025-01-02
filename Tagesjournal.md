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
Heute habe ich alle Endpunkte für das User Management beendet. Alles ist nun implementiert, wie [hier](/007anthony/m321_shop/wiki/Microservices#userManagement) beschrieben. Ich habe noch Test User erstellt. Diese sollten mir beim Testen helfen. Ein Testuser ist der Admin User und der andere Testuser ist ein ganz normaler User. Um die Endpunkte zu testen habe ich Postman verwendet. Ich habe noch Validierungen für alle RequestBodies hinzugefügt. Dafür habe ich die validation Library von Spring-boot genutzt. Dazu habe ich noch den CircuitBreaker implementiert. Dieser sollte eingreifen, falls die Datenbank nicht mehr reagiert.

## Wo hatte ich Probleme?
Beim reset vom Passwort hatte ich Probleme, da ich mir nicht sicher war, was ich genau gebraucht habe. Ich hatte ein Logik Problem. Beim zurücksetzen des Passworts musste man das alte Passwort eingeben. Jedoch weiss man dieses nicht, wenn man das Passwort zurücksetzen möchte. Ich hatte auch Probleme beim Errorhandling. Ich war mir nicht sicher, welche Errors passen würden und welche Responses ich im Controller geben sollte.

## Was werde ich nächstes mal machen?
Nächstes mal werde ich mit der Produktverwaltung beginnen.