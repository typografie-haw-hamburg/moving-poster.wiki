### Ü 4.1 yourDarkRoom
Schreibt ein Skript, das in der Mitte eures schwarzen Fensters die weiße Kontur eines Quardats zeigt. Dieses Quadrat kann aber noch mehr: wenn ihr mit der Maus über dem Quadrat seid, soll es sich weiß färben.

### Ü 4.2 yourLightRoom
Erweitert euer Skript! Wenn nun mit der Maus in das Quadrat geklickt wird, wird der Hintergrund gelb: das Licht geht an!

### Ü 4.3 prosRoom
Bis jetzt alles kinderleicht? Dann habt ihr vielleicht eine Idee, wie man den Code verändern muss, wenn man das Licht mit einem weiteren Klick auch wieder ausschalten möchte?

<br>

<!-- ## Lösungen

### Ü 4.1
```js
var x = 300;
var y = 200;
var side = 100;

function setup() {
  createCanvas(600, 400);
  rectMode(CENTER);

  background(0);
}


function draw() {
  strokeWeight(4);
  stroke(255);

  if(mouseX < 350 && mouseX > 250 && mouseY < 250 && mouseY > 150) {
    fill(255);
  } else {
    fill(0);
  }

  rect(x, y, side, side);
}
```

### Ü 4.2
```js
var x = 300;
var y = 200;
var side = 100;

function setup() {
  createCanvas(600, 400);
  rectMode(CENTER);

  background(0);
}


function draw() {
  strokeWeight(4);
  stroke(255);

  if(mouseX < 350 && mouseX > 250 && mouseY < 250 && mouseY > 150) {
    fill(255);
  } else {
    fill(0);
  }

  rect(x, y, side, side);
}

function mousePressed() {
  if(mouseX < 350 && mouseX > 250 && mouseY < 250 && mouseY > 150){
    background(255, 255, 0);

    // optional: surprise surprise!
    fill(255, 230, 205);
    stroke(255, 170, 125);
    strokeWeight(2);
    ellipse(430, 300, 60);
    ellipse(510, 300, 60);

    fill(255, 170, 125);
    ellipse(430, 300, 10);
    ellipse(510, 300, 10);
  }
}
```

### Ü 4.3
```js
var on = false;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  if (on) {
    background(255, 255, 0);
  } else {
    background(0);
  }

  strokeWeight(4);
  stroke(255);
  noFill();

  //roll over
  if (mouseX > 250 && mouseX < 350 && mouseY > 150 && mouseY < 250) {
    fill(255);
  }

  rectMode(CENTER);
  rect(300, 200, 100, 100);

  // optional: surprise surprise
  if (on) {
    fill(255, 230, 205);
    stroke(255, 170, 125);
    strokeWeight(2);
    ellipse(430, 300, 60);
    ellipse(510, 300, 60);

    fill(255, 170, 125);
    ellipse(430, 300, 10);
    ellipse(510, 300, 10);
  }
}

function mousePressed() {
  if (mouseX > 250 && mouseX < 350 && mouseY > 150 && mouseY < 250) {

    if(on) {
      on = false;
    } else {
      on = true;
    }

  }
}
``` -->


<br>

[<<&nbsp;&nbsp;&nbsp;Übung 3 | Animation](Übung-3-|-Animation) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 5 | Zufall&nbsp;&nbsp;&nbsp;>>](Übung-5-|-Zufall)
