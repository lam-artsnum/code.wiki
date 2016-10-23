## Se présenter

```bash
echo I am `whoami`. It is `date` and we are on $HOST, in the directory `pwd` | espeak
```

## Quelle heure est-il à Sao Paulo lorsqu'il est 18:47 à Bruxelles?

```bash
TZ=America/Sao_Paulo date "+%F %R (%Z%z)" -d 'TZ="Europe/Brussels" 18:47'
```

## Obtenir le lexique d'un texte

```bash
cat text.txt | tr " " "\n" | sort | uniq
```

## Faire un cadavre exquis de textes

```bash
cat a.txt b.txt c.txt > abc.txt
```

## Faire le top 5 des ses fichiers les plus lourds

```bash
ls -l -S *.* | head -5
```

## Créer un GIF animé des icones du système

```bash
convert /usr/share/pixmaps/*.{png,xpm} /tmp/animated.gif
```

## Créer une liste de lecture randomisée des sons système

```bash
find /usr/share/sounds/ -type f | shuf > /tmp/playlist.list && mplayer -playlist /tmp/playlist.list
```

## Créer une parody de page Wikipédia
    
```bash
wget -k -O /tmp/o.html https://en.wikipedia.org/wiki/BNP_Paribas && sed -i "s/\w\+ing/schtroumpfing/gi" /tmp/o.html
```

## Créer un poème à partir de la mémoire vive de votre ordinateur

```bash
sudo dd if=/dev/mem 2> /dev/null | cat | strings | shuf | head
```

## Classer les commandes par popularité

```bash
history | awk '{print $2}' | sort | uniq -c | sort -rn | head
```

## Liens

* [Commandline Fu](http://www.commandlinefu.com/)