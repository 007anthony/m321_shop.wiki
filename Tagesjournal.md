# 12.12.2024
## Was habe ich gemacht?
Heute habe ich meine Architektur fertig gestellt und habe diese ich diese hier [im Wiki dokumentiert](/007anthony/m321_shop/wiki/Architektur). Ebenfalls habe ich das Projekt aufgesetzt und habe den Eureka Server eingerichtet.

## Wo hatte ich Probleme?
Als ich ein Dockerfile für den Eureka Server einrichten wollte, habe ich zuerst das OpenJDK Image genutzt. Dieses hatte jedoch kein Maven. Ich hätte das Image auf Maven wechseln müssen, jedoch habe ich mich dazu entschieden ein Eureka Server Docker Image aus Dockerhub zu verwenden. Da der Eureka Server kein Custom Code beinhaltet und ich die Standardkonfigurationen verwende.

## Was werde ich nächstes mal machen?
Nächstes mal habe ich mir noch vorgenommen eine Planung zu machen, da diese heute leider vergessen gegangen ist. Doch es lohnt sich noch, da ich noch nicht wirklich angefangen hatte. Ebenfalls möchte ich mit den ersten Services beginnen.