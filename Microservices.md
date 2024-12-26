# Usermanager
## User Stories
- Ein Besucher kann einen User erstellen
- Ein Besucher kann sich einloggen
- Ein User kann seinen Account löschen
- Ein User kann seine eigenen Daten auslesen
- Ein User kann sein Passwort zurücksetzen
- Ein User kann seine Daten editieren
- Ein Admin kann alle User auflisten
- Ein Admin kann einen bestimmten User ansehen
- Ein Admin kann einen User löschen
- Ein Admin kann das Passwort eines Users zurücksetzen
- Ein Admin kann die Rolle eines Users anpassen

## ERD
![ERD_User](https://github.com/user-attachments/assets/08f93454-5cac-40d4-ba7f-a02327dfe84c)

## Endpoints
### Users
- GET /users
- GET /users/{id}
- POST /users
- PUT /users/{id}
- DELETE / users/{id}
- DELETE /users/me
- POST /auth/login
- POST /auth/verify
- GET /auth/me
- POST /auth/reset

### Roles
- GET /roles

# Productmanager
## User Stories
- Ein Besucher kann alle Produkte sehen
- Ein Besucher kann ein bestimmtes Produkt ansehen
- Ein Besucher kann alle Produkte nach der Kategorie filtern
- Ein Besucher kann ein Produkt suchen
- Ein Besucher kann sich alle Kategorien auflisten lassen
- Ein Admin kann ein Produkt erstellen
- Ein Admin kann ein Produkt bearbeiten
- Ein Admin kann ein Produkt löschen

## ERD

## Endpoints
- GET /products?q={searchTerm}&category={Category}
- GET /products/{id}
- POST /products
- PUT /products/{id}
- DELETE /products/{id}
- GET /categories

# Warenkorb
## User Stories
- Ein User kann ein Produkt in den Warenkorb hinzufügen
- Ein User kann ein Produkt aus dem Warenkorb entfernen
- Ein User kann sein ganzen Warenkorb leeren
- Ein User kann seinen Warenkorb auslesen
- Ein User kann die Anzahl Elemente in seinem Warenkkorb auslesen

## ERD
## Endpoints
- GET /cart/items
- POST /cart/items
- DELETE /cart/items/{id}
- DELETE /cart
