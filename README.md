# Ai-TP2

# Partie 5 — Représentation Bag of Words (BoW)

## Que représente chaque colonne de la matrice ?
- Chaque colonne correspond à un mot du vocabulaire, et la valeur indique combien de fois ce mot apparaît dans chaque phrase.

## Quelles sont les limites du modèle Bag of Words ?
- Ignore le sens et l’ordre des mots
- Ne gère pas bien les synonymes
- Produit des vecteurs très grands.

## Que perd-on en supprimant l’ordre des mots ?
- On perd le contexte grammatical et sémantique :

# Partie 6 — Représentation TF-IDF

## Différence principale entre BoW et TF-IDF :

- BoW compte les mots (fréquence brute)
- TF-IDF pondère les mots selon leur importance dans le corpus

## Pourquoi les mots très fréquents ont-ils souvent un poids faible ?

- Parce qu’ils n’apportent pas de sens spécifique au document

## Exemple où TF-IDF est plus utile que BoW :

- Quand on veut classifier des articles ou emails par sujet.
