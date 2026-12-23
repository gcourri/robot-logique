# Robot logique

Un jeu de logique minimaliste en une seule page HTML : on programme un robot avec des flèches
(avancer, pivoter à gauche, pivoter à droite), des fonctions F1 à F3 et des conditions de couleur
pour atteindre toutes les étoiles du plateau.

**Jouer : https://gcourri.github.io/robot-logique/** (ou ouvrir `index.html` dans un navigateur)

## Progression des niveaux

0. Premier pas
1. Boucle infinie — une fonction qui s'appelle elle-même
2. Répéter un motif
3. Tant que — tourner sur le jaune
4. Plusieurs conditions — jaune et violet
5. Appel conditionnel — appeler une fonction seulement sur une couleur
6. Si … alors — demi-tours gérés par des fonctions
7. Boucles imbriquées
8. Récursivité — revenir au départ grâce à la pile d'appels
9. Récursivité sur plusieurs branches
10. Récursivité — revenir deux fois plus loin
11. Récursivité en arbre (parcours en profondeur)

## Règles

- ↑ avance, ← → pivotent sur place.
- F1 F2 F3 sont trois fonctions ; le programme démarre dans F1.
- Une instruction colorée ne s'exécute que si le robot est sur une case de cette couleur (blanc, jaune, violet).
- Glisser-déposer ou clic : choisis une case du programme, puis une instruction ou une condition.
- La liste sous le bouton ▶ montre en direct les instructions en attente.
