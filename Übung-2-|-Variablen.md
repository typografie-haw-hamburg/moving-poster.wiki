### Ü 2.1 yourSquares
Schreibt ein Skript, das zwei Rechtecke zeichnet. Dabei ist eins doppelt so groß wie das andere. Das geht besonders gut, wenn ihr dafür Variablen verwendet.

### Ü 2.2 yourCentredSquare
Schreibt ein Skript, das in der Mitte der Seite ein Quadrat zeichnet.

<br>

## Lösungen

### Ü 2.1
```js
var xOne = 200;
var yOne = 100;
var xTwo = 400;
var yTwo = 200;

var side = 40;

function setup() {
  createCanvas(600, 400);

  rect(xOne, yOne, side, side);
  rect(xTwo, yTwo, side*2, side*2);

}

function draw() {
}
```

### Ü 2.2
```js
var side = 40;

function setup() {
  createCanvas(600, 400);

  rect(width/2, height/2, side, side);
}

function draw() {
}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Übung 1 | Formen](Übung-1-|-Formen) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 3 | Animation&nbsp;&nbsp;&nbsp;>>](Übung-3-|-Animation)
