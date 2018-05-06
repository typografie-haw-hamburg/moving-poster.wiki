### Ü 9.1 yourFirstFinale
Öffnet das letzte Skript, in dem Kreise an zufälligen Positionen gezeichnet werden und sich dabei jeder Kreis anders bewegt. Da jeder Kreis als Objekt gespeichert ist, können wir die Eigenschaften der Kreise immer noch verändern! Erweitert das Skript nun so, dass alle Kreise ihre Größe abhängig von der Mausposition verändern!

### Ü 9.2 yourGrandFinale
Es geht noch weiter: immer, wenn ein Kreis den Seitenrand berührt, soll er seine Farbe verändern!

<br>

## Lösungen

### Ü 9.1
```js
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

  var diaMultiply = map(mouseX, 0, width, 0.25, 2);

  for (var i = 0; i < myCircles.length; i++) {
    ellipse(myCircles[i].x, myCircles[i].y, myCircles[i].dia * diaMultiply);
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

### Ü 9.2
```js
LIEBER TIMO,
DAS SIEHT SCHON ALLES SUPER AUS. ABER BEI DER LETZTEN ÜBUNG...BEI DER LETZTEN ÜBUNG, DA VERRENGT SICH WIEDER MEIN HIRN. HIIIIIIIIILFEEEEE :)
```

<br>

[<<&nbsp;&nbsp;&nbsp;Übung 8 | Array](Übung-8-|-Array) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übersicht&nbsp;&nbsp;&nbsp;>>](Übungen)
