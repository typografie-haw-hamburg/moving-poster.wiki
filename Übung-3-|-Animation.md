### Ü 3.1 yourMoonLanding
Ein kleiner Schritt für p5.js, ein großer Schritt für eure coding-skills: erweitert das Skript, das wir gerade zusammen geschrieben haben so, dass ihr ein paint-Programm habt!

<br>

## Lösungen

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


<br>

[<<&nbsp;&nbsp;&nbsp;Übung 2 | Variablen](Übung-2-|-Variablen) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 4 | Events & If&nbsp;&nbsp;&nbsp;>>](Übung-4-|-Events-If)
