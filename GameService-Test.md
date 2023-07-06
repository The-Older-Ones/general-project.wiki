# Dateidokumentation: `gameServices.test.js`

Diese Datei enthält Testfälle für die Funktionen des `GameServices`-Moduls, das für verschiedene Funktionen im Zusammenhang mit dem Spielverlauf verantwortlich ist. Die Tests sind mit dem Jest-Testframework implementiert.

## Abhängigkeiten
Die folgenden Abhängigkeiten werden für die Tests benötigt:
- `../game/GameServices`: Das `GameServices`-Modul wird benötigt, um die entsprechenden Funktionen zu testen.
- `../../database/TriviaQuestions/CategoryListModel`: Das `CategoryList`-Modell wird verwendet, um die Kategorieliste abzurufen.
- `../../database/TriviaQuestions/QuestionModel`: Das `Question`-Modell wird verwendet, um Fragen abzurufen.
- `config`: Das `config`-Modul wird verwendet, um Konfigurationswerte abzurufen.

## Mocks
Die folgenden Module werden gemockt, um die Funktionen unabhängig voneinander zu testen:
- `../../database/TriviaQuestions/CategoryListModel`: Die `find`-Funktion wird gemockt, um eine vordefinierte Kategorieliste zurückzugeben.
- `../../database/TriviaQuestions/QuestionModel`: Die `find`- und `aggregate`-Funktionen werden gemockt, um vordefinierte Fragen zurückzugeben.

## Testfall: `getCategoryList`
Dieser Testfall überprüft die Funktion `getCategoryList` des `GameServices`-Moduls.

### Vorbedingungen
- Eine Kategorieliste mit den Werten "Category 1" und "Category 2" wird zurückgegeben.

### Erwartetes Verhalten
- Die Funktion `getCategoryList` gibt die erwartete Kategorieliste zurück.
- Wenn das Abrufen der Kategorieliste fehlschlägt, wird eine Fehlermeldung mit dem Text "Failed to retrieve category list" erwartet.

## Testfall: `getRandomQuestion`
Dieser Testfall überprüft die Funktion `getRandomQuestion` des `GameServices`-Moduls.

### Vorbedingungen
- Eine Frage mit der Kategorie "Category 1" und der Schwierigkeit "100" wird zurückgegeben.

### Erwartetes Verhalten
- Die Funktion `getRandomQuestion` ruft die `Question.find`-Funktion mit den richtigen Parametern auf.
- Die Funktion `getRandomQuestion` gibt die erwartete Frage mit den korrekten Eigenschaften zurück.
- Wenn das Abrufen der Frage fehlschlägt, wird eine Fehlermeldung mit dem Text "An error occurred while retrieving the question. Failed to retrieve questions" erwartet.

## Testfall: `checkCategory`
Dieser Testfall überprüft die Funktion `checkCategory` des `GameServices`-Moduls.

### Vorbedingungen
- Es werden Kategorien angegeben, die nicht genügend Fragen für alle Schwierigkeiten haben.

### Erwartetes Verhalten
- Die Funktion `checkCategory` wirft eine Fehlermeldung mit dem Text "does not have enough questions for all difficulties".

## Testfall: `checkCategory` - Fehler beim Kategorie-Check
Dieser Testfall überprüft die Funktion `checkCategory` des `GameServices`-Moduls, wenn das Aggregieren der Fragen fehlschlägt.

### Vorbedingungen
- Das Aggregieren derFragen schlägt fehl und wirft einen Fehler.

### Erwartetes Verhalten
- Die Funktion `checkCategory` wirft eine Fehlermeldung mit dem Text "Failed to aggregate questions".