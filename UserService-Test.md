# Dateidokumentation: `userService.test.js`

Diese Datei enthält Testfälle für das `UserService`-Modul, das für Benutzer-bezogene Operationen verantwortlich ist. Die Tests sind mit dem Jest-Testframework implementiert. Das `UserService`-Modul interagiert mit dem `User`-Modell und verwendet die Mongoose-Bibliothek für Datenbankoperationen.

## Abhängigkeiten
Die folgenden Abhängigkeiten werden für die Tests benötigt:
- `../user/UserService`: Das `UserService`-Modul wird benötigt, um die entsprechenden Funktionen zu testen.
- `../user/UserModel`: Das `User`-Modell wird verwendet, um Mocks für Datenbankoperationen zu erstellen.
- `mongoose`: Die Mongoose-Bibliothek wird verwendet, um eine Verbindung zur Datenbank herzustellen und Operationen durchzuführen.
- `mongodb-memory-server`: Die `MongoMemoryServer`-Klasse wird verwendet, um eine in-Memory-Datenbank für die Tests zu erstellen.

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

## Testfall: `createUser`
Dieser Testfall überprüft die Funktion `createUser` des `UserService`-Moduls.

### Vorbedingungen
- Ein neuer Benutzer wird erstellt, der erforderliche Felder enthält.

### Erwartetes Verhalten
- Wenn erforderliche Felder fehlen, wird eine Fehlermeldung mit dem Text "Please fill all required fields" erwartet.
- Die Funktion `User.create` wird nicht aufgerufen.

## Testfall: `createUser` - Validierungsfehler
Dieser Testfall überprüft die Funktion `createUser` des `UserService`-Moduls, wenn bei der Erstellung des Benutzers ein Validierungsfehler auftritt.

### Vorbedingungen
- Ein neuer Benutzer wird erstellt, der erforderliche Felder enthält.
- Die Funktion `User.create` wird aufgerufen und wirft einen Validierungsfehler.

### Erwartetes Verhalten
- Eine Fehlermeldung mit dem Text "Validation error" wird erwartet.
- Die Funktion `User.create` wird mit den übergebenen Benutzerdaten aufgerufen.

## Testfall: `createUser` - Duplikate vorhanden
Dieser Testfall überprüft die Funktion `createUser` des `UserService`-Moduls, wenn bereits ein Benutzer mit der gleichen UserID oder E-Mail existiert.

### Vorbedingungen
- Ein neuer Benutzer wird erstellt, der erforderliche Felder enthält.
- Die Funktion `User.create` wird aufgerufen und wirft einen Fehler vom Typ `MongoError`.
- Die Funktion `User.findOne` wird aufgerufen und gibt ein leeres Ergebnis zurück.

### Erwartetes Verhalten
- Eine Fehlermeldung mit dem Text "User with the same UserID or Email already exists" wird erwartet.
- Die Funktion `User.create` wird mit den übergebenen Benutzerdaten aufgerufen.
- Die Funktion `User.findOne` wird mit einem Suchkriterium für die UserID aufgerufen.

## Testfall: `createUser` - Erfolgreiche Benutzererstellung
Dieser Testfall überprüft die Funktion `createUser` des `UserService`-Moduls, wenn die Benutzererstellung erfolgreich ist.

### Vorbedingungen
- Ein neuer Benutzer wird erstellt, der erforderliche Felder enthält.
- Die Funktion `User.create` wird aufgerufen und gibt den erstellten Benutzer zurück.
- Die Funktion `User.findOne` wird aufgerufen, gibt jedoch kein Ergebnis zurück.

### Erwartetes Verhalten
- Es wird erwartet, dass die Funktion `createUser` einen Teil der Benutzerdaten zurückgibt.
- Die Funktion `User.create` wird mit den übergebenen Benutzerdaten aufgerufen.
- Die Funktion `User.findOne` wird nicht aufgerufen.

## Testfall: `authenticate` - Benutzer existiert nicht
Dieser Testfall überprüft die Funktion `authenticate` des `UserService`-Moduls, wenn der angegebene Benutzer nicht existiert.

### Vorbedingungen
- Ein Login-Benutzer wird angegeben, der nicht existiert.
- Die Funktion `User.findOne` wird aufgerufen und gibt kein Ergebnis zurück.
- Eine Callback-Funktion wird definiert.

### Erwartetes Verhalten
- Die Funktion `User.findOne` wird mit einem Suchkriterium für die UserID aufgerufen.
- Die Callback-Funktion wird mit dem ersten Argument `true` (Fehler) und dem zweiten Argument `null` aufgerufen.

## Testfall: `authenticate` - Falsches Passwort
Dieser Testfall überprüft die Funktion `authenticate` des `UserService`-Moduls, wenn das angegebene Passwort falsch ist.

### Vorbedingungen
- Ein Login-Benutzer wird angegeben, der existiert.
- Die Funktion `User.findOne` wird aufgerufen und gibt den gefundenen Benutzer zurück.
- Die Funktion `comparePassword` des Benutzers wird aufgerufen und ruft die Callback-Funktion mit dem Wert `false` auf.
- Eine Callback-Funktion wird definiert.

### Erwartetes Verhalten
- Die Funktion `User.findOne` wird mit einem Suchkriterium für die UserID aufgerufen.
- Die Funktion `comparePassword` des Benutzers wird mit dem angegebenen Passwort und einer Callback-Funktion aufgerufen.
- Die Callback-Funktion wird mit dem ersten Argument `true` (Fehler) und dem zweiten Argument `null` aufgerufen.
