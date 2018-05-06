### B 6.1
```js
// Zeichnet 20 Kreise an zufälliger Position

function setup() {
  createCanvas(600, 400);
  background(255);

  for(var i = 0; i < 20; i++) {
    var randomX = random(0, width);
    var randomY = random(0, height);

    ellipse(randomX, randomY, 30);
  }

}

function draw() {

}
```

### B 6.2.1
```js
// Zeigt i in der Konsole

function setup() {
  for(var i = 0; i < 5; i++) {
    print(i);
  }
}

function draw() {

}
```

### B 6.2.2
```js
// Zeichnet 5 Kreise nebeneinander

var xStart = 50;
var y = 50;

function setup() {
  createCanvas(600, 400);

  for(var i = 0; i < 5; i++) {
    ellipse(x + 50 * i, y, 30);
  }
}

function draw() {

}
```

### B 6.3.1
```js
// Zeichnet 30 Kreise auf die ganze Fensterbreite

function setup() {
  createCanvas(600, 400);
  background(0);

  var count = 30;
  var dia = 20;
  var step = width / (count - 1);

  for(var i = 0; i < count; i++) {
    ellipse(step * i, 50, dia);
  }
}

function draw() {

}
```

### B 6.3.2
```js
// Zeichnet 30 Kreise diagonal durch die ganze Fensterbreite

function setup() {
  createCanvas(600, 400);
  background(0);

  var count = 30;
  var dia = 20;
  var xStep = width / (count - 1);
  var yStep = height / (count - 1);

  for(var i = 0; i < count; i++) {
    ellipse(xStep * i, yStep * i, dia);
  }
}

function draw() {

}
```

### B 6.4.1
```js
// Zeichnet Kreise mit wachsendem Durchmesser

var dia = 10;
var step = 50;

function setup() {
  createCanvas(600, 400);
  background(0);

  for(var i = 0; i < 20; i++) {
    ellipse(step * i, height / 2, dia + i * 5);
  }
}

function draw() {

}
```

### B 6.4.2
```js
// Verändert die Kreisfarbe mit i

var dia = 50;
var count = 20;

function setup() {
  createCanvas(600, 400);
  noStroke();

  for(var i = 0; i < count; i++) {
    var step = width / (count - 1);

    fill(i * 30, 0, 0);
    ellipse(step * i, height / 2, dia);
  }
}

function draw() {

}
```

### B 6.4.3
```js
// Verändert die Kreisfarbe mit map()

var dia = 50;
var count = 20;

function setup() {
  createCanvas(600, 400);
  noStroke();

  for(var i = 0; i < count; i++) {
    var step = width / (count - 1);
    var redValue = map(i, 0, count, 0, 255);

    fill(redValue, 0, 0);
    ellipse(step * i, height / 2, dia);
  }
}

function draw() {

}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 5 | Zufall](Block-5-|-Zufall) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 7 | Text&nbsp;&nbsp;&nbsp;>>](Block-7-|-Text)
