# PY2‐2 

## Les générateurs



### Qu'est ce qu'un générateur?
Un générateur est une méthode efficace pour gérer de grands ensembles de données en programmation, en optimisant l'utilisation de la mémoire. Contrairement à une structure classique qui stocke toutes les données en mémoire, un générateur produit les éléments un par un, au fur et à mesure qu'ils sont demandés, en suivant une logique interne. Par exemple, la fonction range() est un générateur couramment utilisé. Elle génère une séquence de nombres selon des paramètres définis (début, pas, fin), sans charger toute la séquence en mémoire, ce qui la rend particulièrement adaptée pour traiter des séquences étendues.

### Qu'est ce que le yield?

Une utilisation plus avancée des générateurs repose sur le mot-clé yield, qui permet de créer des fonctions génératrices. Ces fonctions renvoient un élément à la fois, plutôt que de retourner un ensemble complet. Par exemple, pour générer une série de multiples de 7, il est possible d’utiliser une fonction génératrice qui produit chaque multiple successivement jusqu’à une limite donnée. Cette approche évite de stocker l’ensemble des valeurs dans une liste, réduisant ainsi l’utilisation de la mémoire, puisque seul l’élément courant est conservé en mémoire à chaque étape.
Exemple de code qui utilise yield pour créer des carrés parfait:

```python
def generate_perfect_squares(start, limit):
    for x in range(start, limit):
        if int(x**0.5)**2 == x:
            yield x
for square in generate_perfect_squares(1, 20):
    print(square)
```

***

# PY2‐3 
# Les lambdas
### Qu'est-ce qu'une lambda?

Une fonction lambda est une fonction anonyme définie avec le mot-clé lambda. Contrairement aux fonctions classiques créées avec def, les lambdas sont conçues pour des opérations simples et ponctuelles. Elles sont particulièrement utiles lorsque l'on a besoin d'une fonction temporaire, leur syntaxe compacte étant bien adaptée aux expressions courtes et directes.

### Syntaxe et utilisation
La syntaxe d’une fonction lambda s’écrit ainsi : lambda arguments : expression. Une lambda peut accepter plusieurs arguments, mais elle se limite à une seule expression. Elles sont fréquemment utilisées avec des fonctions telles que map(), filter() et sorted(), permettant d’effectuer des opérations sur des collections de données de manière simple et concise.

Exemple de code utilisant une lambda avec map() pour doubler chaque élément d'une liste :

```python
numbers = [1, 2, 3, 4, 5]
doubled_numbers = list(map(lambda x: x * 2, numbers))
print(doubled_numbers)
```


