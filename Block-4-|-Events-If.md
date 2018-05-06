### B 4.1
```js
// Löscht Zeichnung durch einen Mausklick
function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
}

function draw() {
  ellipse(mouseX, mouseY, 50);
}

function mousePressed() {
  background(255, 230, 205);
}
```

### B 4.2
```js
// Zeichnet auf der linken Hälfte Kreise und auf der rechten Rechtecke

var dia = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
  rectMode(CENTER);
}

function draw() {

  if(mouseX < width/2) {
    ellipse(mouseX, mouseY, dia);
  } else {
    rect(mouseX, mouseY, dia, dia);
  }

}

function mousePressed() {
  background(255, 230, 205);
}
```

### B 4.3
```js
// Zeichnet oben links Kreise und sonst Rechtecke

var dia = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
  rectMode(CENTER);
}

function draw() {

  if(mouseX < width / 2 && mouseY < height / 2) {
    ellipse(mouseX, mouseY, dia);
  } else {
    rect(mouseX, mouseY, dia, dia);
  }

}

function mousePressed() {
  background(255, 230, 205);
}

```

### B 4.4
```js
// Zeichnet nur Kreise, während die Maus geklickt ist

var dia = 50;

function setup() {
  createCanvas(600, 400);
  background(255, 230, 205);
}

function draw() {

}

function mouseDragged() {
  ellipse(mouseX, mouseY, dia);
}

function keyPressed() {
  background(255, 230, 205);
}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 3 | Animation](Block-3-|-Animation) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 5 | Zufall&nbsp;&nbsp;&nbsp;>>](Block-5-|-Zufall)
