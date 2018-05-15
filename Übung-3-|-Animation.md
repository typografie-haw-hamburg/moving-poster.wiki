### Ü 3.1 yourMoonLanding
Ein kleiner Schritt für p5.js, ein großer Schritt für eure Coding Skills: erweitert das Skript in dem der Kreis dem Cursor folgt so, dass die Kreise auf der Seite stehen bleiben und ihr mit eurem Cursor zeichnen könnt.

### Ü 3.2 yourMoon'sFriend
Erweitert das Skript so, dass ihr nicht nur einen Strich an Kreisen zeichnet, sondern gleichzeitig zwei oder mehr. Die Kreise müssen nicht übereinander liegen, sie können verschoben zum Originalkreis oder sogar in andere Richtungen verlaufen.
<br>

<!-- ## Lösungen

### Ü 3.1
```js
var dia = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
}

function draw() {
  noStroke();
  ellipse(mouseX, mouseY, dia);
}
```

### Ü 3.2
```js
var dia = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
}

function draw() {
  noStroke();
  fill(255);
  ellipse(mouseX, mouseY, dia);
  fill(255, 0, 0);
  ellipse(mouseX, mouseY, dia / 2);
  fill(0, 0, 255);
  ellipse(width - mouseX, height - mouseY, dia);
}
``` -->


<br>

[<<&nbsp;&nbsp;&nbsp;Übung 2 | Variablen](Übung-2-|-Variablen) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 4 | Events & If&nbsp;&nbsp;&nbsp;>>](Übung-4-|-Events-If)
