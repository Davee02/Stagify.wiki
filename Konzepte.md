# Konzepte

## Use-Case Diagramm

Um die verschiedenen Akteure und deren Ansprüche an die Software zu visualisieren, haben wir ein [Use-Case Diagramm](https://www.smartdraw.com/use-case-diagram/) erstellt.

![Use-Case Diagramm](https://user-images.githubusercontent.com/33126037/102699344-35a2c080-4244-11eb-8d22-d83123d7fc9f.png)

## Teilsysteme

Stagify besteht aus mehreren Teilsystemen.
Der reguläre User interagiert ausschliesslich über das Web-Frontend mit dem System. Das Frontend wiederum kommuniziert über eine REST-API mit dem Backend, das auf Microsoft Azure gehostet wird. Auch die Datenbank, die vom Backend für das Speichern und Abrufen benötigt wird, läuft auf Azure. Weiter verwenden wir noch weitere Azure-Services, um beispielsweise Bilder abzuspeichern oder um Videos zu streamen.
Der Stagify-Administrator hat direkten Zugriff auf das Backend. Er kann beispielsweise die Datenbank migrieren oder zusätzliche Umgebungsvariablen setzen.

Im folgenden Diagramm sind die verschiedenen Teilsysteme als individuelle Boxen dargestellt. Änderungen an unserer eigenen Applikation müssen gemacht werden, wenn sich die Datenbank oder einer der Azure Services ändert. Ausserdem muss das Frontend angepasst werden, wenn wir etwas an unserer Backend-API ändern.

![Diagramm mit Teilsystemen](https://user-images.githubusercontent.com/33126037/103178478-5fcb3280-4883-11eb-8e5b-595ecc9475ae.png)

**Hinweis**: Welche Azure Services genau verwendet werden wird im nächsten Abschnitt "Tools & Technologien" erläutert.

## Tools & Technologien

Wir haben uns schon während der konzeptionellen Arbeit, also noch vor dem Umsetzen, geeinigt, welche Technologien und Tools wir verwenden wollen.

**Technologien**:
- Backend:
  - [Python 3](https://www.python.org/) als Programmiersprache
  - [Django](https://www.djangoproject.com/) als Web Framework
  - [Postgres](https://www.postgresql.org/) als relationale Datenbank
- Frontend:
  - [TypeScript](https://www.typescriptlang.org/) als Programmiersprache
  - [Angular](https://angular.io/) als UI Framework

**Tools**:
- Developing & Debugging:
  - [Docker](https://www.docker.com/) und [Docker Compose](https://docs.docker.com/compose/) zum Postgres lokal laufen zu lassen
  - [Visual Studio Code](https://code.visualstudio.com/) als Code Editor / IDE
  - Diverse Visual Studio Code Extensions (diese werden beim Öffnen des Projekt-Ordners in VSCode als empfohlene Extensions angezeigt)
  - [Postman](https://www.postman.com/) um HTTP-REST Calls abzusetzen
- Hosting:
  - 2x [Azure App Service](https://azure.microsoft.com/en-us/services/app-service/) für Hosting von Frontend & Backend
  - [Azure PostgreSQL Database](https://azure.microsoft.com/en-us/services/postgresql/) für Datenbank
  - [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) für Speichern von Bilder
  - [Azure Media Services](https://azure.microsoft.com/en-us/services/media-services/) für Livestream-Funktionalität

## Mockups

Wir haben uns ausserdem Gedanken gemacht, welche Informationen der User im Frontend zu sehen bekommt und wie das grobe Layout aussehen soll. Um diese Punkte zu visualisieren, wurden Mockups erstellt. Diese sind im Repository im Ordner [files/mockups](../../blob/master/files/mockups/) zu finden.

### Home-Page

![Mockup von Home-Page](https://github.com/Davee02/Stagify/blob/master/files/mockups/Home.png)

### Konzert-Detail-Page

![Mockup von Konzert-Detail-Page](https://github.com/Davee02/Stagify/blob/master/files/mockups/ConcertDetails.png)

### Künstler-Detail-Page

![Mockup von Künstler-Detail-Page](https://github.com/Davee02/Stagify/blob/master/files/mockups/ArtistDetails.png)

## Daten-Validierungen

Damit keine ungültigen Daten gespeichert werden, müssen diese sowohl client- als auch serverseitig validiert werden. Die folgenden Sachen sollen validiert werden:

### User-Details

- **Username**: nicht leer (Zus. im Backend: kein anderer User mit selbem Username existiert)
- **Password**: nicht leer, mindestens 8 Zeichen
- **Email**: nicht leer, muss ein @ enthalten
- **Firstname**: nicht leer
- **Lastname**: nicht leer

### Konzerte

- Displayname: nicht leer
- Description: nicht leer
- Duration: integer, grösser als 0
- StartDateTime: datetime im format "yyyy-MM-ddTHH\\:mm\\:ss" (2008-09-22T13:57:31)

### Künstler

- Displayname: nicht leer
- Description: nicht leer