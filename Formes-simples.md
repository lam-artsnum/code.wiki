![Stockholm Media Lab](http://www.stockholmdesignlab.se/wp-content/uploads/Animated-flags.gif)
## Objectif(s)
+ Comprendre le système de coordonnées dans processing, et les commandes de base d'exécution d'un programme.
+ Appliquer des couleurs de contours et remplissage.
+ Savoir exporter son image au format PNG et/ou PDF

## Première partie
Au centre d'un canevas de 800x500px, créez une ou plusieurs formes simples, colorées, avec contour ou non.
Exportez cette image [au format PNG](https://github.com/lam-artsnum/code/wiki/Export-et-sauvegarde-de-vos-travaux). Commencez par un dessin sur papier. Listez les instructions que vous allez devoir communiquer à la machine avant de commencer à coder.

## Deuxième partie
Créez un programme qui génère à chaque boucle une forme ou un drapeau aléatoire (à l'aide des variables et de fonctions comme [random()](https://processing.org/reference/random_.html) ou [noise()](https://processing.org/reference/noise_.html) ). 
Chaque item doit être sauvé au format PNG. Veillez à générer des noms de fichiers différents à chaque boucle. Dans le cas contraire, Processing écrasera systématiquement vos anciens fichiers avec le dernier. **frameCount** est très pratique pour cela

## Notions mises en oeuvre
+ noLoop() ou tout sans le Setup (pour le niveau 1)
+ Canevas et coordonnées
+ Formes simples
+ Couleur (remplissage et contours)
+ Export PNG
+ (Eventuellement [transformations](https://fr.flossmanuals.net/processing/les-transformations/))

## Fonctions principales ([Référence](https://processing.org:8443/reference/))
+ size()
+ noLoop()
+ rect() + autres formes primitives (triangle()..)
+ beginShape() / endShape();
+ fill()
+ stroke()
+ noStroke()
+ strokeWeight()
+ save()

## Références
+ [Stockholm Media Lab, 53rd Venice Biennale](http://www.stockholmdesignlab.se/venice-biennale/)
+ [Lygia Pape, Livro do tempo](https://s-media-cache-ak0.pinimg.com/originals/d6/10/86/d610860dd92f473c5bc702959bc386f8.jpg)
+ [Mickey](http://www.damienhirst.com/mickey), Damien Hirst


***


[[images/mickey.png]]