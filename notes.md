*Pourquoi le résultat du défi 1b change quand on redimensionne la fenêtre ?*

Le pseudo-élément CSS ::first-line applique la décoration à la première ligne d'un élément. La quantité de texte sur la première ligne dépend de nombreux facteurs, comme la largeur des éléments ou du document, mais aussi de la taille du texte.

*Un pseudo-élément ::before est-il lisible par un lecteur d'écran ? Qu'est-ce que ça implique pour ce qu'on y met ?*

Il est déconseillé d'utiliser un pseudo-élément ::before pour ajouter du contenu, car ce n'est pas toujours accessible de manière fiable aux lecteurs d'écran.
Il est généralement utilisé pour ajouter du contenu esthétique à un élément via la propriété CSS `content`. 