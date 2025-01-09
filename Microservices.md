# Usermanager
## User Stories
- Ein Besucher kann einen User erstellen
- Ein Besucher kann sich einloggen
- Ein User kann seinen Account löschen
- Ein User kann seine eigenen Daten auslesen
- Ein User kann sein Passwort zurücksetzen
- Ein User kann seine Daten editieren
- Ein User kann alle Rollen auflisten
- Ein Admin kann alle User auflisten
- Ein Admin kann einen bestimmten User ansehen
- Ein Admin kann einen User löschen
- Ein Admin kann das Passwort eines Users zurücksetzen
- Ein Admin kann ein User anpassen

## ERD
![ERD_User](https://github.com/user-attachments/assets/ad84fed3-8531-4455-9692-908f355236f5)

## Endpoints
### Users
- GET /admin/users
- GET /admin/users/{id}
- DELETE /admin/users/{id}
- POST /admin/users/{id}/reset
- PUT /admin/users/{id}
- POST /auth/login
- GET /auth/me
- POST /auth/reset
- POST /users
- DELETE /users/me
- PUT /users/me

### Roles
- GET /roles

# Productmanager
## User Stories
- Ein Besucher kann alle Produkte sehen
- Ein Besucher kann alle Produkte nach der Kategorie filtern
- Ein Besucher kann ein Produkt suchen
- Ein Besucher kann ein bestimmtes Produkt ansehen
- Ein Besucher kann sich alle Kategorien auflisten lassen
- Ein Besucher kann ein Bild laden
- Ein Admin kann ein Produkt erstellen
- Ein Admin kann ein Produkt bearbeiten
- Ein Admin kann ein Produkt löschen
- Ein Admin kann eine Kategorie erstellen
- Ein Admin kann eine Kategorie editieren
- Ein Admin kann eine Kategorie löschen
- Ein Admin kann ein Bildobjekt erstellen
- Ein Admin kann ein Bildobjekt löschen

## ERD
![ERD_Produktverwaltung](https://github.com/user-attachments/assets/76fd2776-f484-425f-9b30-457632460795)

## Endpoints
- GET /products?q={searchTerm}&category={Category}
- GET /products/{id
- POST /products
- PUT /products/{id}
- DELETE /products/{id}
- GET /categories
- POST /categories
- PUT /categories/{id}
- DELETE /categories/{id}
- GET /pictures/{id}
- POST /pictures/{id}
- DELETE /pictures/{id}

# Warenkorb
## User Stories
- Ein User kann ein Produkt in den Warenkorb hinzufügen
- Ein User kann ein Produkt aus dem Warenkorb entfernen
- Ein User kann sein ganzen Warenkorb leeren
- Ein User kann seinen Warenkorb auslesen
- Ein User kann die Anzahl Elemente in seinem Warenkorb auslesen
- Ein User kann einen neuen Warenkorb erstellen sofern kein anderer Warenkorb aktiv ist.

## ERD
![ERD_Warenkorb](https://github.com/user-attachments/assets/a28ebc51-8730-4db8-9af2-78fddddbdf07)

## Endpoints
- GET /cart/items
- POST /cart/items
- DELETE /cart/items/{id}
- POST /cart
- DELETE /cart
