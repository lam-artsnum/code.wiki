Une image c'est:

* Une entête
    * Largeur et hauteur de l'image
    * ordre de l'encodage (RGB, BGR, RGBA)
    * des informations complémentaires (auteur, date et lieu de la prise de vue, etc.)
* Une suite de valeurs numérique

[![Spécification du format de fichier TGA](http://www.codeproject.com/KB/graphics/TargaImage/TargaImage2.png)](http://paulbourke.net/dataformats/tga/)

## Largeur et hauteur

une image de 100px de haut de de 100px de large comporte 100 * 100 pixels, soit 10.000 pixels. Un appareil photo numérique de 6 millions de pixels produit des images de 3000 * 2000 px

## profondeur

[[img/lena_bw.png]]
[[img/lena_grey.jpg]]

* 1 bits
* 8 bits

(À propos de [Lena](http://geekfeminism.wikia.com/wiki/Lena_S%C3%B6derberg%27s_photograph))

## Comment représente t-on les couleurs?

* Binaire
* Hexadecimal
* Decimal

(Demo éditeur hexadecimal)

## canaux

[[img/lena_grey.jpg]]
[[img/lena_rgb.jpg]]

* 1 canal (Niveaux de gris)
* 3 canaux (RVB)
* 4 canaux (CMJN)
* ...

## Lectures

* Alan Kay et Adele Goldberg, [Personal Dynamic Media](http://www.newmediareader.com/book_samples/nmr-26-kay.pdf), 1977
