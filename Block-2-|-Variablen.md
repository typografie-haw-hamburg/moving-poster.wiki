### B 2.1.1
```js
// Zeichnet zwei gleiche Kreise mit Variablen

var x = 100;
var dia = 40;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  ellipse(x, 40, dia);
  ellipse(x, 100, dia);
}

function draw() {

}
```

### B 2.1.2
```js
// Zeichnet zwei unterschiedliche Kreise mit Variablen

var x = 100;
var y = 50;
var dia = 40;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  ellipse(x, y, dia);
  ellipse(x + 150, y * 3, dia * 5);
}

function draw() {

}
```

### B 2.2.1
```js
// Zeichnet zwei Kreise am unteren Seitenrand

var x = 100;
var dia = 40;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  ellipse(x, 400, dia);
  ellipse(x + 80, 400 - dia / 2, dia)
}

function draw() {

}
```

### B 2.2.2
```js
// Zeichnet drei Kreise mit globalen Variablen

var x = 100;
var dia = 40;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  // unten
  ellipse(x, height - dia/2, dia);

  // unten Mitte
  ellipse(width / 2, height - dia / 2, dia);

  // Mitte Mitte
  ellipse(width / 2, height / 2, dia);
}

function draw() {

}
```

### B 2.3.1
```js
// Zeichnet Kreise im gleichen Abstand

var x = 100;
var y = 50;
var dia = 40;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  ellipse(x, y, dia);
  ellipse(x, y + 50, dia);
  ellipse(x, y + 100, dia);
  ellipse(x, y + 150, dia);
}

function draw() {

}
```

### B 2.3.2
```js
// Zeichnet Kreise im gleichen Abstand

var x = 100;
var y = 50;
var dia = 40;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  ellipse(x, y, dia);

  y = y + 50;
  ellipse(x, y, dia);

  y = y + 50;
  ellipse(x, y, dia);

  y = y + 50;
  ellipse(x, y, dia);
}

function draw() {

}
```

### B 2.3.3
```js
// Zeichnet Kreise im gleichen Abstand

var x = 100;
var y = 50;
var dia = 40;
var step = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);

  ellipse(x, y, dia);

  y = y + step;
  ellipse(x, y, dia);

  y = y + step;
  ellipse(x, y, dia);

  y = y + step;
  ellipse(x, y, dia);
}

function draw() {

}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 1 | Formen](Block-1-|-Formen) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 3 | Animation&nbsp;&nbsp;&nbsp;>>](Block-3-|-Animation)
