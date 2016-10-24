[![Bitop](https://i.ytimg.com/vi/8EMDXTQxPUY/maxresdefault.jpg)](http://0xa.kuri.mu/2011/10/09/bitop-videos/)

## Brief

Concevoir sur papier quadrillé un motif noir et blanc uniquement. Décrire la logique de votre [[algorithme]] pour recréer ce motif. Lorsque vous êtes satisfait, le retranscrire en code à l'aide du gabarit ci-dessous.


```python
#! /usr/bin/env python2
# -*- coding: utf-8 -*-


data = []    # la liste dans laquelle nous allons stocker les valeurs
width = 128  # la largeur de notre image, en pixels
height = 128 # la hauteur de notre image, en pixels

# On boucle en largeur et en hauteur
for i in range(width * height):
    data.append(i % 256)  # La valeur du pixel au modulo du numéro de pixel

out = bytes(bytearray(data))  # On transforme les nombres entiers en leur représentation binaire
file = open("out.data", "wb")  # On ouvre un fichier en écriture (mode binaire)
file.write(out)  # On écrit le tout dans le fichier
```

Pour directement écrire un fichier image

```python
#! /usr/bin/env python2
# -*- coding: utf-8 -*-

from struct import pack  # On importe le sous-module pack du module struct

data = []    # la liste dans laquelle nous allons stocker les valeurs
width = 128  # la largeur de notre image, en pixels
height = 128 # la hauteur de notre image, en pixels

# On génère le header
header = pack("<BBBHHBHHHHBB", 0, 0, 3, 0, 0, 8, 0, 0, width, height, 8, 0)


# On boucle en largeur et en hauteur
for i in range(width * height):
    data.append(i % 256)  # La valeur du pixel au modulo du numéro de pixel

out = bytes(bytearray(data))  # On transforme les nombres entiers en leur représentation binaire
file = open("out.tga", "wb")  # On ouvre un fichier en écriture (mode binaire)
file.write(header)  # On ércit le Header
file.write(out)  # On écrit le tout dans le fichier
```

Lorsque vous êtes satisfait (ou blasé), on passe à la couleur.


## À voir aussi

* [Raw image](https://pzwiki.wdka.nl/mediadesign/Raw_image)