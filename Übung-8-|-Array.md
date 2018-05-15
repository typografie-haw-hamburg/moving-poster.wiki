### Ü 8.1 yourColoredNames
Öffnet das Skript, in dem ein Name aus dem Array zufällig ausgewählt und auf die Seite geschrieben wird ([B 8.3.1](https://github.com/typografie-haw-hamburg/moving-poster/wiki/Block-8-%7C-Array#b-831)). Erweitet das Skript mit einem Array, in dem ihr fünf unterschiedliche Farben speichert. Der zufällige Name soll nun in einer dieser fünf Farben geschrieben werden. Welche es ist, bleibt auch wieder dem Zufall überlassen.

<br>

<!-- ## Lösungen

### Ü 8.1
```js
var names = ["Timo", "Doro", "Tiro", "Domo", "Doti", "Tido"];

function setup() {
  createCanvas(600,400);

  var red = color(255, 0, 0);
  var green = color(0, 255, 0);
  var blue = color(0, 0, 255);
  var yellow = color(255, 255, 0);
  var magenta = color(255, 0, 255);

  var colors = [red, green, blue, yellow, magenta];

  fill(random(colors));
  text(random(names), 100, 100);
}

function draw() {
}
``` -->


<br>

[<<&nbsp;&nbsp;&nbsp;Übung 7 | Text](Übung-7-|-Text) &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; [Übung 9 | Object&nbsp;&nbsp;&nbsp;>>](Übung-9-|-Object)
