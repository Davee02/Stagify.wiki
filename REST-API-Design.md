# REST API Design

## Endpunkte

Die folgenden Endpunkte werden benötigt:
- Konzerte
  - Vorschläge für User lesen - GET /api/concerts/suggestions
  - Liste von allen lesen - GET /api/concerts/
  - Konzerte von bestimmten Künstler lesen - GET /api/concerts/artist/{artistId}
  - Erstellen - POST /api/concerts/
  - Nach ID abrufen - GET /api/concerts/{concertId}
  - Updaten - PUT /api/concerts/{concertId}
  - Bannerfoto setzen - POST /api/concerts/{concertId}/artwork
- Künstler
  - Nach ID lesen - GET /api/artists/{artistId}
  - Nach Suchbegriff lesen - GET /api/artists/search/{searchKeyword}
  - Foto setzen - PUT /api/artists/{artistId}/photo
  - Updaten - PUT /api/artists/{artistId}
- Authentifizierung
  - Registrieren - POST /api/user/register
  - Anmelden - POST /api/user/login
  - Abmelden - POST /api/user/logout
  - Eigene Userdetails abrufen - GET /api/user/
  - Eigene Userdetails updaten - PUT /api/user/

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

## Schemata

### Authentifizierung

#### Registrieren

POST /api/user/register

Request body:
```json
{
    "username": "username",
    "password": "password",
    "email": "email@example.com"
}
```

Response:
```json
{
    "message": "Status message"
}
```

#### Anmelden

POST /api/user/login

Request body:
```json
{
    "username": "username",
    "password": "password"
}
```

Response:
```json
{
    "message": "Status message"
}
```

#### Abmelden

POST /api/user/logout

Request body:
`empty`

Response:
```json
{
    "message": "Status message"
}
```

#### Eigene Userdetails abrufen

GET /api/user/

Request body:
`empty`

Response:
```json
{
    "id": 1,
    "email": "email@example.com",
    "username": "username"
}
```

#### Eigene Userdetails updaten

PUT /api/user/

Request body:
```json
{
    "username": "username",
    "password": "password",
    "email": "email@example.com"
}
```

Response:
```json
{
    "message": "Status message"
}
```

### Konzerte

#### Erstellen

PUT /api/concerts/

Request body:
```json
{
    "displayname": "Concert #1",
    "description": "Yay, Concert #1!"
}
```

Response:
```json
{
    "message": "Status message"
}
```

#### Nach ID abrufen

GET /api/concerts/{concertId}

Request body:
`empty`

Response:
```json
{
    "id": 1,
    "displayname": "Concert #1",
    "description": "Yay, Concert #1!",
    "artwork": "https://example.com/photo.png"
}
```

#### Bannerfoto setzen

POST /api/concerts/{concertId}/artwork

Request body:
Photo you want to set in form-data with key `artwork`

Response:
```json
{
    "message": "Status message"
}
```