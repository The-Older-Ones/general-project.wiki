# Dateidokumentation: `authenticationService.test.js`

Diese Datei enthält einen Integrationstest für die Funktion `createToken` des `AuthenticationService`-Moduls. Der Integrationstest überprüft das Zusammenspiel der Funktionen `authenticate` aus dem `UserService`-Modul und `createToken` aus dem `AuthenticationService`-Modul.

## Abhängigkeiten
Die folgenden Abhängigkeiten werden für den Integrationstest benötigt:
- `../authentication/AuthenticationService`: Das `AuthenticationService`-Modul wird benötigt, um die Funktion `createToken` zu testen.
- `../user/UserService`: Das `UserService`-Modul wird benötigt, um die Funktion `authenticate` aufzurufen und die Authentifizierung des Benutzers zu überprüfen.
- `../user/UserModel`: Das `User`-Modell wird benötigt, um einen Testbenutzer in der Datenbank zu erstellen.
- `mongoose`: Die Mongoose-Bibliothek wird verwendet, um eine Verbindung zur Datenbank herzustellen und Operationen durchzuführen.
- `MongoMemoryServer`: Die `MongoMemoryServer`-Klasse wird verwendet, um eine in-Memory-MongoDB-Datenbank für den Integrationstest zu erstellen.

## Vor dem Testlauf
Vor dem Start des Integrationstests werden einige Vorbereitungen getroffen:
- Eine instanziierte `MongoMemoryServer`-Klasse wird erstellt, um eine in-Memory-MongoDB-Datenbank bereitzustellen.
- Eine Verbindung zur in-Memory-Datenbank wird hergestellt.
- Ein Testbenutzer wird in der Datenbank erstellt.

## Nach dem Testlauf
Nach Abschluss des Integrationstests werden die folgenden Schritte durchgeführt:
- Die Verbindung zur Datenbank wird getrennt.
- Die in-Memory-Datenbank wird gestoppt.

## Testfall: `createToken` - Erfolgreiche Authentifizierung
Dieser Testfall überprüft die Funktion `createToken` des `AuthenticationService`-Moduls, wenn die Authentifizierung des Benutzers erfolgreich ist.

### Vorbedingungen
- Ein Testbenutzer wird in der Datenbank erstellt.
- Gültige Authentifizierungsdaten für den Testbenutzer werden angegeben.

### Erwartetes Verhalten
- Die Funktion `authenticate` aus dem `UserService`-Modul wird aufgerufen und gibt den authentifizierten Benutzer zurück.
- Die Funktion `createToken` gibt einen Token zurück.
- Der zurückgegebene Token entspricht den erwarteten Werten.

## Testfall: `createToken` - Fehlgeschlagene Authentifizierung
Dieser Testfall überprüft die Funktion `createToken` des `AuthenticationService`-Moduls, wenn die Authentifizierung des Benutzers fehlschlägt.

### Vorbedingungen
- Ungültige Authentifizierungsdaten werden angegeben.

### Erwartetes Verhalten
- Die Funktion `authenticate` aus dem `UserService`-Modul wird aufgerufen und gibt einen Fehler zurück.
- Die Funktion `createToken` gibt einen Fehler zurück und keinen Token.
