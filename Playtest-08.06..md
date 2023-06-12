# Playtest Feedback

## Testplan
* Tester konnten, bis auf Lobby erstellen, problemlos dem Plan folgen

## Beobachtung während dem Playtest
* Tester konnten die selbe Frage mit der selben Punktauswahl wiederholt wählen
* Sowohl Host und auch Gast konnten Fragen auswählen
* Niemand liest das 'How To Play'
* Mathe Kategorie hatte nicht genug Fragen

## Survey
Von allen Testenden gab es 13 Feedbacks
* Benutzerfreundlichkeit und die Funktionen haben eine sehr gute Bewertung
* Tester fanden leicht durch die App durch
* Das Design hat von schlecht bis gut Bewertungen
* Die Ladezeiten haben eine gute Bewertung
* Du Funktion sich nach dem Registrieren nochmal anzumelden kam nicht gut an

### Das wünschen sich die Tester von der App
* Bereits absolvierte Fragen sollten markiert werden
* Die angeklickte Antwort sollte hervorgehoben sein
* Manche wünschen sich die Möglichkeit zum umentscheiden, zusätzlicher Button mit Antwort bestätigen zum offiziellen locken der Antwort
* Gast so locken, dass er erst in die Lobby kann nach dem Host mit einem 'Warte auf den Host'
* Scoreboard
* Nach der Registrierung sich nochmal anzumelden ist mühselig
* Gast soll auch Kategorien auswählen können
* einen Timer
* Sound und mehr Bilder

[Triviosa - Testablaufplan und Survey Fragen.pdf](https://github.com/The-Older-Ones/general-project/files/11712235/Triviosa.-.Testablaufplan.und.Survey.Fragen.pdf)

***
## Auswertung der Logs

### Alle Logs
![logError1](https://github.com/The-Older-Ones/general-project/assets/130102973/a3398f7f-d9aa-4591-a82c-bfd72c957f5c)
### Error Logs
![logError2](https://github.com/The-Older-Ones/general-project/assets/130102973/11e17180-39aa-497b-9fbc-6e0abf9739df)
### Debug Logs
![logError3](https://github.com/The-Older-Ones/general-project/assets/130102973/ac415b9a-0f5c-4d32-b6a0-9c5c99b387a1)
### Info Logs
![logError4](https://github.com/The-Older-Ones/general-project/assets/130102973/78f5b974-ff3c-49e4-8170-7e10121f6b70)

### Fehlerursachen und Lösungsansätze
---
*33x Error -> Already gave answer*

User haben oft versucht während des Spieles mehrmals zu antworten.

Maßnahme : Dem User ein optisches Feedback seiner Antwort geben und ggf. Antwortmöglichkeiten ausgrauen.

***
*13x Debug -> methode : createUser called*

*7x  Debug -> exit methode : createUser*

*6x Error -> validation error*

Aus diesen Daten können wir Schlussfolgern, dass die hälfte der User ein zu kurzes Passwort zum Registrieren gewählt hat.

Maßnahme : Bereits im Registrierungs Modal die mind. Passwortlänge anzeigen lassen, die gewählt werden muss und ggf. eine vorab Validierung.

***
*5x Error -> Lobby is not available*

User haben den Lobbycode falsch eingegeben. Gründe hierfür waren auch einmaliger verbindungsabbruch mit dem Router und vertippen der User.

Maßnahme : Lobbycode auch in der Lobby sichtbar machen um User zu ermöglichen, diesen jederzeit abrufbar zu haben.

***
*5x Error -> An error occurred while checking the category Mathematics does not have enough questions for all difficulties*

User wollte die Kategorie "Mathematics" wählen und bekam beim starten des Spieles keine Rückmeldung.

Maßnahme : Backend Fehler beim erstellen der Triviosa Fragen und beim nicht prüfen dieser beim Initialisieren. ggf. noch Feedback an den User bei auftretenden Fehlern.

***
*6x Info -> Authentication successful*

*7x Debug -> exit methode : createUser*

*9x Debug -> methode : authenticate called*

*2x Error -> Authentication failed*

*3x Error -> Error creating token*

Ca 12 Testern (+-) haben das Spiel getestet. Von den 6 Spielern, die die Rolle des Hostes hatten, hat eine Person 2 Accounts angelegt da diese die Zugangsdaten vergessen hat.

(1x Falscher Nutzername, 2x Falsches Passwort, Von 7 Accounts nur 6 Angemeldet)
