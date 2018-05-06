### B 8.1.1
```js
// Legt einen Array an

function setup() {
  var names = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];
  print(names);
}

function draw() {

}
```

### B 8.1.2
```js
// Gibt Element eines Arrays aus

function setup() {
  var names = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];
  print(names[2]);
}

function draw() {

}
```

### B 8.2
```js
// Loopt über einen Array und gibt ihn im Canvas aus

function setup() {
  createCanvas(600, 400);

  var names = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];

  for(var i = 0; i < names.length; i++) {
    text(names[i], 100 + i * 15, 100 + i * 15);
  }
}

function draw() {

}
```

### B 8.3.1
```js
// Gibt zufälliges Element eines Arrays aus

function setup() {
  createCanvas(600, 400);

  var names = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];
  text(random(names), 100, 100);
}

function draw() {

}
```

### B 8.3.2
```js
// Zufälligen Namen durch Klicken in leeren Array pushen

var list = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];
var names = [];


function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(255);

  for(var i = 0; i < names.length; i++) {
    text(names[i], 100 + i * 15, 100 + i * 15);
  }
}

function mousePressed() {
  // zufälligen Namen aus list in names pushen
  names.push(random(list));
}
```

### B 8.3.3
```js
// Zufälligen Namen durch Klicken in leeren Array pushen
// Durch Tastendruck wird ein zufälliger Name wieder gelöscht

var list = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];
var names = [];


function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(255);

  for(var i = 0; i < names.length; i++) {
    text(names[i], 100 + i * 15, 100 + i * 15);
  }
}

function mousePressed() {
  // zufälligen Namen aus list in names pushen
  names.push( random(list) );
}

function keyPressed() {
  var randomArrayPosition = floor(random(0, names.length));
  names.splice(randomArrayPosition, 1);
}
```

<br>

[<<&nbsp;&nbsp;&nbsp;Block 7 | Text](Block-7-|-Text) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Block 9 | Object&nbsp;&nbsp;&nbsp;>>](Block-9-|-Object)
