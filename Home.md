# index.js Anwendungsdokumentation

Dieses Dokument erklärt, wie Sie die `index.js`-Datei verwenden. Die Datei implementiert einen einfachen HTTP-Server, der auf GET-Anfragen auf `/api/jokes` reagiert, indem er einen zufälligen Witz aus der `jokes`-Liste auswählt und als JSON-Objekt zurückgibt.

## Anforderungen

Um die `index.js`-Datei ausführen zu können, benötigen Sie Node.js. Bitte installieren Sie Node.js, falls noch nicht geschehen, auf Ihrem Rechner.

## Ausführung

Um den Server zu starten, führen Sie den folgenden Befehl in Ihrem Terminal aus:

```bash
node ./index.js
```

Der Server beginnt zu laufen und lauscht auf Port 3000. Sie sollten eine Meldung sehen, die besagt: "Server läuft auf http://localhost:3000".

## Anwendung

Um einen Witz zu erhalten, senden Sie eine GET-Anfrage an die `/api/jokes`-Endpunkt. 

Mit Curl könnten Sie dies beispielsweise folgendermaßen machen:

```bash
curl http://localhost:3000/api/jokes
```

Die Serverantwort wird ein JSON-Objekt sein, das etwa so aussieht:

```json
{
 "joke": "Warum haben Elefanten keine Computer? Weil sie Angst vor der Maus haben!"
}
```

Für alle anderen Anforderungen oder URLs sendet der Server eine HTTP 404 'Not Found'-Antwort.
