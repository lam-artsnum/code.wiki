[![Bitop](https://i.ytimg.com/vi/8EMDXTQxPUY/maxresdefault.jpg)](http://0xa.kuri.mu/2011/10/09/bitop-videos/)

## Brief

Concevoir sur papier quadrillé un motif noir et blanc uniquement. Décrire la logique de votre [[algorithme]] pour recréer ce motif. Lorsque vous êtes satisfait, le retranscrire en code à l'aide du gabarit ci-dessous. Note: il est possible de traduire ce code en javascript par cohérence avec le reste du workshop. 

```python
data = []

for i in range(128 * 128):
    data.append(i % 256)

out = bytes(data)
file = open("out2.data", "wb")
file.write(out)
```

Lorsque vous êtes satisfait (ou blasé), on passe à la couleur.
