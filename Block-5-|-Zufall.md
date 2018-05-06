### B 5.1.1
```js
// Zeichnet Kreis in zufälliger Position

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);

  var xRandom = random(width);
  var yRandom = random(height);

  ellipse(xRandom, yRandom, 30);
}

function draw() {

}
```

### B 5.1.2
```js
// Zeichnet Kreis in zufälliger Position und Größe

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);

  var xRandom = random(width);
  var yRandom = random(height);
  var sizeRandom = random(20, 200);

  ellipse(xRandom, yRandom, sizeRandom);
}

function draw() {

}
```

### B 5.1.3
```js
// Zeichnet Kreis in zufälliger Position, Größe und Farbe

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);

  var xRandom = random(width);
  var yRandom = random(height);
  var sizeRandom = random(20, 200);
  var r = random(255);
  var g = random(255);
  var b = random(255);

  fill(r, g, b);
  ellipse(xRandom, yRandom, sizeRandom);

  print("Der zufällige Farbwert ist " + r + ", " + g + ", " + b);
}

function draw() {

}
```

### B 5.2
```js
// Zeichnet Kreise an zufälliger Stelle mit draw()

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);
}

function draw() {
  xRandom = random(width);
  yRandom = random(height);

  ellipse(xRandom, yRandom, 30);
}
```

### B 5.3.1
```js
// Zeichnet zufällig Rechteck oder Kreis

var dia = 30;

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);
  rectMode(CENTER);
}

function draw() {
  xRandom = random(width);
  yRandom = random(height);

  randomNumber = random(0, 10);

  if (randomNumber < 5) {
    ellipse(xRandom, yRandom, dia);
  } else {
    rect(xRandom, yRandom, dia, dia);
  }
}
```

### B 5.3.2
```js
// Zeichnet Kreise, deren Farbe anhängig von der Position ist
var dia = 30;

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);
  rectMode(CENTER);
}

function draw() {
  xRandom = random(width);
  yRandom = random(height);

  if (xRandom < width / 2) {
    fill(255, 0, 0);
  } else {
    fill(0, 0, 255);
  }

  ellipse(xRandom, yRandom, dia);
}
```

### B 5.4
```js
// Zeichnet Kreise, deren Farbe anhängig von der x-Position ist
var dia = 30;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  xRandom = random(width);
  yRandom = random(height);

  var valueR = map(xRandom, 0, width, 255, 0);
  var valueB = map(xRandom, 0, width, 0, 255);

  fill(valueR, 0, valueB);
  stroke(255);
  ellipse(xRandom, yRandom, dia);
}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 4 | Zufall](Block-4-|-Zufall) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 6 | Loop&nbsp;&nbsp;&nbsp;>>](Block-6-|-Loop)
