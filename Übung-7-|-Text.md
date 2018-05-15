### Ü 7.1 yourText
Schreibt ein Skript, in dem das selbe Wort zehn mal um die Mitte der Seite gedreht wird. Die Rotation zwischen den Wörtern soll immer gleich groß sein (zehn Wiederholungen sollen 360 Grad ergeben).

### Ü 7.2 yourRotatingText
Nun soll die Gradzahl der Rotation von der Mausposition abhängig sein. Ist der Cursor links, werden die Wörter nicht rotiert, ist er ganz rechts, sind die Wörter wieder um 360 Grad rotiert.

<br>

<!-- ## Lösungen

### Ü 7.1
```js
var step = 10;

function setup() {
  // general settings
  createCanvas(600, 400);
  background(255, 0, 0, 20);
  angleMode(DEGREES);
  textAlign(LEFT, CENTER);

  // text settings
  textSize(40);
  fill(255, 0, 0);
  textFont('Georgia');

  translate(width / 2, height / 2);

  for(var i = 0; i < 10; i++) {
    rotate(360 / step);
    text("SONNE", 100, 0);
  }
}

function draw() {
}
```

### Ü 7.2
```js
var step = 10;

function setup() {
  // general settings
  createCanvas(600,400);
  angleMode(DEGREES);

  //text settings
  textAlign(LEFT, CENTER);
  textSize(40);
  fill(255, 0, 0);
  textFont('Georgia');
}

function draw() {
  background(255);
  translate(width/2, height/2);

  var myDegree = map(mouseX, 0, width, 0, 360 / step);

  for(var i = 0; i < 10; i++) {
    rotate(myDegree);
    text("SONNE", 100, 0);
  }
}
``` -->

<br>

[<<&nbsp;&nbsp;&nbsp;Übung 6 | Loop](Übung-6-|-Loop) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 8 | Array&nbsp;&nbsp;&nbsp;>>](Übung-8-|-Array)
