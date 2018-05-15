### Ü 5.1 yourColoredCircles
Schreibt ein Skript, in dem permanent Kreise an zufälliger Position zum Canvas hinzugefügt werden. Durch einen Mausklick werden die Kreise in einer anderen, zufällig ausgewürfelten Farbe weitergezeichnet.

### Ü 5.2 yourColoredMappedCircles
Erweitert euer Skript nun so, dass die Größe der Kreise, die gezeichnet werden, von der Mausposition abhängt (z.B. Maus ist rechts -> Kreise werden größer gezeichnet)

<br>

<!-- ## Lösungen

### Ü 5.1
```js
var dia = 30;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  xRandom = random(width);
  yRandom = random(height);

  ellipse(xRandom, yRandom, dia);
}

function mousePressed() {
  fill(random(255), random(255), random(255));
}
```

### Ü 5.2
```js
var dia;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  xRandom = random(width);
  yRandom = random(height);

  dia = map(mouseX, 0, width, 5, 60);

  ellipse(xRandom, yRandom, dia);
}

function mousePressed() {
  fill(random(255), random(255), random(255));
}
``` -->



<br>

[<<&nbsp;&nbsp;&nbsp;Übung 4 | Events & If](Übung-4-|-Events-If) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 6 | Loop&nbsp;&nbsp;&nbsp;>>](Übung-6-|-Loop)
