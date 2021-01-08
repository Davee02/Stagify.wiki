# Tests

Tests werden alle automatisch ausgeführt, es sind also keine Tests manuell auszuführen.
Die Tests werden automatisch bei jedem Push in das Repo in der CI-Pipeline ausgeführt.

Die Tests können mit folgenden Commands lokal usgeführt werden:

**Backend**

```shell
python manage.py test
```

**Frontend**

```shell
npm test
```

## Performance Tests

Wir verzichten auf das Erstellen und Durchführen von Performance Tests, da wir dies als nicht sinnvoll erachten. Unser Backend dient vor allem als einfache CRUD-API. Das Testen der Performance dieser würde uns nichts bringen, da wir diese Operationen nicht wirkich schneller machen könnten.
Das Speichern und Laden von Blob Dateien und das Bereitstellen von Live-Streams wird durch Microsoft-Azure übernommen und über deren Performance haben wir keinen Einfluss.

## E2E Tests

Wir verzichten ausserdem auf das Erstellen von E2E Tests im Frontend. Das Erstellen dieser Art Tests ist recht aufwendig und hatte für uns nicht eine sehr hohe Priorität. Ausserdem hatten wir weder in der Berufsschule noch im Lehrbetrieb gelernt, wie man solche Tests erstellt. Das Erlernen einer weiteren neuen Technologie war uns zu aufwändig.
