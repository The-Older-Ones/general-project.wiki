In den Tests sieht man sehr oft 'mock' oder 'jest.fn()'
Beim Testen können reale Abhängigkeiten wie Datenbanken oder externe APIs durch Mocks oder Simulatoren ersetzt werden. Jest bietet die Funktion jest.fn(), mit der Mock-Funktionen erstellt werden können, die das Verhalten einer realen Funktion nachahmen können.

Beispiel für die Verwendung von jest.fn():

const mockFunction = jest.fn();
mockFunction.mockReturnValue('Mocked Value');

expect(mockFunction()).toBe('Mocked Value');
expect(mockFunction).toHaveBeenCalledTimes(1);

Die Funktion jest.fn() erstellt eine Mock-Funktion, die das Verhalten der Originalfunktion nachahmen kann. Mit mockReturnValue() kann festgelegt werden, welchen Wert die Mock-Funktion zurückgeben soll. Mit toHaveBeenCalledTimes() kann überprüft werden, wie oft die Mock-Funktion aufgerufen wurde.

Für weitere Informationen zum Jest-Framework und zur Verwendung von Mocks kannst du die offizielle [Jest-Dokumentation](https://jestjs.io/) besuchen.