# Learn2Slither

Agent d'apprentissage par renforcement qui apprend à jouer à Snake par
Q-learning tabulaire, sans aucune règle de déplacement codée en dur : le serpent
ne connaît que ce qu'il « voit » dans les quatre directions et les récompenses
qu'il reçoit.

Projet réalisé dans le cadre du cursus 42, en Python avec Pygame pour la
visualisation.

![Learn2Slither](src/Learn2Slither.gif)

## Le jeu

- Plateau de 10 × 10 cases.
- Le serpent démarre avec une tête et deux segments de corps.
- Deux pommes vertes font grandir le serpent, une pomme rouge le fait rétrécir
  (et le tue s'il n'a plus de corps).
- La partie est gagnée à une longueur de 10 ; elle s'arrête aussi en cas de
  collision avec un mur ou avec le corps, ou après 300 pas.

## Comment l'agent apprend

### Vision et état

L'agent ne voit pas tout le plateau : uniquement la croix formée par sa ligne
et sa colonne. Son état est un tuple de quatre symboles, un par direction
(Nord, Sud, Ouest, Est), qui indique le premier élément rencontré dans cette
direction :

| Symbole | Signification |
|---|---|
| `G` | une pomme verte |
| `R` | une pomme rouge |
| `D` | un danger (segment du corps, ou mur immédiatement adjacent) |
| `0` | rien de notable jusqu'au bord |

La distance à l'objet n'est volontairement pas encodée : l'état reste compact,
ce qui permet à la Q-table de converger en un nombre raisonnable de sessions,
au prix d'une perception grossière (voir « Limites »).

### Q-learning

- Actions : Nord, Sud, Est, Ouest.
- Choix d'action epsilon-greedy : epsilon démarre à 1,0 (exploration totale),
  décroît d'un facteur 0,999 à chaque session, avec un plancher à 0,01.
- Taux d'apprentissage alpha = 1,0 ; facteur d'actualisation gamma = 0,7.
- La Q-table est un dictionnaire état → valeurs des quatre actions, sauvegardée
  et rechargeable en JSON avec les hyperparamètres (epsilon, alpha, gamma).

### Récompenses

| Événement | Récompense |
|---|---|
| Manger une pomme verte | +100 |
| Manger une pomme rouge | −50 |
| Chaque pas | −10 |
| Collision avec un mur | −100 |
| Collision avec son propre corps | −150 |

La pénalité à chaque pas pousse l'agent à aller droit au but plutôt qu'à
tourner en rond en attendant.

## Lancer le projet

Prérequis : Python 3 et Pygame.

```bash
pip install pygame
git clone https://github.com/Nisalmon/Learn2Slither.git
cd Learn2Slither
```

Entraîner un agent sur 1 000 sessions, sans affichage, et sauvegarder le modèle :

```bash
python3 game.py -session 1000 -visual off -save models/mon_modele.json
```

Regarder un modèle entraîné jouer, sans qu'il continue d'apprendre :

```bash
python3 game.py -session 10 -visual on -load models/100000sess.json -dontlearn
```

Options disponibles :

| Option | Effet |
|---|---|
| `-session N` | nombre de parties à jouer (défaut : 1) |
| `-visual on/off` | affichage Pygame ou mode console (défaut : `on`) |
| `-dontlearn` | gèle l'apprentissage (évaluation pure) |
| `-save CHEMIN` | sauvegarde la Q-table en JSON à la fin |
| `-load CHEMIN` | charge une Q-table existante |
| `-step-by-step` | avance pas à pas (touche Entrée) |

À la fin d'une exécution, le programme affiche la longueur moyenne et maximale
atteinte, le nombre de parties ayant atteint la longueur 10 et la durée de vie
moyenne en pas.

## Résultats

```bash
python3 game.py -session 100 -visual off -load models/100000sess.json -dontlearn
```

| Modèle | Sessions d'entraînement | Longueur moyenne | Longueur max | Parties ≥ 10 | Durée de vie moyenne |
|---|---|---|---|---|---|
| `100000sess.json` | `100 parties` | `8.33` | `10` | `62/100` | `73.73` |

Le dossier `models/` contient des Q-tables sauvegardées à différents stades
d'entraînement, de 1 à 100 000 sessions, ce qui permet de comparer le
comportement de l'agent avant et après apprentissage.

## Structure du code

| Fichier | Rôle |
|---|---|
| `agent.py` | l'agent Q-learning : vision, état, choix d'action, mise à jour de la Q-table, sauvegarde/chargement JSON |
| `game.py` | le jeu Snake, les boucles d'entraînement (visuelle, console, pas à pas) et les statistiques de fin |
| `parse_arg.py` | les options de ligne de commande |
| `models/` | Q-tables entraînées, au format JSON |

## Limites et pistes d'amélioration

- L'état ne contient pas la distance aux objets : l'agent sait qu'une pomme est
  au nord, mais pas si elle est à une ou à huit cases. Ajouter la distance
  enrichirait la perception, mais multiplierait la taille de l'espace d'états.
- Alpha = 1,0 signifie que chaque nouvelle expérience écrase entièrement
  l'ancienne valeur : l'apprentissage est rapide mais instable en fin
  d'entraînement. Un alpha décroissant serait plus propre.
- La vision en croix rend certains pièges invisibles (un couloir fermé par le
  corps hors de la ligne et de la colonne n'est pas perçu).

---
