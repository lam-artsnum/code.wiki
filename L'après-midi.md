#Intro
+ [Time Remap](https://vimeo.com/7878518)
+ [An Informal Catalogue of Slit-Scan Video Artworks and Research](http://www.flong.com/texts/lists/slit_scan/)
+ Rappel sur les librairies

```Processing
import processing.video.*;
  Capture myCap;
  int X=0;
  void setup() {
    myCap = new Capture(this, 320, 240);
    myCap.start();  
    size(600, 240);
  }
  void draw() {
    if (myCap.available()) {
      myCap.read();
      myCap.loadPixels();
      copy(myCap, (myCap.width/2), 0, 1, myCap.height, (X++%width), 0, 1, height);
    }
  }
```

[[images/car-trip.jpg]]
Jacques-Henri Lartigue    
Car Trip, Papa at 80 Kilometers an Hour (1913)


###Boucles
+ [Les boucles](https://fr.flossmanuals.net/processing/les-repetitions/) (for, while..), à partir du damier
+ Interactivité (mouseX, mouseY, mousePressed, keyboard functions, sound, video..)
+ Le texte
+ Les images
+ Les tableaux
+ Les méthodes

###Pour aller plus loin
+ Processing, le code comme outil de création
+ Learning Processing
+ P5js
+ Design génératif
+ Le web
