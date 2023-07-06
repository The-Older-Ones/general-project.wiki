# Dateidokumentation: `gameController.test.js`

Diese Datei enthält Testfälle für den `GameController` des Spielmoduls. Der `GameController` ist für die Steuerung des Spielablaufs verantwortlich.

## Abhängigkeiten
Die folgenden Abhängigkeiten werden für die Tests benötigt:
- `../game/GameController`: Der `GameController` wird benötigt, um die entsprechenden Funktionen zu testen.
- `../../database/TriviaQuestions/CategoryListModel`: Das `CategoryList`-Modell wird verwendet, um die Kategorieliste abzurufen.
- `MongoMemoryServer`: Die `MongoMemoryServer`-Klasse wird verwendet, um eine in-Memory-MongoDB-Datenbank für die Tests zu erstellen.
- `mongoose`: Die Mongoose-Bibliothek wird verwendet, um eine Verbindung zur Datenbank herzustellen und Operationen durchzuführen.

## Vor dem Testlauf
Vor dem Start der Tests werden einige Vorbereitungen getroffen:
- Eine instanziierte `MongoMemoryServer`-Klasse wird erstellt, um eine in-Memory-MongoDB-Datenbank bereitzustellen.
- Eine Verbindung zur in-Memory-Datenbank wird hergestellt.
- Die Kategorieliste wird in der Datenbank erstellt.

## Nach dem Testlauf
Nach Abschluss der Tests werden die folgenden Schritte durchgeführt:
- Die Verbindung zur Datenbank wird getrennt.
- Die in-Memory-Datenbank wird gestoppt.

## Testfall: `createGame` - Keine Daten angegeben
Dieser Testfall überprüft die Funktion `createGame` des `GameController`-Moduls, wenn keine Daten angegeben werden.

### Vorbedingungen
- Es werden keine Daten angegeben.

### Erwartetes Verhalten
- Die Funktion `createGame` gibt einen Fehler mit der Nachricht "data is not set" und dem Typ "critical" zurück.

## Testfall: `createGame` - Kein Spielername angegeben
Dieser Testfall überprüft die Funktion `createGame` des `GameController`-Moduls, wenn kein Spielername angegeben wird.

### Vorbedingungen
- Es wird kein Spielername angegeben.

### Erwartetes Verhalten
- Die Funktion `createGame` gibt einen Fehler mit der Nachricht "data.playerName is not set" und dem Typ "critical" zurück.

## Testfall: `createGame` - Ungültiges Token
Dieser Testfall überprüft die Funktion `createGame` des `GameController`-Moduls, wenn ein ungültiges Token angegeben wird.

### Vorbedingungen
- Ein ungültiges Token wird angegeben.

### Erwartetes Verhalten
- Die Funktion `createGame` gibt einen Fehler mit der Nachricht "Token invalid" und dem Typ "warning" zurück.
- Die Funktion `createGame` gibt die erwarteten Daten für das Spiel zurück.

## Testfall: `joinLobby` - Keine Daten angegeben
Dieser Testfall überprüft die Funktion `joinLobby` des `GameController`-Moduls, wenn keine Daten angegeben werden.

### Vorbedingungen
- Es werden keine Daten angegeben.

### Erwartetes Verhalten
- Die Funktion `joinLobby` gibt einen Fehler mit der Nachricht "data is not set" und dem Typ "critical" zurück.

## Testfall: `joinLobby` - Keine Spiel-ID angegeben
Dieser Testfall überprüft die Funktion `joinLobby` des `GameController`-Moduls, wenn keine Spiel-ID angegeben wird.

### Vorbedingungen
- Es wird keine Spiel-ID angegeben.

### Erwartetes Verhalten
- Die Funktion `joinLobby` gibt einen Fehler mit der Nachricht "data.gameId is not set" und dem Typ "critical" zurück.

## Testfall: `joinLobby` - Kein Spielername angegeben
Dieser Testfall überprüft die Funktion `joinLobby` des `GameController`-Moduls, wenn kein Spielername angegeben wird.

### Vorbedingungen
- Es wird kein Spielername angegeben.

### Erwartetes Verhalten
- Die Funktion `joinLobby` gibt einen Fehler mit der Nachricht "data.playerName is not set" und dem Typ "critical" zurück.

## Testfall: `joinLobby` - Lobby nicht verfügbar
Dieser Testfall überprüft die Funktion `joinLobby` des `GameController`-Moduls, wenn die Lobby nicht verfügbar ist.

### Vorbedingungen
- Ein Spielername und eine ungültige Spiel-ID werden angegeben.

### Erwartetes Verhalten
- Die Funktion `joinLobby` gibt einen Fehler mit der Nachricht "Lobby is not available" und dem Typ "critical" zurück.

## Testfall: `joinLobby` - Lobby mit ungültigem Token
Dieser Testfall überprüft die Funktion `joinLobby` des `GameController`-Moduls, wenn eine Lobby mit einem ungültigen Token beigetreten wird.

### Vorbedingungen
- Eine gültige Lobby wird erstellt.
- Ein zweiter Spieler mit einem ungültigen Token tritt der Lobby bei.

### Erwartetes Verhalten
- Der Spieler tritt der Lobby bei und wird als Teilnehmer hinzugefügt.
- Die Funktion `joinLobby` gibt die erwarteten Daten für die beigetretene Lobby zurück.
- Die Funktion `joinLobby` sendet die erwartete Nachricht an alle Teilnehmer der Lobby.
