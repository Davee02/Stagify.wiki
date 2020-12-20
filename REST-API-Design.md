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
  - Alle lesen - GET /api/artists/{artistId}
  - Nach Suchbegriff lesen - GET /api/artists/search/{searchKeyword}
  - Avatar setzen - POST /api/artists/avatar
  - Updaten - PUT /api/artists/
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
  - Startzeitpunkt
  - Dauer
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

`POST /api/user/register`

**Request body:**
```json
{
    "username": "username",
    "password": "password",
    "email": "email@example.com",
    "firstname": "firstname",
    "lastname": "lastname"
}
```

**Response:**
```json
{
    "message": "Status message"
}
```

#### Anmelden

`POST /api/user/login`

**Request body:**
```json
{
    "username": "username",
    "password": "password"
}
```

**Response:**
```json
{
    "message": "Status message"
}
```

#### Abmelden

`POST /api/user/logout`

**Request body:**
`empty`

**Response:**
```json
{
    "message": "Status message"
}
```

#### Eigene Userdetails abrufen

`GET /api/user/`

**Request body:**
`empty`

**Response:**
```json
{
    "id": 1,
    "email": "email@example.com",
    "username": "username",
    "firstname": "firstname",
    "lastname": "lastname"
}
```

#### Eigene Userdetails updaten

`PUT /api/user/`

**Request body:**
```json
{
    "username": "username",
    "password": "password",
    "email": "email@example.com",
    "firstname": "firstname",
    "lastname": "lastname"
}
```

**Response:**
```json
{
    "message": "Status message"
}
```

### Konzerte

#### Erstellen

`POST /api/concerts/`

**Request body:**
```json
{
    "displayname": "Concert #1",
    "description": "Yay, Concert #1!",
    "duration": 5000,
    "startDateTime": "2020-12-12T15:00:00",
    "artist": 1
}
```

**Response:**
```json
{
    "message": "Status message"
}
```

#### Nach ID abrufen

`GET /api/concerts/{concertId}`

**Request body:**
`empty`

**Response:**
```json
{
    "id": 1,
    "displayname": "Concert #1",
    "description": "Yay, Concert #1!",
    "artwork": "https://example.com/photo.png",
    "duration": 6000,
    "startDateTime": "2021-12-12T15:00:00Z",
    "artist": 2,
    "state": 0
}
```

**State 0** = Waiting
**State 1** = Running

#### Alle abrufen

`GET /api/concerts/`

**Request body:**
`empty`

**Response:**
```json
[
    {
        "id": 1,
        "displayname": "Concert #1",
        "description": "Yay, Concert #1!",
        "artwork": "https://example.com/photo1.png",
        "duration": 1000,
        "startDateTime": "2020-12-12T15:00:00Z",
        "artist": 1,
        "state": 0
    },
    {
        "id": 2,
        "displayname": "Concert #2",
        "description": "Yay, Concert #2!",
        "artwork": "https://example.com/photo2.png",
        "duration": 6000,
        "startDateTime": "2021-12-12T15:00:00Z",
        "artist": 2,
        "state": 1
    }
]
```

#### Suggestions für eigenen User abrufen

`GET /api/concerts/suggestions?count=10`

Wenn Query-Parameter `count` nicht mitgegeben wird, wird der Standardwert `5` genommen.
Momentan werden einfach zufällige Konzerte von der Datenbank gelesen. In Zukunft wird noch ein Algorithmus entwickelt, der konkrete Empfehlungen für den User erstellt.

**Request body:**
`empty`

**Response:**
```json
[
    {
        "id": 1,
        "displayname": "Concert #1",
        "description": "Yay, Concert #1!",
        "artwork": "https://example.com/photo1.png",
        "duration": 6000,
        "startDateTime": "2021-12-12T15:00:00Z",
        "artist": 2,
        "state": 0
    },
    {
        "id": 5,
        "displayname": "Concert #5",
        "description": "Yay, Concert #5!",
        "artwork": "https://example.com/photo5.png",
        "duration": 1000,
        "startDateTime": "2010-12-12T15:00:00Z",
        "artist": 4,
        "state": 1
    }
]
```

#### Konzert updaten

`PUT /api/concerts/{concertId}/`

**Request body:**
```json
{
    "displayname": "Concert #1",
    "description": "Yay, Concert #1!",
    "artwork": "https://example.com/photo1.png",
    "duration": 6000,
    "startDateTime": "2021-12-12T15:00:00Z",
    "artist": 2,
    "state": 1
}
```

**Response:**
```json
{
    "message": "Status message"
}
```

#### Bannerfoto setzen

`POST /api/concerts/{concertId}/artwork`

**Request body:**
Photo you want to set in form-data with key `artwork`

**Response:**
```json
{
    "message": "Status message"
}
```

#### Konzerte von bestimmten Künstler lesen

`GET /api/concerts/artist/{artistId}`

**Request body:**
`empty`

**Response:**
```json
[
    {
        "id": 1,
        "displayname": "Concert #1",
        "description": "Yay, Concert #1!",
        "artwork": "https://example.com/photo1.png",
        "duration": 1000,
        "startDateTime": "2020-12-12T15:00:00Z",
        "artist": 1,
        "state": 0
    },
    {
        "id": 2,
        "displayname": "Concert #2",
        "description": "Yay, Concert #2!",
        "artwork": "https://example.com/photo2.png",
        "duration": 6000,
        "startDateTime": "2021-12-12T15:00:00Z",
        "artist": 1,
        "state": 1
    }
]
```