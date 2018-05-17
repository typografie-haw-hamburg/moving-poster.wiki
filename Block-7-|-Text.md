### B 7.1
```js
// Gibt einen String in der Konsole aus
var string = "Radieschen";

function setup() {
  print(string + " besteht aus " + string.length + " Buchstaben.");
}

function draw() {

}
```

### B 7.2.1
```js
// Zeichnet Text

function setup() {
  createCanvas(600, 400);
  text("hallo", 100, 200);
}

function draw() {

}
```

### B 7.2.2
```js
// Zeichnet Text zentriert in den Canvas

function setup() {
  createCanvas(600, 400);
  background(0, 255, 0);
  textAlign(CENTER);
  text("hallo", width / 2, height / 2);
}

function draw() {

}
```

### B 7.2.3
```js
// Zeichnet Text mit verändertem Text-Stil

function setup() {
  createCanvas(600, 400);
  background(124, 208, 186);
  fill(255, 255, 0);

  textSize(120);
  textFont("Courier");
  textAlign(CENTER);
  textStyle(ITALIC);

  text("lovely", width / 2, height / 2);
}

function draw() {

}
```

### B 7.3.1
```js
// Rotiert Text

function setup() {
  // general settings
  createCanvas(600,400);
  angleMode(DEGREES);
  background(255, 0, 0, 20);
  fill(255, 0, 0);

  //text settings
  textSize(40);
  textAlign(CENTER);
  textFont("Georgia");

  translate(width/2, height/2);
  rotate(30);
  text("eins", 100, 0);
  rotate(30);
  text("zwei", 100, 0);
  rotate(70);
  text("drei", 100, 0);
}

function draw() {

}
```

### B 7.3.2
```js
// Skaliert Text

function setup() {
  // general settings
  createCanvas(600,400);
  angleMode(DEGREES);
  background(255, 0, 0, 20);
  fill(255, 0, 0);

  //text settings
  textSize(40);
  textAlign(CENTER);
  textFont("Georgia");

  translate(width / 2, height / 2);
  scale(0.5, 3);
  text("eins", 0, 0);
  text("zwei", 100, 0);
}

function draw() {

}
```

### B 7.3.3
```js
// Skaliert Text und setzt dann die Matrix zurück

function setup() {
  // general settings
  createCanvas(600,400);
  angleMode(DEGREES);
  background(255, 0, 0, 20);
  fill(255, 0, 0);

  //text settings
  textSize(40);
  textAlign(CENTER);
  textFont("Georgia");

  translate(width / 2, height / 2);
  scale(0.5, 3);
  text("eins", 0, 0);
  text("zwei", 100, 0);

  resetMatrix();
  text("drei", 200, 100);
}

function draw() {

}
```

### B 7.4
```js
// Staffelt Textformen hintereinander

function setup() {
  // general settings
  createCanvas(600,400);
  background(255, 0, 0, 20);

  //text settings
  textSize(100);
  textAlign(CENTER, CENTER);
  textFont("Helvetica");
  textStyle(BOLD);

  // start position
  translate(width / 2 + 30, height / 2 - 30);

  for (var i = 0; i < 20; i++) {

    if(i % 2 === 0) {
      fill(0);
    } else {
      fill(255);
    }

    translate(-3, 3);
    text("POSTER", 0, 0);
  }
}

function draw() {

}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 6 | Loop](Block-6-|-Loop) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 8 | Array&nbsp;&nbsp;&nbsp;>>](Block-8-|-Array)
