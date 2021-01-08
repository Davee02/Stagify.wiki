# Arbeitsjournal

## Woche 0 (12.11 - 19.11)

- Thema bestimmen
- Git(-Hub) Repository erstellen
- Backlog erstellen
- Grundstruktur für Projekt erstellen

## Woche 1 (19.11 - 26.11)

- Azure App Services erstellen (Frontend & Backend)
- Azure Postgres Database erstellen
- CI Build für Frontend & Backend erstellen(läuft nach Push auf beliebigen branch)
- CD Build für Frontend & Backend erstellen(läuft nach Push auf master branch)
- Master-Branch auf Github protecten (keine pushes auf master, pull requests müssen reviewed werden, build in pull requests müssen grün sein)
- Postgres Engine in Backend einbinden
- Docker Compose File erstellen, das Postgres startet, um lokal entwickeln zu können
- Standard Landingpage von Angular entfernen
- Korrekte CORS-Header im Backend mitschicken
- Erster Test-API-Call von Frontend ins Backend, um Verbindung auf prod zu testen

## Woche 2 (26.11 - 03.12)

- API Endpoints besprochen
- Mit Detailplanung der API begonnen
- CI Build massiv beschleunigt
- Frontend Planung Auflistung aller Pages
- Frontend erste Mockups (Home, Artist Detail, Konzert Detail)
- Linter in CI für TypeScript und Python Files hinzugefügt

## Woche 3 (03.12 - 10.12)

- Navigation Bar design implementation
- Home Page Design Implementation gestartet 
- Überflüssige Admin Page von Django entfernt
- Authentifizuerung in Backend implementiert (registrieren, anmelden, userinfo abrufen, abmelden)
- Debug Mode im Backend über Environment Variable konfigurierbar machen
- Model und API Endpunkte für Konzerte erstellt (inkl. File Upload auf Azure Blob Storage)

> Home Page redesign: Banner zu breit, nicht klar was anzeigen falls kein user angemeldet ist.

## Woche 4 (10.12 - 17.12)

- Weitere Punkte zur Dokumentation hinzugefügt
- Readme erweitert (How To Debug)
- Vor- und Nachname zum User Model hinzugefügt
- Weitere API-Endpunkte umgesetzt (alle Konzerte lesen, Konzertvorschläge für User bekommen, Künstler erstellen)
- Frontend Registrierung/Anmeldung umgesetzt - braucht noch State management, um zu schauen, ob user eingeloggt ist

## Schulferien

- Grosse Teile der PA-Dokumentation umgesetzt
- Logo erstellt
- Alle restlichen REST-Endpoints im Backend erstellt
- Tests im Backend erstellt
- Weiterarbeit im Frontend (Home-Page, Registrierung & Login, User-Page)

## Letze Woche

- PA-Dokumentation fertiggestellt
- Weiterarbeit im Frontend (User-Page, Artist-Page, Ticket kaufen)
- Versenden von Emails vom Backend
- Code Formatter hinzugefügt
- Prüfen von Code Formatierung im CI Build
