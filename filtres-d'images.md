## Brief

En ce basant sur l'image fournie et le code ci-dessous, concevoir un filtre pour transformer l'image.

```python
file = open("samples/lena512bw.data", "rb")
data2 = []
with file:
    data = file.read()
    for byte in data:
        if byte > 128:
            data2.append(255)
        else:
            data2.append(0)

out = bytes(data2)

file = open("threshold.data", "wb")
file.write(out)
```
