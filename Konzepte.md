# Konzepte

## Use-Case Diagramm

Um die verschiedenen Akteure und deren Ansprüche an die Software zu visualisieren, haben wir ein Use-Case Diagramm erstellt.

![Use-Case Diagramm](https://user-images.githubusercontent.com/33126037/102699344-35a2c080-4244-11eb-8d22-d83123d7fc9f.png)

## Teilsysteme

Stagify besteht aus mehreren Teilsystemen.
Der reguläre User interagiert ausschliesslich über das Web-Frontend mit dem System. Das Frontend wiederum kommuniziert über eine REST-API mit dem Backend, das auf Microsoft Azure gehostet wird. Auch die Datenbank, die vom Backend für das Speichern und Abrufen benötigt wird, läuft auf Azure. Weiter verwenden wir noch weitere Azure-Services, um beispielsweise Bilder abzuspeichern oder um Videos zu streamen.
Der Stagify-Administrator hat direkten Zugriff auf das Backend. Er kann beispielsweise die Datenbank migrieren oder zusätzliche Umgebungsvariablen setzen.

![Diagramm mit Teilsystemen](https://user-images.githubusercontent.com/33126037/103178478-5fcb3280-4883-11eb-8e5b-595ecc9475ae.png)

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
- Artist: integet, grösser als 0 (Zus. im Backend: artist mit dieser ID existiert) 
- State: 0 oder 1

### Künstler

- Displayname: nicht leer
- Description: nicht leer