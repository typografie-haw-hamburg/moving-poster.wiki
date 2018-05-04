##### Inhalt
[Kommentare](#kommentare)<br>
[Variablen](#variablen)<br>
[Rechnen](#rechnen)<br>
[for-loop](#for-loop)<br>
[if-else](#if-else)<br>
[Arrays](#arrays)<br>
[Eingabe / Ausgabe](#eingabe--ausgabe)

<br>

#### Kommentare
Kommentare werden bei der Scriptausführung ignoriert und dienen dazu den eigenen Code zu kommentieren.

```js
// Kommentare werden mit zwei Schrägstrichen eingeleitet
```

<br>

#### Variablen
In Variablen kann man Werte oder Objekte speichern, um später noch einmal darauf zurückgreifen zu können. Die gespeicherten Werte können jederzeit geändert werden.

```js
// Variablen festlegen
var myNumber = 7;
var myString = "Hallo";
var myColor = color(255, 0, 0);
```

```js
// Variablen ändern
var myNumber = 7;
myNumber++;                      // --> 8
myNumber += 4;                   // --> 12
myNumber = myNumber / 2;         // --> 6
myNumber = 27;                   // --> 27

var myString = "Hallo";
myString = myString + " Welt!";  // --> "Hallo Welt!"
```

<br>

#### Rechnen
Mit den Symbolen `+`, `-`, `*` und `/` kann gerechnet werden. Es gilt Punkt- vor Strichrechnung.
```js
// Grundrechenarten
var sum = 4 + 8;                 // --> 12
var difference = 4 - 8;          // --> -4
var product = 4 * 8;             // --> 32
var quotient = 4 / 8;            // --> 0.5
```

```js
// Punkt- vor Strichrechnung
var number1 = 1 + 2 * 5;         // --> 11
var number2 = (1 + 2) * 5;       // --> 15
```

<br>

#### for-loop
Ein for-loop ist eine Schleife, mit der man eine Befehlfolge mehrere Male ausführen kann. Eine Zählvariable (meist `i`), enthält die Nummer des aktuellen Durchlaufs.

```js
// for-loop, zählt von 0 bis 9 hoch
for(var i = 0; i < 10; i++) {
  print(i);                  // --> 0, 1, 2 ...
}
```

Die Syntax `for(var i = 0; i < 10; i++)` schlüsselt sich folgendermaßen auf:
* `var i = 0` Die Schleife zählt ab `0`.
* `i < 10` Die Schleife zählt weiter so lange `i` kleiner als `10` ist (und damit in der Regel 10 Schritte lang).
* `i++` Mit jedem Schleifenablauf wird `i` um `1` erhöht.

```js
// for-loop, gibt alle Strings einen Arrays aus
var names = ["Max", "Erika", "Jean", "John"];
for(var i = 0; i < names.length; i++) {
  print(names[i]);           // --> "Max", "Erika" ...
}
```

<br>

#### if-else
Mit den Anweisungen `if` und `else` lässt sich der eigentlich lineare Programmablauf verzweigen. Die Befehlsfolge im `if`-Statement wird nur ausgeführt, wenn die Bedingung in den runden Klammern zutrifft. Andernfalls wird die Befehlsfolge im (optionalen) `else`-Statement ausgeführt.

```js
// if-else Anweisung, die überprüft, ob i kleiner als drei ist oder nicht
if(x < 3) {
  print("x ist kleiner als 3");
} else {
  print("x ist nicht kleiner als 3");
}
```

<br>

#### Arrays
Wenn eine ganze Liste von Daten abgespeichert werden muss, verwendet man einen Array. Der Array enthält alle Werte, kann erweitert oder gekürzt werden und kann in einer Schleife durchlaufen werden. Der Zugriff folgt über Index-Nummern. Ein Array beginnt immer mit dem Index `0`.

```js
// Erstellen eines Arrays mit drei Namen
var names = ["Max", "Erika", "Jean"];

// Gesamten Array ausgeben
print(names);

// Zweites (!) Array-Element ausgeben
print(names[1]);                 // --> Erika

// Länge eines Arrays ausgeben
print(names.length);             // --> 3

// Letztes Element eines Arrays ausgeben
print(names[names.length - 1]);  // --> "Jean"
```

```js
var names = ["Max", "Erika", "Jean"];

// Hinzufügen eines weiteren Namens ans Ende
names.push("John");
print(names);                // --> Max,Erika,Jean,John

// Entfernen eines Elements von Index 2 des Arrays
names.splice(2, 1);
print(names);                // --> Max,Erika,John
```

```js
// Array mit einem for-loop durchlaufen
var names = ["Max", "Erika", "Jean"];
for(var i = 0; i < names.length; i++) {
  print(names[i]);           // --> "Max", "Erika" ...
}
```

<br>

#### Objects
Objects sind Variablen, die mehrere Werte abspeichern können. Die Werte werden in sogenannten "Properties" gespeichert, also Eigenschaften, die einen Namen haben, den man – wie einen Variablennamen – selbst festlegen kann. Diese Properties können alle möglichen Datentypen enthalten, wie Zahlen, Strings, Arrays und zum Beispiel andere Objects. Properties können nachträglich hinzugefügt werden und ihre Werte lassen sich auslesen und verändern.

```js
// Object mit drei verschiedenen Properties anlegen
var person = {
  name: "Erika",
  age: 43,
  favoriteColor: color(255, 255, 0)
}

// Property-Werte auslesen
print(person.name);          // --> "Erika"
print(person.age);           // --> 43

// Property nachträglich hinzufügen
person.lastName = "Mustermann";

// Properties in der Konsole ausgeben
print(person.name, person.lastName); // --> Erika Mustermann
```

Da Objects wiederum andere Objects enthalten können, kann die Struktur eines Objects verschachtelt sein. Um Werte von verschachtelten Properties abzurufen, kann man die einzelnen Properties verknüpfen.

```js
// Object mit drei verschiedenen Properties anlegen
var person = {
  name: "Erika",
  age: 43,
  spouse: {
    name: "Max",
    age: 39
  },
  kids: [
    {
      name: "Peter",
      age: 8
    },
    {
      name: "Sarah",
      age: 5
    },
    {
      name: "Fritz",
      age: 2
    }
  ]
}

// Beispiel: Alter des Ehemanns auslesen
print(person.spouse.age);          // --> 39

// Beispiel: Namen des zweiten Kindes auslesen
print(person.kids[1].name);        // --> "Sarah"

// Beispiel: Lieblingsfarbe des ersten Kindes hinzufügen
person.kids[0].favoriteColor = color(0, 255, 0);
```
