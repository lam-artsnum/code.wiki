

# code.weweb.be

## [Formulaire](https://docs.google.com/forms/d/e/1FAIpQLScBFk_Z1yDa5Vd-8_4YAzyY6zr3lOHuOYgCd5Zxl_HdRhOyNg/viewform)

> "Drawing is a verb"   
> [Richard Serra](http://www.moma.org/explore/inside_out/2011/10/20/to-collect)

Le workshop est organisé sur une journée et vise à **vous familiariser** avec le code à travers une série d'explorations visuelles.   
Sur base de quelques propositions simples, vous serez amenés à formuler et structurer vos idées de façon à pouvoir les développer d'une façon nouvelle, grâce à la programmation.   
Au delà de cette familiarisation au code, vous aurez à l'issue du workshop une idée claire sur les **méthodes** à mettre en œuvre et les **ressources** à votre disposition pour poursuivre le travail de façon autonome.   

Cette première approche du code, laboratoire et expérimentale, se fera à l'aide de [Processing](https://www.processing.org/), logiciel libre, créé par des artistes, pour des artistes, dans les champs pédagogique et visuel.   
Très visuel lui-même, Processing permet d'entrer facilement dans les **logiques d'un algorithme** et d'en comprendre les fonctions de base (variables, boucles, conditions, fonctions, listes..) 

Manipulation et la génération de textes, traitement de vidéos en temps réel, design génératif, pilotage de machines, gestion d'installations interactives, génération de pages web à la volée ou de motifs, impression 3D, création d'outils de dessin ou de manipulation d'images bitmap, son, création de fontes, traitement de données...   
[Tous ces procédés](https://processing.org/reference/libraries/) et domaines sont susceptibles de faire appel à des compétences, même basiques, en matière de code, et peuvent être servis par un logiciel comme Processing.
  
Notre souhait est que cette journée puisse être, pour tous, une porte ouverte vers de **nouvelles possibilités**, et puisse enrichir votre travail et votre démarche personnelle, vous amenant à une **plus grande autonomie**, à la fois technique et artistique.

Il est important de noter que **ce workshop s'adresse à tous** les étudiants de B1, quelque soit leur option, ou leur niveau de connaissance en la matière. Il a été conçu comme tel.

![Sol LeWitt](https://mc560.files.wordpress.com/2016/08/lewitt.jpg)

> Aymeraude

```Processing
int xPoints[] = new int [50];
int yPoints[] = new int [50];

void setup() {
  size(800,600);
  background(255);
  frameRate(1);
  strokeWeight(0.4);
  smooth();
}
void draw() {
  background(255);
  for (int i=0; i<50; i++) {
    xPoints[i] = int(random(20,width-20));
    yPoints[i] = int(random(20,height-20));
    for (int j=0; j<i; j++) {
      line(xPoints[i], yPoints[i], xPoints[j],yPoints[j]);
    }
  }
}
```