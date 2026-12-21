# Robot logique

Un jeu de logique minimaliste en une seule page HTML : on programme un robot avec des flèches
(avancer, pivoter à gauche, pivoter à droite), des fonctions F1 à F3 et des conditions de couleur
pour ramasser tous les points du plateau.

**Jouer : https://gcourri.github.io/robot-logique/** (ou ouvrir `index.html` dans un navigateur)

## Progression des niveaux

1. Boucle infinie — une fonction qui s'appelle elle-même
2. Répéter un motif
3. Tant que — avancer tant que la case est blanche, tourner sur le rouge
4. Plusieurs conditions — rouge et bleu
5. Appel conditionnel — appeler une fonction seulement sur une couleur
6. Si … alors — demi-tours gérés par des fonctions
7. Boucles imbriquées
8. Récursivité — revenir au départ en « comptant » grâce à la pile d'appels
9. Récursivité — la même idée sur plusieurs branches
10. Récursivité — revenir deux fois plus loin
11. Récursivité en arbre — explorer un arbre entier (parcours en profondeur)

Chaque niveau propose des indices progressifs, puis la solution.

## Règles

- Le programme démarre dans F1 ; appeler une fonction exécute ses instructions puis revient à la suite.
- Une instruction colorée ne s'exécute que si le robot est sur une case de cette couleur.
- Le nombre de cases par fonction est limité : impossible d'écrire le chemin pas à pas.
