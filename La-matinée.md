![](http://nicolasbieva.be/wp-content/uploads/2016/10/svg.png)   
[SVG](https://fr.wikipedia.org/wiki/Scalable_Vector_Graphics)
##Le code
+ Les objectifs du workshop
+ le déroulement de la journée
+ Qu'entend-t-on par 'code' ?
+ [[Un rapide panorama des principaux langages dont vous entendrez parler: HTML, CSS, Javascript, PHP, Python.. mais aussi Graphviz (.dot), Markdown, MediaWiki...|Hello world]];
+ Code et création visuelle: quelques cas et exemples
+ [Sol Le witt](https://www.google.be/search?espv=2&biw=1020&bih=803&tbm=isch&sa=1&q=sol+le+witt+wall+drawing+&oq=sol+le+witt+wall+drawing+&gs_l=img.3...13444.13444.0.13581.0.0.0.0.0.0.0.0..0.0....0...1c.1.64.img..0.0.0.4xKywaEGZVc), Baldessari, [Morellet](https://www.youtube.com/watch?v=Cd7-rJ-K0Dc).. (6 répartitions aléatoires de 4 carrés noirs et blanc d'après les chiffres pairs et impairs du nombre PI)+ [Allan McCollum](http://theshapesproject.com/)- [The Shapes project](http://www.micheledidier.com/index.php/fr/mfc-expositions/mfc-archives/mfc-exposition-allan-mccollum.html)+ [ceci](http://allanmccollum.net/allanmcnyc/gasparina/mccollum_gasparina.html)
+ Concrètement: Les outils du workshop (page web, Pinterest)
+ Les outils, éditeurs etc.
+ Les ressources (Référence Processing, Floss Manuals, Daniel Shiffman..)

![](http://investigacion.itacabcn.com/img/maeda.jpg)   
Design by numbers  
  
##Processing    

###Introduction 
+ Processing et P5js, une filiation.. ([Processing](https://en.wikipedia.org/wiki/Processing_(programming_language)), [P5js](https://p5js.org/reference/), [Arduino (Genuino)](https://blog.arduino.cc/wp-content/uploads/2016/03/after.png)..) [Paul Rand](https://en.wikipedia.org/wiki/Paul_Rand) / [Ikko Tanaka](https://www.google.be/search?q=ikko+tanaka&espv=2&biw=2550&bih=1320&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjLuY-t1srPAhWJrxoKHdyPAagQ_AUIBigB) > John Maeda (Design by numbers) > Ben Fry & Casey Reas (Processing) > Lauren McCarthy (P5js)
+ Qu'est-ce que Processing?
+ Installer Processing (+ versions)
+ Principes de base
+ Structure d’un programme (Setup et draw)
+ La syntaxe et les commentaires
+ Les coordonnées

```processing
//Déclaration des variables

void setup() {
  //Initialisation du programme. Se joue une seule fois.
}

void draw() {
  //Boucle du programme. Se joue en boucle.
}
```
Ou, un peu plus complexe:   

```processing
// Déclaration des variables
int largeur;
int hauteur;

//Initialise le programme
void setup() {
  size(600,400);
  // Assignation de valeurs aux variables
  largeur = 50;
  hauteur = 25;
  noStroke();
}

// Boucle du programme
void draw() {
  rectMode(CENTER);
  rect(width/2, height/2, largeur, hauteur);
  if (keyPressed) {
    largeur = largeur+1;
    hauteur += 1;
  } else if (mousePressed) { 
    largeur -= 1;
    hauteur -= 1;
  }
}
```
+ Showcase ([Prototyp-o](https://framablog.org/2014/04/22/prototypo-vos-polices-sur-mesure/) + [ici](https://www.prototypo.io/), [MIT id](http://www.thegreeneyl.com/mit-media-lab-identity-1), [Fragmanted memory](https://phillipstearns.wordpress.com/fragmented-memory/), [Fluid Leaves](http://reinoudvanlaar.nl/project/leavespattern/), [Ball droppings](http://balldroppings.com/js/), [COP15](http://www.okdeluxe.co.uk/cop15/), Etc..+ Particles..)
+ Les [librairies](https://processing.org/reference/libraries/)
+ Q
+ [References](https://processing.org/reference/), [[ressources]] et documentation. [Floss](https://www.flossmanualsfr.net/)
+ Mise en place (téléchargement, interface, référence, ressources...).[Processing 3.0](https://github.com/processing/processing/wiki/Changes-in-3.0) .  

![](https://twenty2.net/wordpress/wp-content/uploads/2012/08/8_22_12_sol_sign.jpg)

###Notions de base
+ Structure et lecture d'un programme
+ La console (print, println)
+ Les commentaires et la syntaxe 

###Formes simples   
+ Le système de coordonnées
+ Formes simples et premières variables (line, rect, ellipse..) + [Shapes](https://processing.org/reference/beginShape_.html)
+ Courbes de Bezier

###Couleur
+ Couleurs (rgba, stroke, fill, srokeWeight, smooth)
+ Random

[[Ex. Formes simples]]

![](http://md1.libe.com/photo/662299-card31.jpg?modified_at=1405084608&width=750)

###Variables, condition, opérateurs logiques
+ Les variables (déclaration, assignation, variables natives, PImage..)
+ Les conditions
+ Les opérateurs logiques
+ keyPressed, [Save](https://processing.org/reference/save_.html) (save("nomPrenom-option.png");)

`Ex. Damier`
`Ex. Création d'images`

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

+ [Output vers un fichier txt](https://processing.org/reference/createWriter_.html) 

`Ex. Texte`

###Exporter au format PDF / ouvrir dans Inkscape ou Illustrator   
https://processing.org/reference/libraries/pdf/   
Voir aussi la section INPUT dans la [reference](https://processing.org/reference/) Processing

```processing   
import processing.pdf.*;

int x1;
int y1;
int x2;
int y2;

void setup() {
  size(800,600);
  beginRecord(PDF, "lignes.pdf"); 
  strokeWeight(0.5);
}

void draw() {
  fill(random(255),random(255),random(255));
  x1 = round(random(15,width-15));
  y1 = round(random(15,height-15));
  x2 = round(random(15,width-15));
  y2 = round(random(15,height-15));
  stroke(0,180);// valeur de gris, opacité
  line(x1,y1,x2,y2);
  noStroke();
  ellipse(x1,y1,8,8);
  ellipse(x2,y2,8,8);
  /* avec une boucle for()
  for (int i=0;i<1500;i++) {
  }
  */
}

void keyPressed() {
  endRecord();
  stop();
}
```   


###Boucles
+ Les boucles (for, while..)
+ Interactivité

+ Exporter à la volée (png, PDF..)
+ Les méthodes

###Les librairies.  

###Retour sur Morellet et Baldessari

`Ex.5 - Retour sur Morellet et Baldessari`

###Pour aller plus loin
+ Processing, le code comme outil de création
+ Learning Processing
+ Design génératif
+ Le web

###Images
+ Les images

###Les tableaux

###P5js