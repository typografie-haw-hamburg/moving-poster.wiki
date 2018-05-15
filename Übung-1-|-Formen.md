### Ü 1.1 yourThreeLines
Zeichnet ein Dreieck aus drei Linien. Achtet darauf, dass sich die Linien an den Ecken genau treffen.

### Ü 1.2 yourIceCream
Schon ins Schwitzen gekommen? Wie wäre es mit einer Tüte Eis?
Mit der p5.js-Funktion
```js
triangle(x1, y1, x2, y2, x3, y3);
```
könnt ihr Dreiecke zeichnen und diese einfärben. Baut eine Eiswaffel und füllt sie mit Eis! Schoki, Vanille oder Erdbeere – heute geht alles auf uns!

<br>

<!-- ## Lösungen

### Ü 1.1
```js
function setup() {
  createCanvas(600, 400);

  line(200, 300, 100, 200);
  line(100, 200, 500, 400);
  line(500, 400, 200, 300);
}

function draw() {
}
```

### Ü 1.2
```js
function setup() {
  createCanvas(600, 400);
  noStroke();

  // schoki
  fill(150, 130, 80);
  ellipse(250, 140, 80);

  // erdbeere
  fill(255, 175, 175);
  ellipse(230, 175, 80);

  // vanille
  fill(255, 245, 130);
  ellipse(280, 160, 90);

  // waffel
  fill(200, 155, 70);
  triangle(200, 200, 300, 200, 250, 350);
}

function draw() {
}

``` -->
<br>

[<<&nbsp;&nbsp;&nbsp;Übersicht](Übungen) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 2 | Variablen&nbsp;&nbsp;&nbsp;>>](Übung-2-|-Variablen)
