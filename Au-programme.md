##Le code
+ Qu'entend-t-on par 'code' ?
+ En quoi cela vous concerne-t-il? 
+ Un rapide panorama des principaux langages dont vous entendrez parler: HTML, CSS, Javascript, PHP, Java, Python, Perl.. mais aussi Graphviz (.dot), Markdown, MediaWiki..;
+ Quels sont les principes de base? (le code avant l'ordinateur - instructions)
+ Sol Le witt, Baldessari, [Morellet](https://www.youtube.com/watch?v=Cd7-rJ-K0Dc).. (6 répartitions aléatoires de 4 carrés noirs et blanc d'après les chiffres pairs et impairs du nombre PI)

##Processing
###Introduction
+ Processing et P5js, une filiation.. (Caps Design by numbers, [P5](https://en.wikipedia.org/wiki/Processing_(programming_language)), P5js, Arduino..)
+ Un exemple
+ Showcase (Particles..)
+ Les librairies
+ Q
+ References, ressources et documentation
+ Mise en place (téléchargement, interface, référence, ressources...).[Processing 3.0](https://github.com/processing/processing/wiki/Changes-in-3.0) .  

###Notions de base
+ Structure et lecture d'un programme
+ La console (print, println)
+ Les commentaires et la syntaxe
+ Premier output vers un fichier txt   

###Formes simples   
+ Le système de coordonnées
+ Formes simples et premières variables (line, rect, ellipse..) + [Shapes](https://processing.org/reference/beginShape_.html)
+ Courbes de Bezier

###Couleur
+ Couleurs (rgba, stroke, fill, srokeWeight, smooth)
+ Random
+ Le texte (text) > [output file](https://processing.org/reference/PrintWriter.html)

###Variables, condition, opérateurs logiques
+ Les variables (déclaration, assignation, variables natives, PImage..)
+ Les conditions
+ Les opérateurs logiques
+ keyPressed, [Save](https://processing.org/reference/save_.html) (save("nomPrenom-option.png");)
```processing
void setup() {
  size(600,400);
}
void draw() {
  background(255);
  rect(50,50,mouseX,mouseY);
}
void keyPressed() {
  save("nomPrenom-option.png");
  exit();
}
```
###Boucles
+ Les boucles (for, while..)
+ Interactivité

###Export
+ Exporter à la volée (png, PDF..)
+ Les méthodes

###Les librairies

###Images
+ Les images

###Les tableaux

###P5js

