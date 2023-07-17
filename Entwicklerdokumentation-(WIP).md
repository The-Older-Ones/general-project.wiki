# Inhaltsverzeichnis

1. [Einführung](#einführung)
   - Projektbeschreibung
   - Trivisoa-Spielkonzept
   - Tech Stack und verwendete Technologien

2. [Setup-Anleitung](#setup-anleitung)
   - Anforderungen an die Entwicklungsumgebung
   - Installation und Konfiguration der Entwicklungsumgebung
   - Herunterladen oder Klonen des Projektcodes

3. [Frontend-Dokumentation](#frontend-dokumentation)
   - Architekturübersicht des Frontend-Codes
   - Beschreibung der Ordnerstruktur und Hauptkomponenten
   - Verwendete Bibliotheken und Frameworks (React.js, Material UI, Redux Toolkit)
   - Datenflüsse und State-Management (falls relevant)
   - Dokumentation von benutzerdefinierten Hooks, Komponenten oder Dienstprogrammen
   - Anleitungen zum Entwickeln, Testen und Bereitstellen des Frontends

4. [Backend-Dokumentation](#backend-dokumentation)
   - Architekturübersicht des Backend-Codes
   - Beschreibung der Ordnerstruktur und Hauptkomponenten
   - Verwendete Bibliotheken und Frameworks (Node.js, Express.js, MongoDB)
   - Dokumentation der API-Endpunkte, ihrer Funktionen und erwarteten Parameter
   - Erläuterung der Datenbankmodelle und ihrer Beziehungen
   - Anleitungen zum Entwickeln, Testen und Bereitstellen des Backends
   

5. [Websockets (Socket.io)](#websockets-socketio)
   - Erklärung der Integration von Websockets mit Socket.io
   - Beschreibung der implementierten Ereignisse (Events) und ihrer Funktionalitäten
   - Anleitungen zur Verwendung von Websockets im Frontend und Backend
   - Fett Events
   - Hinweise zur Skalierung und Leistungsoptimierung bei der Verwendung von Websockets

6. [Fehlerbehandlung](#fehlerbehandlung)
   - Dokumentation bekannter Fehler oder Herausforderungen und ihre Lösungen
   - Vorschläge zur Fehlerbehebung und Problembehandlung

7. [Ressourcen und Referenzen](#ressourcen-und-referenzen)
   - Liste der verwendeten Ressourcen, Tools und Bibliotheken mit Links und Kurzbeschreibungen
   - Verweise auf externe Dokumentationen oder Tutorials, die bei der Entwicklung des Projekts hilfreich waren

8. [Beitragende und Kontaktdetails](#beitragende-und-kontaktdetails)
   - Informationen über das Entwicklerteam, ihre Rollen und Kontaktdetails
   - Anweisungen zur Zusammenarbeit oder zum Beitrag zum Projekt (falls relevant)


# 1. Einführung <a name="einführung"></a>

## Projektbeschreibung 

Die im Rahmen unserer Lehrveranstaltung "Projekt" erstellte Webanwendung Triviosa ist eine interaktive Anwendung, die es den Benutzern ermöglicht, ihr Wissen in verschiedenen Kategorien zu testen und gegeneinander anzutreten. Die Spieler können Fragen aus verschiedenen Schwierigkeitsgraden beantworten und Punkte sammeln, um ihre Platzierung auf der Bestenliste zu verbessern. Das Ziel des Projekts ist es, eine unterhaltsame und lehrreiche Erfahrung für Trivia-Enthusiasten zu bieten.

## Triviosa-Spielkonzept

Das Spiel folgt einem unterhaltsamen Format, das an Spiele wie Nerd Quiz oder Jeopardy erinnert. Den Spielern werden Fragen aus vorher ausgewählten Kategorien gestellt, und sie müssen aus einer Auswahl von Antwortmöglichkeiten die richtige auswählen. Je nach Schwierigkeitsgrad der Frage erhalten die Spieler Punkte für korrekte Antworten. 

## Tech Stack und verwendete Technologien

Das Triviosa-Spielprojekt basiert auf dem MERN-Stack (MongoDB, Express.js, React.js und Node.js), einer modernen Webentwicklungskombination, die eine effiziente Entwicklung und Skalierbarkeit ermöglicht. Hier sind die Hauptkomponenten des Tech Stacks und die verwendeten Technologien:

### Frontend:
- React.js: Eine leistungsstarke JavaScript-Bibliothek zur Entwicklung von Benutzeroberflächen.
- JavaScript: Die Programmiersprache für die Logik und Interaktionen im Frontend.
- Material UI: Ein UI-Komponenten-Framework, das eine schnelle Entwicklung von ansprechenden Benutzeroberflächen ermöglicht.
- Redux Toolkit: Ein Toolset für das State-Management in React-Anwendungen.

### Backend:
- MongoDB: Eine dokumentenorientierte NoSQL-Datenbank zur Speicherung von Spielinformationen und Benutzerdaten.
- Express.js: Ein schnelles und flexibles Node.js-Framework zur Entwicklung von Backend-Anwendungen.
- Node.js: Eine JavaScript-Laufzeitumgebung, die serverseitiges JavaScript ermöglicht.
- jest: Jest ist ein JavaScript-Testframework, das häufig für die Entwicklung von Unit-Tests und Integrationstests in JavaScript-Projekten verwendet wird.

### Websockets:
- Socket.io: Eine Bibliothek, die Echtzeitkommunikation über Websockets ermöglicht und für die Implementierung von Chat-Funktionen oder Live-Updates verwendet wird.

Die Verwendung des MERN-Stacks ermöglicht eine effiziente Entwicklung von skalierbaren und reaktionsfähigen Anwendungen mit einer klaren Trennung von Frontend und Backend.



# 2. Setup-Anleitung <a name="setup-anleitung"></a>

### Anforderungen an die Entwicklungsumgebung

Um das Triviosa-Spielprojekt zu entwickeln und auszuführen, sind folgende Komponenten und Technologien erforderlich:

- Node.js: Stellen Sie sicher, dass Node.js auf Ihrem System installiert ist. Für Entwicklungszwecke wird Version 16 verwendet

#TODO WEITERE SCHRITTE ZUR INSTALLATION VON MONGODB ERFORDERLICH
- MongoDB: Installieren Sie MongoDB auf Ihrem System, um die Datenbank für das Trivia-Spiel zu verwenden. Sie können MongoDB Community Edition von der offiziellen [MongoDB-Website](https://www.mongodb.com/) herunterladen und den Installationsanweisungen für Ihr Betriebssystem folgen.

Falls es zu Versionproblemen kommen sollte, schauen Sie sich bitte die Sektion "Benötigte Abhängigkeiten mit Versionsnummer" an.

### Installation und Konfiguration der Entwicklungsumgebung

Folgen Sie den unten aufgeführten Schritten, um die Entwicklungsumgebung für das Trivia-Spielprojekt einzurichten:

1. Klone oder lade das Projekt herunter:
   - Öffne ein Terminal oder eine Befehlszeile.
   - Navigiere zum Zielverzeichnis, in dem du das Projekt speichern möchtest.
   - Verwende den Befehl `git clone <Repository-URL>`, um das Projekt zu klonen.
    - Hier muss darauf geachtet werden, jeweils das Repository fürs Frontend ("frontend-project") und fürs Backend ("backend-projet") zu klonen.
   - Falls du das Projekt heruntergeladen hast, entpacke das heruntergeladene Archiv in das Zielverzeichnis.

2. Installiere Abhängigkeiten:
   - Navigiere im Terminal oder in der Befehlszeile jeweils zum Verzeichnis des Backends und des Frontends.
   - Führe den Befehl `npm install` aus, um die erforderlichen Abhängigkeiten für das Backend und das Frontend zu installieren.

3. Konfiguration der Umgebungsvariablen (DIESE SEKTION KANN VORERST ÜBERSPRUNGEN WERDERN):
   - Im Projektverzeichnis befindet sich eine `.env.example`-Datei.
   - Erstelle eine Kopie dieser Datei und benenne sie in `.env` um.
   - Passe die Werte in der `.env`-Datei an deine Entwicklungsumgebung an, z. B. die MongoDB-Verbindungsinformationen oder andere Konfigurationsoptionen.

4. Starte die Entwicklungsserver:
   - Öffne zwei separate Terminalfenster oder -registerkarten.
   - Navigiere in einem Terminalfenster zum `backend`-Verzeichnis und führe den Befehl `npm start` aus, um den Backend-Server zu starten.
   - Navigiere im anderen Terminalfenster zum `frontend`-Verzeichnis und führe den Befehl `npm start` aus, um den Frontend-Entwicklungsserver zu starten.

# 3. Frontend-Dokumentation <a name="frontend-dokumentation"></a>

### Architekturübersicht des Frontend-Codes

Das Frontend des Trivia-Spielprojekts basiert auf der React.js-Bibliothek und folgt einer komponentenbasierten Architektur. Hier ist eine Übersicht über die wichtigsten Ordner und Dateien in der Frontend-Codebasis:

- `src/components`: Dieser Ordner enthält wiederverwendbare Komponenten, die in verschiedenen Teilen der Anwendung verwendet werden können.
    - Jede Komponente ist wie folgt aufgebaut: `src/components/<pageComponent>/<componentFiles.js>`
    - Wenn es nötig ist weitere Unterordner in einer Komponente zu erstllen, geschieht das wie folgt: `src/components/<pageComponent>/<additionalComponent>/<componentFiles.js>`
    - Jeder Komonenten Ordner (`src/components/<pageComponent>`) repräsentiert eine Page.
- `src/store`: Enthält die Redux-Store-Konfiguration und -Definitionen für das State-Management.
    - `src/store/slices`: Enthält die jeweiligen Slices, die für das State-Management der einzelnen Komponenten erforderlich sind.
- `src/theme`: Dieser Ordner enthält die Konfiguration für MaterialUI.

### Beschreibung der Ordnerstruktur und der Hauptkomponenten

Die Ordnerstruktur des Frontend-Codes ist so organisiert, dass sie eine klare Trennung der Verantwortlichkeiten ermöglicht. Hier ist eine Beschreibung einiger Hauptordner und ihrer Funktionen:

- `components`: Enthält Unterordner welche nach Pages geordnet sind.
- `components/<pageComponent>`: Hier befinden sich die wiederverwendbaren Komponenten wie Cards, Modal etc. die die verschiedenen Ansichten der Anwendung repräsentieren.
- `store`: Enthält die Redux-Konfiguration, Actions, Reducers und Selektoren (in Form von Slices) für das State-Management in der Anwendung.

### Verwendete Bibliotheken und Frameworks

Das Frontend des Triviosa-Spielprojekts verwendet verschiedene Bibliotheken und Frameworks, um eine effiziente Entwicklung und ein ansprechendes Design zu ermöglichen. Hier sind einige der wichtigsten Bibliotheken und Frameworks:

- React.js: Eine JavaScript-Bibliothek zur Entwicklung von Benutzeroberflächen.
- Material UI: Ein UI-Komponenten-Framework, das vorgefertigte Komponenten und ein ansprechendes Design bietet.
- Redux Toolkit: Ein Toolset für das State-Management in React-Anwendungen, das Redux vereinfacht und effizientere Entwicklungspraktiken fördert.

### Datenflüsse und State-Management

Die Anwendung verwendet Redux Toolkit für das State-Management. Der zentrale Redux-Store enthält den globalen Anwendungsstatus, der von verschiedenen Komponenten gelesen und aktualisiert werden kann. Redux Actions werden verwendet, um Änderungen im Store auszulösen, während die Reducers die Aktionen behandeln und den aktualisierten Zustand zurückgeben. Selektoren werden verwendet, um bestimmte Teile des Zustands abzurufen und an die Komponenten weiterzugeben, die sie benötigen.

# 4. Backend-Dokumentation <a name="backend-dokumentation"></a>

### Architekturübersicht des Backend-Codes

Das Backend des Triviosa-Spielprojekts basiert auf dem Node.js-Framework und verwendet Express.js als Webframework. Hier ist eine Übersicht über die wichtigsten Ordner und Dateien in der Backend-Codebasis:
- `server.js`: Die Hauptdatei, die den Express-Server initialisiert und konfiguriert.
- `endpoints`: Dieser Ordner enthält die API-Endpunktdefinitionen und deren Routenbehandlung.
- `endpoints/game/GameController`: Enthält die Spiellogik der Anwendung.
- `database`: Dieser Ordner enthält die Datei zum Verbindungsaufbau, sowie Unterordner zum Initialisieren, der Datenbank.
- `logs`: Dieser Ordner enthält, falls in der config aktiviert, die Log-Files.

Zudem befinden sich unter dem `endpoints` Ordner, jeweils noch Unterordner, welche nach Entitäten aufgeteilt sind. In jedem Entitätsordner wie z.B. `user` befinden sich dann die Controller, Modelle und Routen zu dieser Entität.

### Beschreibung der Ordnerstruktur und der Hauptkomponenten

Die Ordnerstruktur des Backends ist so organisiert, dass eine klare Trennung der Verantwortlichkeiten ermöglicht wird. Hier ist eine Beschreibung einiger Hauptordner und ihrer Funktionen:

- `config`: Hier werden die Controller-Funktionen implementiert, die die Logik für die API-Endpunkte enthalten.
- `database`: Enthält die db.js für die Implementierung der MongoDB Datenbank.
- `database/TriviaQuestions`: Enthält die Modelle sowie die Initialisierungsdatei: "QuestionInit.js" der Triviosa Fragen.
- `database/TriviaQuestions/InitialQuestions`: Enthält Trivia Fragen im JSON Format in der Struktur des QuestionModel.js.
- `endpoints`: Dieser Ordner enthält die API-Endpunktdefinitionen und deren Routenbehandlung.
- `endpoints/authentication`: Dieser Ordner enthält die Controller und Routen für die Registrierung.
- `endpoints/game`: Dieser Ordner enthält die Connection sowie Controller und Service der Socket.io Verbindung.
- `endpoints/tests`: Dieser Ordner enthält die Tests für die Authentifizierung, Registrierung und Integrationstest.
- `endpoints/user`: Dieser Ordner enthält die Controller, Routen und Modelle für den User.
- `endpoints/utils`: Dieser Ordner enthält Hilfsfunktionen für die Registrierung.

### Verwendete Bibliotheken und Frameworks

Das Backend des Trivia-Spielprojekts verwendet verschiedene Bibliotheken und Frameworks, um die Entwicklung und den Datenbankzugriff zu erleichtern. Hier sind einige der wichtigsten Bibliotheken und Frameworks:

- Node.js: Eine JavaScript-Laufzeitumgebung, die serverseitiges JavaScript ermöglicht.
- Express.js: Ein schnelles und flexibles Webframework für Node.js, das den Aufbau von APIs und die Behandlung von Routen vereinfacht.
- Mongoose: Eine Node.js-Bibliothek, die das Arbeiten mit MongoDB vereinfacht und eine objektorientierte Modellierung von Daten ermöglicht.
- Socket.io: Ermöglicht die Echtzeitkommunikation zwischen Servern und Clients ermöglicht, indem sie eine bidirektionale, ereignisgesteuerte Kommunikation über WebSockets bereitstellt.

### Dokumentation der API-Endpunkte

- authentication
    - Funktion : Endpunkt um den Login zu realisieren und einen Token bei erfolgreicher Anmeldung zu erhalten.
    - Request Type : GET
    - Request Header: Authorization: `Basic ${Base64(${userID}:${password})}`
    - Response:
        - Code 200: Erfolgreiche Anmeldung mit Token im Header : `"Authorization", "Bearer ${token}"`
        - Code 400: Fehlgeschlagene Anmeldung mit Fehlermeldung im Body im JSON Format unter dem Feld : `Error`
        - Code 401: Fehlgeschlagene Anmeldung mit Fehlermeldung im Body im JSON Format unter dem Feld : `Error`
- user:
    - Funktion : Endpunkt zum Anlegen / Registrieren eines neuen Users.
    - Request Type : POST
    - Request Body : JSON.stringify(Authorization: `Basic ${Base64(${userID}:${password})}`)
    - Response:
        - Code 201: Erfolgreiche Registrierung mit Userdaten im Body : `{userID,email,profilePicture,isVerified,isAdministrator}`
        - Code 400: Fehlgeschlagene Registrierung mit Fehlermeldung im Body im JSON Format unter dem Feld : `Error`

- game:
 - Funktion : Siehe 5. Websockets & Beschreibung der backendseitigen Ereignisse (Events) und ihrer Funktionalitäten

### Erläuterung der Datenbankmodelle

- Category Model : Eine Liste die alle unterschiedlichen Kategorien der in der Datenbank gespeicherten Fragen enthält
 ``` 
({
    list: { type: Array, required: true },
},
    {
        timestamps: true,
    }
)
 ```
- Question Model : Momentanes Datenbankmodel der gespeicherten Fragen. Dieses ist noch nicht entgültig und wird im späteren Entwicklungsprozesses geändert.
 ```
({
    category: { type: String, required: true },
    type: { type: String, required: true },
    difficulty: { type: String, required: true },
    question: { type: String, required: true },
    correct_answer: { type: String, required: true },
    incorrect_answers: { type: Array, required: true },
},
{timestamps: true}
)
 ```
- User Model : Momentanes Datenbankmodel des gespeicherten Users. Zur Zeit befinden sich `email, profilePicture und isVerified in Entwicklung und werden im aktuellen Main Branch nicht genutzt`.
 ```
({
  userID: {
    type: String,
    unique: true,
    required: true,
    minlength: 4,
    validate: {
      validator: function (v) {
        return /^[a-zA-Z0-9_-]*$/.test(v);
      },
      message: 'UserID contains invalid characters',
    },
  },
  email: {
    type: String,
    // unique: true,
    //required: true,
    validate: {
      validator: function (v) {
        return /^([\w-\.]+@([\w-]+\.)+[\w-]{2,4})?$/.test(v);
      },
      message: 'Please enter a valid email address',
    },
  },
  password: {
    type: String,
    required: true,
    minlength: [8,'Password is shorter than the minimum allowed length (8).'],
    validate: {
      validator: function (v) {
        const passRegex = /^[\x00-\x7F]*$/;
        return passRegex.test(v);

      },
      message: 'Please enter a valid password'
    }
  },
  isAdministrator: {
    type: Boolean,
    default: false
  },
  profilePicture: {
    data: {
      type: Buffer,
      validate: [
        {
          validator: function (v) {
            return v.length <= 6000000;
          },
          message: 'Profile picture is more than 6 MB',
        },
      ],
    },
    contentType: {
      type: String,
      validate: [
        {
          validator: function (v) {
            return /^image\/(png|jpeg|gif)$/.test(v);
          },
          message: 'Please upload a valid image file (png, jpeg or gif)',
        },
      ],
    },
  },
  isVerified: {
    type: Boolean,
    default: false
  }
}, { timestamps: true })
 ```

# TODO
Beschreibe die Datenbankmodelle, die in der Anwendung verwendet werden, und erkläre ihre Struktur, Felder und Beziehungen. Verwende Diagramme oder Beispiele, um die Datenbankstruktur und ihre Zusammenhänge zu verdeutlichen.

### Dokumentation der Tests

Die Unit- und Integrationstests werden mit dem Jest-Framework durchgeführt. Jest ist ein weit verbreitetes JavaScript-Testframework, das Entwicklern dabei hilft, automatisierte Tests für ihre Anwendungen zu schreiben und auszuführen.

Installation von Jest
1. Navigiere im Terminal zum Backend-Verzeichnis deines Projekts.
2. Führe den Befehl `npm install jest` aus, um das Jest-Framework zu installieren.

Ausführung von Tests
Um die Tests auszuführen, verwende den Befehl `npm test` im Terminal. Jest sucht automatisch nach allen Dateien mit der Endung `.test.js` und führt diese aus.
- Beispiel: `npm test`
Du kannst auch spezifische Testdateien ausführen, indem du den Dateinamen angibst:
- Beispiel: `npm test UserService.test.js`

Überprüfen der Code-Coverage
Die Code-Coverage gibt an, wie viel Prozent des Codes von den Tests abgedeckt wird. Du kannst die Code-Coverage mit Jest überprüfen, indem du den Befehl `npm test -- --coverage` ausführst.
- Beispiel: `npm test -- --coverage`

Dieser Befehl führt die Tests aus und zeigt die Code-Coverage in der Konsole an. Es werden detaillierte Informationen über den abgedeckten Code, nicht abgedeckten Code und Code, der überhaupt nicht getestet wurde, angezeigt.

# 5. Websockets (Socket.io) <a name="websockets"></a>

### Erklärung der Integration von Websockets mit Socket.io

Socket.io ist eine Bibliothek, die Echtzeitkommunikation über Websockets ermöglicht. Es bietet eine einfache Möglichkeit, bidirektionale Verbindungen zwischen Client und Server herzustellen. Die Integration von Socket.io in das Triviosa-Spielprojekt ermöglicht eine Echtzeitkommunikation für Funktionen wie Live-Updates, Benachrichtigungen oder Chat-Funktionen.

### Beschreibung der backendseitigen Ereignisse (Events) und ihrer Funktionalitäten
* `connected`: Wenn die Verbindung von einem Client mit einem Server erfolgreich hergestellt wurde, wird die message 'Connected successfully' an den Client weitergegeben. Dieses Ereignis findet nach dem Frontend 'commit' Ereignis statt.
* `gameCreated`: Dieses Ereignis wird nach dem 'createGame' Ereignis aus dem Frontend ausgelöst. Alle Zuhörer erhalten folgende Informationen: 'gameId' mit dem Lobbycode, 'socketId' mit der Id des spielers der das Spiel erstellt hat, 'hostName' der Name des Hosts und 'settings' der die Liste der Kategorien, Spieleranzahl und die Rundenanzahl enthält. Dieses Ereignis findet nach dem Frontend 'createGame' Ereignis statt.
* `error`: Dieses Ereignis wird nach einem Fehler ausgelöst. Es gibt den 'warning'-Error, der nur eine Warnung mit ienem Fehler anzeigt und den 'critical'-Error, der die App zum stoppen bringt.
* `playerLeft`: Dieses Ereignis wird einen Broadcast an alle Spieler mit der 'playerId' des verlassenen Spielers. Das startet nach dem Frontend 'disconnect' Ereignis.
* `joinedLobby`: Dieses Ereignis wird nach 'joinLobby' aus dem Frontend aufgerufen. Es übermittelt die 'GameId' des Spielers der beigetreten ist. die 'socketId', und die 'settings'. Dieses Event startet nach dem Frontend 'joinLobby' Ereignis.
* `playerJoined`: Dieses Ereignis schickt als Broadcast die 'playerId' des beigetretenen Spielers an alle Spieler in der Lobby. Nach dem 'joinedLobby' Ereignis startet dieser.
* `updatedHost`: Dieses Ereignis wird bis auf den auslösenden Spieler allen gesendet. Es wird ein neuer Host erstellt. Nach dem Frontend 'updatehost' Ereignis startet dieses Event.
* `updatedRounds`: Dieses Ereignis startet nach dem Frontend 'setRounds' Ereignis. Es wird an alle Spieler die Rundenanzahl per Broadcast übermittelt.
* `updatedPlayerNumber`: Dieses Ereignis startet nach dem Frontend 'setPlayerNumber' Event. Per Braodcast wird hier die Spieleranzahl weitergegeben.
* `updatedExtension`: Dieses Ereignis findet nach dem Frontend 'setExtension' statt. Es sendet per Broadcast einen Boolean Wert, ob es eine extended Round geben soll bei einem Unendschieden.
* `startedGame`: Dieses Ereignis passiert nach dem 'startGame' Event. Es übermittelt die Liste mit den ausgewählten Kategorien.
* `givenQuestion`: Dieses Ereignis startet nach dem Frontend 'giveQuestion' Ereignis. Dieses Event gibt per Broadcast allen Spielern  die ausgewählte Frage mit dem Schwirigkeitsgrad, der Kategorie, und die Antworten in einer random Reihenfolge.
* `playerAnswered`: Dieses Ereignis startet nach dem Frontend 'setAnswer' Event. Über einen Broadcast wird die PlayerId weitergegeben.
* `resetLobby`: Dieses Ereignis resettet das Spiel wenn es zuende ist oder wenn sich nur noch ein Spieler in der Lobby befindet.
* `gameFinished`: Dieses Ereignis wird ausgelöst wenn das Spiel zu Ende ist. Jedem Spieler wird ein Array mit den Punkten jedes spielers angezeigt.
* `gameExtended`: dieses Ereignis tritt ein, wenn der 1. Platz ein gleichstand ist. Per Default wird dann eine Runde mehr gespielt.
* `roundFinished`: Dieses Ereignis zeigt nach jeder Runde die korrekt Antwort der Frage an, wie viele Runden übrig sind und die aktualisierte Bestenliste mit den Punkten.
* `synchronizedLobby`: Diese Ereignis wird ausgelöst, um allen Spielern die selbe Lobby anzuzeigen. Das heißt die selben Kategorien bei der Punkteauswahl und auch die selbe Frage mit den Antwortmöglichkeiten.

### TODO: Beschreibung der implementierten Ereignisse (Events) und ihrer Funktionalitäten

Im Trivia-Spielprojekt werden verschiedene Ereignisse (Events) über Websockets mit Socket.io implementiert. Hier sind einige Beispiele für implementierte Ereignisse und ihre Funktionalitäten:

- `connect`: Dieses Ereignis wird ausgelöst, wenn ein Client sich mit dem Server verbinden möchte.
- `joinGame`: Dieses Ereignis wird ausgelöst, wenn ein Benutzer einem Spiel beitreten möchte. Es ermöglicht die Verbindung des Benutzers mit dem Spielraum und die Zuweisung einer eindeutigen Spiel- oder Benutzer-ID.
- `startGame`: Dieses Ereignis wird ausgelöst, um das Spiel zu starten, nachdem alle Spieler bereit sind. Es sendet das Spielstartsignal an alle verbundenen Spieler.
- `submitAnswer`: Dieses Ereignis wird ausgelöst, wenn ein Spieler seine Antwort auf eine gestellte Frage einreicht. Es übermittelt die Antwort an den Server zur Auswertung.
- `updateScore`: Dieses Ereignis wird ausgelöst, um die Punktzahl eines Spielers zu aktualisieren und an alle verbundenen Spieler zu übertragen.
- `endGame`: Dieses Ereignis wird ausgelöst, um das Spiel zu beenden und die Ergebnisse anzuzeigen.
Diese sind nur einige Beispiele für Ereignisse, die in der Anwendung implementiert werden können. Passe sie entsprechend deinen Anforderungen an.

### Anleitungen zur Verwendung von Websockets im Frontend und Backend

Hier sind Anleitungen zur Verwendung von Websockets mit Socket.io im Frontend und Backend:

**Frontend:**

- Importiere die Socket.io-Clientbibliothek im Frontend-Projekt.
- Verbinde dich mit dem Socket.io-Server, indem du die URL und Port des Servers verwendest.
- Registriere Ereignishandler für empfangene Ereignisse vom Server.
- Sende Ereignisse an den Server, um Aktionen auszulösen.

**Backend:**

- Installiere die Socket.io-Serverbibliothek im Backend-Projekt.
- Initialisiere den Socket.io-Server und binde ihn an den Express.js-Server.
- Registriere Ereignishandler für empfangene Ereignisse von den verbundenen Clients.
- Sende Ereignisse an spezifische Clients oder an alle verbundenen Clients.

Passe diese Anleitungen entsprechend deinem Projekt an und implementiere die erforderlichen Ereignisse und deren Logik.

### Hinweise zur Skalierung und Leistungsoptimierung bei der Verwendung von Websockets

Bei der Verwendung von Websockets und Socket.io ist es wichtig, die Skalierung und Leistung der Anwendung zu berücksichtigen. Hier sind einige Hinweise zur Skalierung und Leistungsoptimierung:

- Implementiere Caching-Strategien, um häufig verwendete Daten zu puffern und die Anzahl der Datenbankzugriffe zu reduzieren.
- Verwende asynchrone Operationen und optimiere Datenbankabfragen, um die Antwortzeit zu verbessern.
- Implementiere eine horizontale Skalierung, indem du mehrere Instanzen des Servers bereitstellst und Load Balancing einsetzt.
- Überwache und analysiere die Leistung der Websocket-Verbindungen, um Engpässe oder Probleme frühzeitig zu erkennen und zu beheben.

Berücksichtige diese Hinweise bei der Entwicklung und Skalierung deiner Anwendung, um eine optimale Leistung und Stabilität zu gewährleisten.


# 6. Fehlerbehandlung <a name="fehlerbehandlung"></a>

### Bekannte Fehler oder Herausforderungen und ihre Lösungen

Im Verlauf der Entwicklung und des Betriebs des Triviosa-Spielprojekts können verschiedene Fehler oder Herausforderungen auftreten. Hier sind einige bekannte Probleme und mögliche Lösungen:

- Verbindungsfehler zu MongoDB: Wenn die Verbindung zur MongoDB-Datenbank fehlschlägt, überprüfe die Konfiguration und stelle sicher, dass die richtigen Verbindungsdaten verwendet werden. Prüfe auch, ob die MongoDB-Instanz korrekt gestartet ist.
- Unerwartete Fehlermeldungen im Frontend: Wenn unerwartete Fehlermeldungen im Frontend angezeigt werden, überprüfe die Netzwerkkommunikation zwischen Frontend und Backend. Überprüfe auch die Konsolenlogs im Backend, um mögliche Fehler oder Warnungen zu identifizieren.
- Probleme mit WebSocket-Verbindungen: Wenn es Probleme mit WebSocket-Verbindungen gibt, überprüfe die Konfiguration von Socket.io und stelle sicher, dass sowohl Frontend- als auch Backend-Seite korrekt konfiguriert sind. Überprüfe auch, ob Firewalls oder andere Netzwerkeinstellungen die WebSocket-Kommunikation blockieren.

### Vorschläge zur Fehlerbehebung und Problembehandlung

Bei der Fehlerbehebung und Problembehandlung im Triviosa-Spielprojekt können die folgenden Ansätze hilfreich sein:

- Gründliches Testen: Implementiere umfassende Tests, sowohl im Frontend als auch im Backend, um mögliche Fehlerquellen frühzeitig zu identifizieren. Nutze Testframeworks und automatisierte Testtools, um die Stabilität und Funktionalität der Anwendung sicherzustellen.
- Logging und Fehlerprotokollierung: Implementiere eine gründliche Protokollierung in der Anwendung, um Fehler und unerwartete Ereignisse zu erfassen. Verwende Log-Dateien, um Fehler zu analysieren und Informationen zur Fehlerbehebung zu erhalten.
- Überwachung und Alarmierung: Implementiere Überwachungslösungen, um die Leistung und den Zustand der Anwendung in Echtzeit zu überwachen. Setze Alarme, um auf kritische Fehler oder Performance-Probleme aufmerksam gemacht zu werden.
- Error Handling und Ausnahmefälle: Implementiere robustes Error Handling und sorge dafür, dass unerwartete Ausnahmefälle behandelt werden. Verwende Try-Catch-Blöcke, um Fehler abzufangen und angemessene Fehlermeldungen zu generieren.
- Dokumentation und Wissensbasis: Halte eine umfassende Dokumentation bekannter Fehler, Herausforderungen und ihrer Lösungen bereit. Teile das Wissen im Entwicklungsteam und sorge dafür, dass alle Mitglieder über bewährte Fehlerbehebungsstrategien informiert sind.

Beachte diese Vorschläge zur Fehlerbehebung und Problembehandlung, um mögliche Probleme frühzeitig zu erkennen und zu lösen. Halte die Dokumentation stets auf dem neuesten Stand und aktualisiere sie regelmäßig, um neue Fehler oder Herausforderungen zu erfassen.

# 7. Ressourcen und Referenzen <a name="ressourcen-und-referenzen"></a>

Im Folgenden findest du eine Liste von Ressourcen, Tools, Bibliotheken und externen Dokumentationen, die bei der Entwicklung des Trivia-Spielprojekts hilfreich sein können:

- Node.js: Eine JavaScript-Laufzeitumgebung für serverseitiges JavaScript. Offizielle Website: [https://nodejs.org/](https://nodejs.org/)
- Express.js: Ein schnelles und flexibles Webframework für Node.js. Offizielle Website: [https://expressjs.com/](https://expressjs.com/)
- MongoDB: Eine dokumentenorientierte NoSQL-Datenbank. Offizielle Website: [https://www.mongodb.com/](https://www.mongodb.com/)
- React.js: Eine JavaScript-Bibliothek zur Entwicklung von Benutzeroberflächen. Offizielle Website: [https://reactjs.org/](https://reactjs.org/)
- Material UI: Ein UI-Komponenten-Framework für React, das vorgefertigte Komponenten und ein ansprechendes Design bietet. Offizielle Website: [https://material-ui.com/](https://material-ui.com/)
- Redux Toolkit: Ein Toolset für das State-Management in React-Anwendungen. Offizielle Dokumentation: [https://redux-toolkit.js.org/](https://redux-toolkit.js.org/)
- Socket.io: Eine Bibliothek für Echtzeitkommunikation über Websockets. Offizielle Website: [https://socket.io/](https://socket.io/)
- MongoDB Dokumentation: Offizielle Dokumentation für MongoDB, die umfassende Informationen zur Verwendung und Konfiguration bietet. Dokumentation: [https://docs.mongodb.com/](https://docs.mongodb.com/)
- Express.js Dokumentation: Offizielle Dokumentation für das Express.js-Framework mit Informationen zur Verwendung, Routing, Middleware usw. Dokumentation: [https://expressjs.com/en/4x/api.html](https://expressjs.com/en/4x/api.html)
- React.js Dokumentation: Offizielle Dokumentation für React.js mit umfassenden Informationen zu Komponenten, Hooks, Routing usw. Dokumentation: [https://reactjs.org/docs](https://reactjs.org/docs)
- Socket.io Dokumentation: Offizielle Dokumentation für Socket.io mit Anleitungen zur Verwendung von Websockets und Implementierung von Ereignissen. Dokumentation: [https://socket.io/docs](https://socket.io/docs)

Diese Ressourcen bieten umfangreiche Informationen, Tutorials und Beispiele für die Verwendung der genannten Tools, Bibliotheken und Technologien. Sie können als Nachschlagewerk und Leitfaden dienen, um Fragen zu beantworten und Herausforderungen während der Entwicklung zu überwinden.

Es ist wichtig, die Dokumentation der verwendeten Tools und Bibliotheken zu lesen und auf dem neuesten Stand zu halten, da diese kontinuierlich aktualisiert werden und neue Funktionen oder Verbesserungen enthalten können.

