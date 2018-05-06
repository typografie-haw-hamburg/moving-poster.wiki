### B 3.1
```js
// Zeichnet den wachsenden Strich in DRAW!
var x = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
}

function draw() {
  noStroke();
  ellipse(x, height / 2, 50);
  x = x + 1;
}
```

### B 3.2
```js
// Zeichnet den wandernden Ball
var x = 50;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(255, 230, 205);

  noStroke();
  ellipse(x, height / 2, 50);
  x = x + 1;
}
```

### B 3.3
```js
// Zeichnet den umkehrenden Ball
var x = 0;
var speed = 1;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(255, 230, 205);

  noStroke();
  ellipse(x, height / 2, 50)

  if (x > width || x < 0) {
    speed = speed * -1;
  }
  x = x + speed;
}
```

### B 3.4
```js
// Zeichnet den folgenden Ball

function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(255, 230, 205);

  noStroke();
  ellipse(mouseX, mouseY, 50)
}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 2 | Variablen](Block-2-|-Variablen) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 4 | Events & If&nbsp;&nbsp;&nbsp;>>](Block-4-|-Events-If)
