Lorsque vous créez et sauvez un sketch Processing, Processing vous crée un dossier (portant le nom que vous avez donné à votre sketch) dnas le répertoire "Processing", lui-même dans le répertoire "Documents". Pour pouvoir être joué, votre sketch doit être sauvé à cet endroit. Ceci ne vous empêche pas de le déplacer en fin de journée (voir ci-dessous)

##Remise de vos travaux
+ Créez un dossier dans votre dossier "Documents".
+ Nommez votre dossier comme suit: nom_prenom_atelier
+ n'utilisez pas d'espace, d'accents ou de caractères spéciaux dans vos noms de fichiers ou de dossiers.
+ En fin de journée (ou en cours de journée lorsqu'un travail est terminé), déplacez tous vos fichiers vers ce répertoire. C'est celui-là que nous reprendrons.

#En PNG (bitmap)

Il existe différentes façon d'exporter une image. La fonction "save" est la plus simple à mettre en oeuvre. Veillez cependant à la placer au bon endroit dans votre sketch. Ce que vous dessinez après la commande ne sera pas exporté.

`save("diagonal.tif");`

Vosu pouvez également conditionner l'export d'une image, à une pression sur la barre d'espace par exemple. Ceci peut vous permettre de ne pas multiplier les fichiers inutiles. 

`if (keyPressed) {
save("diagonal.png");
}`

https://processing.org/reference/keyPressed.html

Attention: cette dernière façon de faire ne fonctionnera que si la condition peut être vérifiée et qu'une boucle est donc active..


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

#Au format PDF (vectoriel)

L'export en PDF nécessite une opération supplémentaire, à savoir l'importation d'une librairie dans votre sketch.
Le PDF étant un format vectoriel, il aura l'avantage de pouvoir être exploité et retravaillé directement dans un logiciel de dessin vectoriel tels Illustrator ou Inkscape.

Les différentes façons d'enregistrer vos images sont détaillées, très clairement ici:
https://processing.org:8443/reference/libraries/pdf/index.html
 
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