# Jokes HTTP Server Dokumentation

Dieser Server bietet Zugriff auf eine API mit der URL '/api/jokes', die auf der Konsole erzählte Witze ausgibt. Die Jokes sind auf Deutsch und sie richten sich an IT-Leute. Wenn Sie diese API aufrufen, gibt sie einen zufälligen Witz aus der internen Datenbank zurück.

## Installation und Ausführung

Stellen Sie sicher, dass Sie [Node.js](https://nodejs.org/en/download/) auf Ihrem Computer installiert haben. Dann können Sie die Datei `index.js` mit dem folgenden Kommando starten:

```bash
node index.js
```

Jetzt läuft der Server auf `http://localhost:3000`.

## API

Die API stellt eine einzige route zur Verfügung:

### `GET /api/jokes`

Diese Route gibt einen zufälligen Witz im JSON-Format zurück.

#### Anforderung

```
GET /api/jokes HTTP/1.1
Host: localhost:3000
```
#### Antwort

```json
{
 "joke": "Warum sind Programmierer so schlecht im Tennis? Weil sie immer \"null\" zurückgeben!"
}
```

## Fehlertoleranz

Wenn Sie eine nicht existierende Route anfragen, gibt Ihnen der Server die HTTP Statusantwort `404 Not Found` und als Inhalt den Text 'Not Found'. 

## Weitere Benutzerdefinierte Anpassungen 

Man kann weitere Witze hinzufügen, indem man der `jokes` Array weitere Einträge hinzufügt. Änderungen sind erst wirksam, wenn der Server neu gestartet wurde.
