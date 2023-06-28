# Code-Dokumentation

# Beschreibung
Die vorliegenden Dokumentationen sind für die Backend Tests. Es werden verschiedene Funktionen bereitgestellt, um Benutzerdaten zu erstellen und zu authentifizieren. Der Code verwendet die Testbibliothek Jest und das Konzept des Mockings, um Integration ud Unit Tests für die Dateien zu schreiben.

## Jest
[Jest](https://jestjs.io/) ist ein leistungsfähiges JavaScript-Testframework, das einfach zu verwenden und zu konfigurieren ist. Es bietet Funktionen wie Testausführung, asynchrone Tests, Mocking und Assertions.
npm install jest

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

# GameServices.test.js

## Abhängigkeiten

- Das Modul `GameServices` hat die folgenden Abhängigkeiten:
  - `getCategoryList`, `getRandomQuestion`, `checkCategory` aus dem Modul `../game/GameServices`.
  - `CategoryList` aus dem Modul `../../database/TriviaQuestions/CategoryListModel`.
  - `Question` aus dem Modul `../../database/TriviaQuestions/QuestionModel`.
  - `config` aus dem Modul `config`.

## Testfälle

### Testfall: `getCategoryList`

Dieser Testfall überprüft das Verhalten der Funktion `getCategoryList`, die eine Liste der Kategorien für das Trivia-Spiel abruft.

1. Der erste Test, `should retrieve the category list`, stellt sicher, dass die Funktion `getCategoryList` die erwartete Kategorieliste zurückgibt.
   - Es ruft die Funktion `getCategoryList` auf und erwartet, dass der zurückgegebene Wert ein Array ist, das die Kategorien `['Category 1', 'Category 2']` enthält.
2. Der zweite Test, `should throw an error if category list retrieval fails`, überprüft, ob die Funktion `getCategoryList` eine Fehlermeldung wirft, wenn das Abrufen der Kategorieliste fehlschlägt.
   - Es simuliert, dass die Funktion `CategoryList.find` einen Fehler wirft.
   - Der Test erwartet, dass die Funktion `getCategoryList` eine Fehlermeldung wirft, die `'Failed to retrieve category list'` enthält.

### Testfall: `getRandomQuestion`

Dieser Testfall validiert das Verhalten der Funktion `getRandomQuestion`, die eine zufällige Frage basierend auf der angegebenen Kategorie und Schwierigkeit abruft.

1. Der erste Test, `should retrieve a random question based on category and difficulty`, überprüft, ob die Funktion `getRandomQuestion` ein Frageobjekt mit den erwarteten Eigenschaften zurückgibt.
   - Es ruft die Funktion `getRandomQuestion` mit den Parametern `'Category 1'` und `'100'` auf.
   - Der Test überprüft, ob die Funktion `Question.find` mit der richtigen Kategorie und Schwierigkeit aufgerufen wurde.
   - Er erwartet, dass das zurückgegebene `question`-Objekt die angegebenen Eigenschaften und Werte hat.
   - Es wird auch überprüft, ob das Array `question.allAnswers` drei Elemente enthält, einschließlich der richtigen Antwort.
2. Der zweite Test, `should throw an error if question retrieval fails`, testet, ob die Funktion `getRandomQuestion` eine Fehlermeldung wirft, wenn das Abrufen der Fragen fehlschlägt.
   - Es simuliert, dass die Funktion `Question.find` einen Fehler wirft.
   - Der Test erwartet, dass die Funktion `getRandomQuestion` eine Fehlermeldung wirft, die `'An error occurred while retrieving the question. Failed to retrieve questions'` enthält.

### Testfall: `checkCategory`

Dieser Testfall behandelt die Funktion `checkCategory`, die sicherstellt, dass jede Kategorie genügend Fragen für alle Schwierigkeitsgrade im Trivia-Spiel hat.

1. Der erste Test, `should throw an error if a category does not have enough questions for all difficulties`, überprüft, ob die Funktion `checkCategory` eine Fehlermeldung wirft, wenn eine Kategorie nicht genügend Fragen hat.
   - Es ruft die Funktion `checkCategory` mit einem Array von Kategorien auf: `['Category 1', 'Category 2', 'Category 3']`.
   - Der Test erwartet, dass die Funktion `checkCategory` eine Fehlermeldung wirft, die `'does not have enough questions for all difficulties'` enthält.
2. Der zweite Test, `should throw an error if category check fails`, überprüft, ob die Funktion `checkCategory` eine Fehlermeldung wirft, wenn die Überprüfung der Kategorie fehlschlägt.
   - Es simuliert, dass die Funktion `Question.aggregate` einen Fehler wirft.
   - Der Test ruft die Funktion `checkCategory` mit einem Array von Kategorien auf: `['Category 1', 'Category 2']`.
   - Es wird erwartet, dass die Funktion `checkCategory` eine Fehlermeldung wirft, die `'Failed to aggregate questions'` enthält.

Insgesamt stellen diese Testfälle das korrekte Verhalten des Moduls `GameServices` sicher, indem sie überprüfen, ob die Kategorieliste abgerufen wird, zufällige Fragen abgerufen werden und die Verfügbarkeit von Fragen für jede Kategorie und Schwierigkeit überprüft wird.



