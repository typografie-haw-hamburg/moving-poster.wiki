### Ü 6.1 yourHypnosis
for for for...for you! Schreibt einen for-Loop, der 15 Kreise mit schwarzer, dicker Kontur übereinander in die Mitte eurer Seite zeichnet. Die Kreise sollen nicht gleich groß sein, sondern mit jeder Wiederholung größer werden. Startet heirbei mit einem Radius, der nicht allzu groß ist. Am Ende sollen die Abstände der Kreise zueinander in etwa so dick wie die Kontur der Kreise sein, sodass ein regelmäßiger Wechsel zwischen schwarz und weiß entsteht (siehe Bild).

![Hypnosis](images/exercise_hypnosis.png)

### Ü 6.2 yourMoiré
Erweitert nun euer Skript mit einem zweiten for-Loop, der die gleichen Kreise zeichnet, nur sollen diese Kreise nicht in der Mitte stehen, sondern an der Mausposition. Zeichnet alle Kreise im Script ohne Füllung.
Wenn ihr das geschafft habt, voilà: le moiré!
<br>

<!-- ## Lösungen

### Ü 6.1
```js
var circles = 15;

function setup() {
  createCanvas(600, 400);
  noFill();
  stroke(0);
  strokeWeight(6);

  for(var i = 0; i < circles; i++) {
    ellipse(width / 2, height / 2, 20 + i * 20);
  }
}

function draw() {
}
```

### Ü 6.2
```js
var circles = 15;

function setup() {
  createCanvas(600, 400);
  noFill();
  stroke(0);
  strokeWeight(6);
  noCursor();
}

function draw() {
  background(255);

  for(var i = 0; i < circles; i++) {
    ellipse(width / 2, height / 2, 20 + i * 20);
  }

  for(var i = 0; i < circles; i++) {
    ellipse(mouseX, mouseY, 20 + i * 20);
  }
}
``` -->

<br>

[<<&nbsp;&nbsp;&nbsp;Übung 5 | Zufall](Übung-5-|-Zufall) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 7 | Text&nbsp;&nbsp;&nbsp;>>](Übung-7-|-Text)
