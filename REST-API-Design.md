# REST API Design

## Endpunkte

Die folgenden Endpunkte werden benötigt:
- Konzerte
  - Vorschläge für User lesen
  - Liste von allen lesen
  - Konzerte von bestimmten Künstler lesen
  - Erstellen & Updaten (Künstler)
- Künstler
  - Nach ID lesen
  - Nach Suchbegriff lesen
- Userdetails
  - Nach ID lesen
  - Updaten

## Properties

Die Entitäten haben folgende Properties:
- Konzert:
  - ID
  - Künstler ID
  - Bezeichnung
  - Beschreibung
  - Banner Foto (Link zu Blob storage)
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