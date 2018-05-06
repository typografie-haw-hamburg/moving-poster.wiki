### B 1.1.1
```js
// Zeichnet einen Kreis und ein Rechteck

function setup() {
  createCanvas(600, 400);

  ellipse(100, 100, 50);
  rect(100, 100, 50, 50);
}

function draw() {

}
```

### B 1.1.2
```js
// Zeichnet einen Kreis in einem Rechteck

function setup() {
  createCanvas(600, 400);
  rectMode(CENTER);

  rect(100, 100, 50, 50);
  ellipse(100, 100, 50);
}

function draw() {

}
```

### B 1.1.3
```js
// Zeichnet einen Kreis in einem Rechteck und eine Linie von dem Mittelpunkt zur Ecke

function setup() {
  createCanvas(600, 400);
  rectMode(CENTER);

  rect(100, 100, 50, 50);
  ellipse(100, 100, 50);
  line(100, 100, 125, 125);
}

function draw() {

}
```

### B 1.2.1
```js
// Zeichnet verdächtige Kreise auf farbigem Hintergrund

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
  rectMode(CENTER);

  ellipse(100, 100, 80);
  ellipse(250, 100, 80);

  ellipse(100, 100, 15);
  ellipse(250, 100, 15);
}

function draw() {

}
```

### B 1.2.2
```js
// Zeichnet noch verdächtigere Kreise auf farbigem Hintergrund

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
  rectMode(CENTER);

  // Brüste
  noFill();
  stroke(255, 170, 125);
  strokeWeight(2);
  ellipse(100, 100, 80);
  ellipse(250, 100, 80);

  // Nippel
  noStroke();
  fill(255, 170, 125);
  ellipse(100, 100, 15);
  ellipse(250, 100, 15);
}

function draw() {

}
```


<br>

[<<&nbsp;&nbsp;&nbsp;Übersicht](Home) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 2 | Variablen&nbsp;&nbsp;&nbsp;>>](Block-2-|-Variablen)
