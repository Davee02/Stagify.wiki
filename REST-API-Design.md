# REST API Design

## Endpunkte

Die folgenden Endpunkte werden benötigt:
- Konzerte
  - Vorschläge für User lesen - GET /api/concerts/suggestions
  - Liste von allen lesen - GET /api/concerts/
  - Konzerte von bestimmten Künstler lesen - GET /api/concerts/artist/{artistId}
  - Erstellen - POST /api/concerts/
  - Updaten - PUT /api/concerts/{concertId}
  - Bannerfoto setzen - POST /api/concerts/{concertId}/artwork
- Künstler
  - Nach ID lesen - GET /api/artists/{artistId}
  - Nach Suchbegriff lesen - GET /api/artists/search/{searchKeyword}
  - Foto setzen - PUT /api/artists/{artistId}/photo
  - Updaten - PUT /api/artists/{artistId}
- Userdetails
  - Nach ID lesen - GET /api/users/{userId}
  - Updaten - PUT /api/users/{userId}
  - Foto setzen - PUT /api/users/{userId}/photo

## Properties

Die Entitäten haben folgende Properties:
- Konzert:
  - ID
  - Künstler ID
  - Bezeichnung
  - Beschreibung
  - Bannerfoto (Link zu Blob storage)
  - Start- & End-Zeitpunkt
  - Status (Waiting & Running)
  - Kaufstatus (Gekauft oder nicht gekauft) für User
- Künstler
  - ID
  - Bezeichnung
  - Beschreibung
  - Foto (Link zu Blob storage)
- Userdetails
  - E-Mail Adresse
  - Benutzername
  - Vor- und Nachname