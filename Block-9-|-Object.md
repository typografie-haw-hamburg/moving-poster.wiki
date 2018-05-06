### B 9.1.1
```js
// Erstellt Object

var person = {
  name: "Doro",
  age: 30,
  shoeSize: 37
};

function setup() {

}

function draw() {

}
```

### B 9.1.2
```js
// Greift auf Properties eines Objects zu

var person = {
  name: "Doro",
  age: 30,
  shoeSize: 37
};

function setup() {
  createCanvas(600, 400);
  text(person.name, 300, 300);
  text(person.age, 100, 50);
}

function draw() {

}
```

### B 9.1.3
```js
// Überschreibt Porperty eines Objects

var person = {
  name: "Doro",
  age: 30,
  shoeSize: 37,
  clicked: 0
};

function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(255);
  text(person.name + " hat " + person.clicked + " mal geklickt!", 100, 100);
}

function mousePressed() {
  person.clicked = person.clicked + 1;
}
```

### B 9.2.1
```js
// Zeichnet einen zufälligen Kreis

var myCircle;

function setup() {
  createCanvas(600, 400);

  myCircle = {
    x: random(0, width),
    y: random(0, height),
    dia: random(10, 50),
    speedX: random(0, 3),
    speedY: random(0, 3)
  }
}

function draw() {
  background(255);
  ellipse(myCircle.x, myCircle.y, myCircle.dia);
}
```

### B 9.2.2
```js
// Zeichnet einen zufälligen Kreis, der sich bewegt

var myCircle;

function setup() {
  createCanvas(600, 400);

  myCircle = {
    x: random(0, width),
    y: random(0, height),
    dia: random(10, 50),
    speedX: random(-3, 3),
    speedY: random(-3, 3),
  }
}

function draw() {
  background(255);

  ellipse(myCircle.x, myCircle.y, myCircle.dia);

  myCircle.x = myCircle.x + myCircle.speedX;
  myCircle.y = myCircle.y + myCircle.speedY;
}
```

### B 9.2.3
```js
// Zeichnet einen zufälligen Kreis, der sich bewegt
// berührt der Kreis den Rand, prallt er ab

var myCircle;

function setup() {
  createCanvas(600, 400);

  myCircle = {
    x: random(0, width),
    y: random(0, height),
    dia: random(10, 50),
    speedX: random(3, 10),
    speedY: random(3, 10),
  }
}

function draw() {
  background(255, 230, 205);

  ellipse(myCircle.x, myCircle.y, myCircle.dia);

  myCircle.x = myCircle.x + myCircle.speedX;
  myCircle.y = myCircle.y + myCircle.speedY;

  if(myCircle.x > width || myCircle.x < 0) {
    myCircle.speedX = myCircle.speedX * -1;
  }

  if(myCircle.y > height || myCircle.y < 0) {
    myCircle.speedY = myCircle.speedY * -1;
  }
}
```

### B 9.2.4
```js
// Zeichnet zwei zufällige Kreise, die sich bewegen
// berührt einer der Kreise den Rand, prallt er ab

var myCircle;
var myCircle2;
var bgColor;

function setup() {
  createCanvas(600, 400);

  myCircle = {
    x: random(0, width),
    y: random(0, height),
    dia: random(10, 50),
    speedX: random(3, 10),
    speedY: random(3, 10),
  }

  myCircle2 = {
    x: random(0, width),
    y: random(0, height),
    dia: random(10, 50),
    speedX: random(3, 10),
    speedY: random(3, 10),
  }
}

function draw() {
  background(255, 230, 205);

  ellipse(myCircle.x, myCircle.y, myCircle.dia);
  myCircle.x = myCircle.x + myCircle.speedX;
  myCircle.y = myCircle.y + myCircle.speedY;

  if(myCircle.x > width || myCircle.x < 0) {
    myCircle.speedX = myCircle.speedX * -1;
  }

  if(myCircle.y > height || myCircle.y < 0) {
    myCircle.speedY = myCircle.speedY * -1;
  }

  ellipse(myCircle2.x, myCircle2.y, myCircle2.dia);
  myCircle2.x = myCircle2.x + myCircle2.speedX;
  myCircle2.y = myCircle2.y + myCircle2.speedY;

  if(myCircle2.x > width || myCircle2.x < 0) {
    myCircle2.speedX = myCircle2.speedX * -1;
  }

  if(myCircle2.y > height || myCircle2.y < 0) {
    myCircle2.speedY = myCircle2.speedY * -1;
  }
}
```

### B 9.3.1
```js
// Zeichnet zufällig Kreise, die sich bewegen

var count = 50;
var myCircles = [];

function setup() {
  createCanvas(600, 400);

  for (var i = 0; i < count; i++) {

    var newCircle = {
      x: random(0, width),
      y: random(0, height),
      dia: random(10, 50),
      speedX: random(-10, 10),
      speedY: random(-10, 10),
    }

    myCircles.push(newCircle);
  }

}

function draw() {
  background(255, 230, 205);

  for (var i = 0; i < myCircles.length; i++) {
    ellipse(myCircles[i].x, myCircles[i].y, myCircles[i].dia);
    myCircles[i].x = myCircles[i].x + myCircles[i].speedX;
    myCircles[i].y = myCircles[i].y + myCircles[i].speedY;

    if(myCircles[i].x > width || myCircles[i].x < 0) {
      myCircles[i].speedX = myCircles[i].speedX * -1;
    }

    if(myCircles[i].y > height || myCircles[i].y < 0) {
      myCircles[i].speedY = myCircles[i].speedY * -1;
    }
  }
}
```

### B 9.3.2
```js
// Zeichnet zufällig Kreise, die sich bewegen
// Hintergrund färbt sich abhängig von der Mausposition

var count = 50;
var myCircles = [];

function setup() {
  createCanvas(600, 400);

  for (var i = 0; i < count; i++) {
    var newCircle = {
      x: random(0, width),
      y: random(0, height),
      dia: random(1, 4),
      speedX: random(-10, 10),
      speedY: random(-10, 10),
    }

    myCircles.push(newCircle);
  }

}

function draw() {
  var red = map(mouseX, 0, width, 0, 255);
  var blue = map(mouseY, 0, height, 0, 255);
  background(red, 230, blue);

  for (var i = 0; i < myCircles.length; i++) {
    ellipse(myCircles[i].x, myCircles[i].y, myCircles[i].dia * second());
    myCircles[i].x = myCircles[i].x + myCircles[i].speedX;
    myCircles[i].y = myCircles[i].y + myCircles[i].speedY;

    if(myCircles[i].x > width || myCircles[i].x < 0) {
      myCircles[i].speedX = myCircles[i].speedX * -1;
    }

    if(myCircles[i].y > height || myCircles[i].y < 0) {
      myCircles[i].speedY = myCircles[i].speedY * -1;
    }
  }
}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 8 | Array](Block-8-|-Array) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übersicht&nbsp;&nbsp;&nbsp;>>](Home)
