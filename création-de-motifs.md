[![Bitop](https://i.ytimg.com/vi/8EMDXTQxPUY/maxresdefault.jpg)](http://0xa.kuri.mu/2011/10/09/bitop-videos/)

## Brief

Concevoir sur papier quadrillé un motif noir et blanc uniquement. Décrire la logique de votre [[algorithme]] pour recréer ce motif. Lorsque vous êtes satisfait, le retranscrire en code à l'aide du gabarit ci-dessous.


```python
data = []

for i in range(128 * 128):
    data.append(i % 256)

out = bytes(data)
file = open("out2.data", "wb")
file.write(out)
```

Lorsque vous êtes satisfait (ou blasé), on passe à la couleur.


## À voir aussi

* [Raw image](https://pzwiki.wdka.nl/mediadesign/Raw_image)