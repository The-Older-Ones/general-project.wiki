# Code-Dokumentation

# Beschreibung
Die vorliegenden Dokumentationen sind für die Backend Tests. Es werden verschiedene Funktionen bereitgestellt, um Benutzerdaten zu erstellen und zu authentifizieren. Der Code verwendet die Testbibliothek Jest und das Konzept des Mockings, um Integration Tests für die Dateien zu schreiben.

## Jest
[Jest](https://jestjs.io/) ist ein leistungsfähiges JavaScript-Testframework, das einfach zu verwenden und zu konfigurieren ist. Es bietet Funktionen wie Testausführung, asynchrone Tests, Mocking und Assertions.

## Mocking
Mocking ist ein Konzept in der Softwareentwicklung, bei dem ein Stück Code durch eine simuliertes oder nachgeahmtes Objekt ersetzt wird, um bestimmte Funktionalitäten oder Verhaltensweisen zu testen.

## `jest.fn()`
`jest.fn()` ist eine Funktion in Jest, die eine Mock-Funktion erstellt. Diese Mock-Funktion kann verwendet werden, um den tatsächlichen Code zu ersetzen und das Verhalten oder die Rückgabewerte zu steuern. Sie kann auch verwendet werden, um zu überprüfen, ob sie mit den erwarteten Parametern aufgerufen wurde.

# UserService
Die `UserService`-Klasse enthält verschiedene Funktionen, um Benutzeroperationen durchzuführen, wie das Erstellen eines Benutzers und die Authentifizierung.

## User
Die `User`-Klasse stellt das Datenmodell für Benutzer dar. Sie enthält Eigenschaften wie `userID`, `password`, `email`, `profilePicture`, `isVerified` und `isAdministrator`.

## createUser
Die Funktion `createUser` erstellt einen neuen Benutzer anhand der übergebenen Benutzerdaten. Es werden verschiedene Szenarien abgedeckt, wie das Fehlen erforderlicher Felder, Validierungsfehler, bereits vorhandene Benutzer mit der gleichen `userID` oder `email` sowie erfolgreiche Erstellung eines Benutzers.

### Testfall 1: should throw an error if required fields are missing
Dieser Test überprüft, ob ein Fehler geworfen wird, wenn erforderliche Felder für die Erstellung eines Benutzers fehlen.

### Testfall 2: should throw an error if User.create throws a validation error
Dieser Test überprüft, ob ein Fehler geworfen wird, wenn beim Erstellen eines Benutzers ein Validierungsfehler auftritt.

### Testfall 3: should throw an error if a user with the same userID or email already exists
Dieser Test überprüft, ob ein Fehler geworfen wird, wenn bereits ein Benutzer mit der gleichen `userID` oder `email` existiert.

### Testfall 4: should create a user and return a subset of user data
Dieser Test überprüft, ob ein Benutzer erfolgreich erstellt wird und nur eine Teilmenge der Benutzerdaten zurückgegeben wird.

## authenticate
Die Funktion `authenticate` authentifiziert einen Benutzer anhand der übergebenen Anmeldedaten. Es wird überprüft, ob der Benutzer existiert und ob das Passwort korrekt ist.

### Testfall 1: should call the callback with error if the user does not exist
Dieser Test überprüft, ob der Rückruf (callback) mit einem Fehler aufgerufen wird, wenn der Benutzer nicht existiert.

### Testfall 2: should call the callback with error if the password is incorrect
Dieser Test überprüft, ob der Rückruf (callback) mit einem Fehler aufgerufen wird, wenn das Passwort inkorrekt ist.

# AuthenticationService

Dieses Modul enthält Unit-Tests für die `createToken`-Funktion im Authentication Service. Diese Funktion wird verwendet, um einen JWT-Token zu generieren, wenn eine Benutzer-Authentifizierung erfolgreich ist.

## Abhängigkeiten

Das Modul verwendet die folgenden Abhängigkeiten:

- `userService` aus dem `UserService`-Modul zur Benutzer-Authentifizierung.
- `jwt` aus dem `jsonwebtoken`-Modul zur Generierung des JWT-Tokens.
- `config` aus dem `config`-Modul zur Konfiguration von Sitzungsdetails.
- `createToken` aus dem `AuthenticationService`-Modul, das getestet wird.

Die Abhängigkeiten werden mit `jest.mock` gemockt, um isolierte Unit-Tests durchführen zu können.

## Testfälle

### Testfall 1: Aufruf von `userService.authenticate` mit Inhalt

Dieser Test stellt sicher, dass die `userService.authenticate`-Funktion mit dem korrekten Inhalt aufgerufen wird.

### Testfall 2: Rückgabe des Tokens, wenn die Authentifizierung erfolgreich ist

Dieser Test stellt sicher, dass der Rückruf (`callback`) mit dem generierten Token aufgerufen wird, wenn die Authentifizierung erfolgreich ist. Dazu wird die `userService.authenticate`-Funktion gemockt, um einen erfolgreichen Authentifizierungsvorgang zu simulieren. Die `config.get`-Funktion wird ebenfalls gemockt, um die Konfigurationswerte bereitzustellen. Der generierte Token wird mithilfe von `jwt.sign` erstellt.

### Testfall 3: Rückgabe eines Fehlers bei fehlgeschlagener Authentifizierung

Dieser Test stellt sicher, dass der Rückruf (`callback`) mit einem Fehler aufgerufen wird, wenn die Authentifizierung fehlschlägt. Dazu wird die `userService.authenticate`-Funktion gemockt, um einen Fehler bei der Authentifizierung zu simulieren.

### Testfall 4: Protokollierung der Token-Erstellung für den Benutzer

Dieser Test stellt sicher, dass die Token-Erstellung für den Benutzer protokolliert wird. Die `userService.authenticate`-Funktion wird gemockt, um einen erfolgreichen Authentifizierungsvorgang zu simulieren. Die `config.get`-Funktion wird gemockt, um die Konfigurationswerte bereitzustellen. Der generierte Token wird mithilfe von `jwt.sign` erstellt.

### Testfall 5: Rückgabe eines Fehlers, wenn `userService.authenticate` keinen Benutzer zurückgibt

Dieser Test stellt sicher, dass der Rückruf (`callback`) mit einem Fehler aufgerufen wird, wenn `userService.authenticate` keinen Benutzer zurückgibt. Die `userService.authenticate`-Funktion wird gemockt, um einen erfolgreichen Authentifizierungsvorgang ohne Benutzer zurückzugeben.

### Testfall 6: Rückgabe eines Fehlers, wenn `userService.authenticate` einen Fehler zurückgibt

Dieser Test stellt sicher, dass der Rückruf (`callback`) mit einem Fehler aufgerufen wird, wenn `userService.authenticate` einen Fehler zurückgibt. Die `userService.authenticate`-Funktion wird gemockt, um einen Fehler bei der Authentifizierung zurückzugeben.



