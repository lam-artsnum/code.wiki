## Python

Python est un langage de programmation généraliste. À la différence d'autres langages de programmation qui laissent aux programmeurs la liberté de choisir un style de code de leur choix, python se veut assez stricte. L'idée de son créateur est de favoriser la clarté. 

### Le zen de Python

Voici la philosophie du langage:

> Beautiful is better than ugly.  
> Explicit is better than implicit.  
> Simple is better than complex.  
> Complex is better than complicated.  
> Flat is better than nested.  
> Sparse is better than dense.  
> Readability counts.  
> Special cases aren't special enough to break the rules.  
> Although practicality beats purity.  
> Errors should never pass silently.  
> Unless explicitly silenced.  
> In the face of ambiguity, refuse the temptation to guess.  
> There should be one-- and preferably only one --obvious way to do it.  
> Although that way may not be obvious at first unless you're Dutch.  
> Now is better than never.  
> Although never is often better than *right* now.  
> If the implementation is hard to explain, it's a bad idea.  
> If the implementation is easy to explain, it may be a good idea.  
> Namespaces are one honking great idea -- let's do more of those!  

### Utilisation de python

#### Hello world

Voici comment afficher les mots "Hello world" en python:

[![asciicast](https://asciinema.org/a/6cx1dxigv0ezhrx1ifqfm3num.png)](https://asciinema.org/a/6cx1dxigv0ezhrx1ifqfm3num)

#### Variables

Comme en math, il est possible d'assigner à une valeur arbitraire à un symbole.

[![asciicast](https://asciinema.org/a/4kmopn5rygpjq96zs84zidn7z.png)](https://asciinema.org/a/4kmopn5rygpjq96zs84zidn7z)

#### Types

Différents types existent. En voici trois basics:

[![asciicast](https://asciinema.org/a/7ywv87mvlcvt5dcmzvzafzk53.png)](https://asciinema.org/a/7ywv87mvlcvt5dcmzvzafzk53)


Les types ne sont pas forcément compatibles:

[![asciicast](https://asciinema.org/a/0mp1fxf2cd8qh31orjrezm8w6.png)](https://asciinema.org/a/0mp1fxf2cd8qh31orjrezm8w6)

#### Un type particulier: la liste

```python
# Créer un liste avec pour valeurs `1`, `2` et `3`
ma_liste = [1, 2, 3]

# Faire la somme des valeurs de la liste
somme = sum(ma_liste)

# Ajouter la valeur `5` à la liste
ma_liste.append(5)

# Ajouter les valeurs `4` et `5` à la liste
ma_liste.extend([4, 5])

# compter le nombre de fois que la liste comporte la valeur `1`
ma_liste.count(1)

# Supprimer la première occurrence de la valeur `5` de la liste
ma_liste.remove(5)

# Inverser la liste
ma_liste.reverse()

# Classer (par ordre alphanumérique) la liste
ma_liste = sorted(ma_liste)
```

[![asciicast](https://asciinema.org/a/33cg5nqzk1fylf14v7qb8231g.png)](https://asciinema.org/a/33cg5nqzk1fylf14v7qb8231g)

#### Index de liste

[![asciicast](https://asciinema.org/a/55g8ftbde4xajg7t7uwr29es6.png)](https://asciinema.org/a/55g8ftbde4xajg7t7uwr29es6)

#### boucles

[![asciicast](https://asciinema.org/a/3lukuyb4ccy16gl16p2z94ckd.png)](https://asciinema.org/a/3lukuyb4ccy16gl16p2z94ckd)