# Dateidokumentation: `AuthenticationService.test.js`

Diese Datei enthält Testfälle für die Funktion `createToken` des `AuthenticationService`-Moduls. Die Funktion ist verantwortlich für die Erstellung eines JSON-Webtokens (JWT) basierend auf Benutzerinformationen.

## Abhängigkeiten
Die folgenden Abhängigkeiten werden für die Tests benötigt:
- `../user/UserService`: Das `UserService`-Modul wird für die Benutzerauthentifizierung benötigt.
- `jsonwebtoken`: Die `jsonwebtoken`-Bibliothek wird verwendet, um den JWT zu generieren.
- `config`: Das `config`-Modul wird verwendet, um Konfigurationswerte abzurufen.
- `dotenv`: Das `dotenv`-Modul wird verwendet, um Umgebungsvariablen zu laden.
- `mongodb-memory-server`: Die `MongoMemoryServer`-Klasse wird verwendet, um eine in-Memory-MongoDB-Datenbank für die Tests zu erstellen.
- `mongoose`: Die Mongoose-Bibliothek wird verwendet, um eine Verbindung zur Datenbank herzustellen und Operationen durchzuführen.

## Vor dem Testlauf
Vor dem Start der Tests werden einige Vorbereitungen getroffen:
- Eine instanziierte `MongoMemoryServer`-Klasse wird erstellt, um eine in-Memory-MongoDB-Datenbank bereitzustellen.
- Eine Verbindung zur in-Memory-Datenbank wird hergestellt.
- Der aktuelle Zustand der Umgebungsvariablen wird gespeichert.
- Der Wert der Umgebungsvariablen `TOKEN_KEY` wird auf '123456' gesetzt.

## Nach dem Testlauf
Nach Abschluss der Tests werden die folgenden Schritte durchgeführt:
- Alle Mock-Funktionen werden zurückgesetzt.
- Der ursprüngliche Zustand der Umgebungsvariablen wird wiederhergestellt.
- Die Verbindung zur Datenbank wird getrennt.
- Die in-Memory-Datenbank wird gestoppt.

## Testfall: `createToken` - Benutzerauthentifizierung erfolgreich
Dieser Testfall überprüft die Funktion `createToken` des `AuthenticationService`-Moduls, wenn die Benutzerauthentifizierung erfolgreich ist.

### Vorbedingungen
- Ein Benutzer wird angegeben, der sich erfolgreich authentifiziert.
- Die Funktion `userService.authenticate` wird aufgerufen und gibt den authentifizierten Benutzer zurück.

### Erwartetes Verhalten
- Die Funktion `userService.authenticate` wird mit den angegebenen Benutzerinformationen und einer Callback-Funktion aufgerufen.
- Die Funktion `createToken` gibt keinen Fehlerwert (`error` gleich `null`) und den generierten Tokenwert (`token`) zurück.

## Testfall: `createToken` - Benutzerauthentifizierung fehlgeschlagen
Dieser Testfall überprüft die Funktion `createToken` des `AuthenticationService`-Moduls, wenn die Benutzerauthentifizierung fehlschlägt.

### Vorbedingungen
- Ein Benutzer wird angegeben, für den die Authentifizierung fehlschlägt.
- Die Funktion `userService.authenticate` wird aufgerufen und gibt einen Fehlerwert zurück.

### Erwartetes Verhalten
- Die Funktion `userService.authenticate` wird mit den angegebenen Benutzerinformationen und einer Callback-Funktion aufgererufen.
- Die Funktion `createToken` gibt den Fehlerwert (`error`) und `null` für den Tokenwert (`token`) zurück.

## Testfall: `createToken` - Token-Erstellung für Benutzer protokollieren
Dieser Testfall überprüft, ob die Funktion `createToken` des `AuthenticationService`-Moduls die Erstellung eines Tokens für den Benutzer protokolliert.

### Vorbedingungen
- Ein Benutzer wird angegeben, der sich erfolgreich authentifiziert.
- Die Funktion `userService.authenticate` wird aufgerufen und gibt den authentifizierten Benutzer zurück.
- Die Funktion `config.get` wird aufgerufen und gibt den Ablaufzeitpunkt des Tokens (`expiresAt`) und den privaten Schlüssel (`privateKey`) zurück.

### Erwartetes Verhalten
- Die Funktion `userService.authenticate` wird mit den angegebenen Benutzerinformationen und einer Callback-Funktion aufgerufen.
- Die Funktion `config.get` wird mit den entsprechenden Schlüsseln aufgerufen, um die Konfigurationswerte abzurufen.
- Die Funktion `jsonwebtoken.sign` wird mit den erforderlichen Parametern aufgerufen, um den Token zu generieren.
- Die Funktion `createToken` gibt keinen Fehlerwert (`error` gleich `null`) und den generierten Tokenwert (`token`) zurück.

## Testfall: `createToken` - Benutzerauthentifizierung ohne Benutzer
Dieser Testfall überprüft die Funktion `createToken` des `AuthenticationService`-Moduls, wenn die Funktion `userService.authenticate` keinen Benutzer zurückgibt.

### Vorbedingungen
- Ein Benutzer wird angegeben, für den die Authentifizierung fehlschlägt.
- Die Funktion `userService.authenticate` wird aufgerufen und gibt `null` zurück.

### Erwartetes Verhalten
- Die Funktion `userService.authenticate` wird mit den angegebenen Benutzerinformationen und einer Callback-Funktion aufgerufen.
- Die Funktion `createToken` gibt keinen Fehlerwert (`error` gleich `null`) und `null` für den Tokenwert (`token`) zurück.

## Testfall: `createToken` - Benutzerauthentifizierung mit Fehler
Dieser Testfall überprüft die Funktion `createToken` des `AuthenticationService`-Moduls, wenn die Funktion `userService.authenticate` einen Fehler zurückgibt.

### Vorbedingungen
- Ein Benutzer wird angegeben, für den die Authentifizierung fehlschlägt.
- Die Funktion `userService.authenticate` wird aufgerufen und gibt einen Fehlerwert zurück.

### Erwartetes Verhalten
- Die Funktion `userService.authenticate` wird mit den angegebenen Benutzerinformationen und einer Callback-Funktion aufgerufen.
- Die Funktion `createToken` gibt den Fehlerwert (`error`) zurück und `null` für den Tokenwert (`token`).
