# Modules du jeu

Source : `GDD.md`, sections 2 et 3. Cette page résume les énigmes et l'état de leur développement.

## La boucle de jeu

> Examiner un module en panne → trouver un indice (fragment du journal de Lucy) → résoudre l'énigme (à l'écran et/ou physiquement) → module réparé → un morceau du message de Lucy se révèle.

- **Progression linéaire :** les modules se réparent dans un ordre fixe, chacun débloque le suivant.
- **Difficulté croissante :** les premiers modules sont guidés, les derniers demandent de combiner plusieurs indices.
- **Chrono :** 20 minutes, affiché comme la barre de progression de la mise à jour forcée.
- **Indices :** léger, puis précis, puis la réponse. La réponse n'est disponible que **2 fois par partie**.
- **Pas de score :** l'objectif est l'expérience, pas la compétition.

## Les modules

| # | Module | Énigme | Interaction | Valeur abordée | État |
|---|---|---|---|---|---|
| 1 | **Contrôles** | Un jeu de mémoire : le deck affiche une séquence de couleurs, de plus en plus longue, à reproduire sur la manette (A vert, B rouge, X bleu, Y jaune) | Manette Xbox 360 | Détourner des objets plutôt que racheter | ✅ Jouable |
| 2 | **Capteurs** | Des couleurs associées à des nombres permettent de calculer le poids à atteindre. Le joueur pose les bonnes perles sur la balance, et le poids doit rester bon pendant 2 s | Balance connectée (carte + HX711) | Comprendre et maîtriser son matériel | ✅ Jouable (simulateur) |
| 3 | **Données** | Plusieurs clés USB, une seule contient le fichier de Lucy : un message codé qui, une fois déchiffré, indique où trouver les cartes de l'étape suivante | Clés USB + saisie à l'écran | Vie privée, protection des données | ✅ Jouable |
| 4 | **Système** | Des cartes de composants d'ordinateur (processeur, RAM, stockage…) portent des fragments d'indice. Le joueur les réassemble pour trouver le code final, qui stoppe la mise à jour | Cartes + saisie à l'écran | Open source, garder le contrôle de ses technologies | 🟡 En cours |
| 5 | *À définir* | – | – | – | ❌ Pas encore défini |

### À trancher en équipe

- **Module 4 :** le GDD parle d'un **code à 6 chiffres**, mais le code attend le **mot de passe** `HOPPER` (le nom de Grace Hopper, comme dans le scénario).
- **Module 5 :** le moteur prévoit 5 modules, mais le tableau des énigmes du GDD n'en décrit que 4.
- **Module « Alimentation » (câbles) :** il apparaît encore dans les sections 3.2 et 4.3 du GDD, mais plus dans le tableau des énigmes. Le module 5 pourrait être celui-ci.

## Le scénario

**Lucy** est une créatrice de cyberdecks. Elle a construit un deck à partir d'objets récupérés, pour libérer les utilisateurs des appareils fermés : mises à jour imposées, données collectées, obsolescence programmée. Quand **Arasaka**, une méga-corporation, a voulu en faire un produit fermé vendu en série, Lucy a démonté son deck en modules et en a caché les accès. Elle a protégé le dernier module avec le nom de la pionnière qui l'a inspirée : **Grace Hopper**.

Le joueur incarne **Hedy**, qui retrouve ce deck abandonné. Dès qu'il s'allume, la mise à jour forcée d'Arasaka commence à se télécharger. Chaque module réparé révèle un fragment du message de Lucy.

## Les fins

Une fois le dernier module réparé, la mise à jour est stoppée. Arasaka propose alors sa mise à jour « Premium » : le deck sera plus rapide et n'aura plus jamais besoin d'être réparé.

| Fin | Déclencheur | Ce que voit le joueur |
|---|---|---|
| **Deck libre** | Refuser la mise à jour | Le message complet de Lucy, un manifeste pour une technologie réparable, ouverte et respectueuse de la vie privée |
| **Deck fermé** | Accepter la mise à jour | Les conséquences : données revendues, réparation impossible, appareil programmé pour être remplacé |
| **Défaite** | Le chrono est écoulé | La mise à jour s'installe et efface le deck. Un écran explique quand même ce que le joueur aurait découvert |

Dans tous les cas, la partie se termine par l'écran **« Qui était la vraie Grace Hopper ? »**, puis une courte explication de ce qu'est un vrai cyberdeck.

## Les enjeux éthiques et durables

1. **Le support :** le cyberdeck est lui-même un acte de réemploi (Raspberry Pi 3, vieux jouets, manettes détournées).
2. **Les mécaniques :** chaque module est lié à une valeur (voir le tableau des modules).
3. **Le dénouement :** le choix final oblige le joueur à se positionner entre confort et liberté.

Le jeu met aussi en avant **la place des femmes dans l'informatique** : Lucy, Hedy, et l'hommage à Grace Hopper. Il rejoint les thèmes de R5.A.13 : obsolescence programmée, impact de la production en série, sobriété numérique.
