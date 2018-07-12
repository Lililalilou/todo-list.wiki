    Un audit de performance a été réalisé pour le site suivant : http://todolistme.net/ et l’analyse en profondeur du dispositif technique repose principalement sur le rapport généré pour la page d’accueil du site (mobile et desktop) par l’outil Lighthouse de la console de développement des navigateur Chrome.

## Performance

    Les indicateurs montrent que le niveau de performance du site est moyen et que la page d’accueil ne présente pas une optimisation satisfaisante, en raison de certaines ressources (CSS) qui bloquent l’affichage (constituent un SPOF, Single Point Of Failure). Fort heureusement, le contenu visible est affiché en priorité. Si le temps de réponse du serveur pour les inputs est bon, le délai de chargement est trop long. En terme de diagnostic, la taille des ressources (notamment JavaScript) est également problématique dans la mesure où les fichiers ne sont pas minifiés ou compressés. Dans la même veine, pour les images, le format de fichier choisi ne permet pas une compression optimale. D’autre part, il apparaît que la mise en cache du navigateur est insuffisamment exploitée pour les éléments statiques.

## Progressive app

    Selon les critères de la Progressive Web App Checklist, le site ne serait ni rapide, ni attrayant et encore moins fiable. Il n’a pas de « service worker » d’enregistré donc il ne fonctionne pas offline. Il est surtout vulnérable sur le plan de la sécurité en l’absence de protocole https.

## Accessibilité

    Au niveau de l’accessibilité, la lisibilité est affectée par le faible contraste des couleurs. Aussi, comme certains contenus ne sont pas décrits (images sans titre, champs de formulaire sans étiquette), ils ne peuvent être facilement compris par les outils d’assistance technologique. Néanmoins, certaines bonnes pratiques sont suivies : les liens ont des titres cohérents, les tableaux définissent une balise th et la structure des listes est telle qu’elles peuvent être annoncées par des liseuses d’écran.

## SEO global

    Quant au SEO, si le site n’est pas « mobile friendly » (absence de définition de viewport, contenu plus large que l’écran et texte trop petit pour une adaptabilité mobile), d’autres critères pour le référencement sont remplis, avec la balise head qui contient notamment un titre, une description et des mots-clés.


    Le site concurrent se distingue de notre application par la multiplicité de fonctionnalités : on peut trier les items, créer de nouvelles listes et catégories, drag et dropper les items, associer un item à une date butoir etc.


    En vue d’un éventuel « scaling » de notre application, il faudrait faire un effort sur le SEO, parce qu’il manque les meta tags : viewport et description. Aussi, comme le site concurrent, il faudrait accentuer le contraste de couleurs ainsi que s’assurer de décrire les contenus de manière appropriée.
