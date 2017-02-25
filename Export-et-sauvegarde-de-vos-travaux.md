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

#Au format PDF (vectoriel)

L'export en PDF nécessite une opération supplémentaire, à savoir l'importation d'une librairie dans votre sketch.
Le PDF étant un format vectoriel, il aura l'avantage de pouvoir être exploité et retravaillé directement dans un logiciel de dessin vectoriel tels Illustrator ou Inkscape.

Les différentes façons d'enregistrer vos images sont détaillées, très clairement ici:
https://processing.org:8443/reference/libraries/pdf/index.html