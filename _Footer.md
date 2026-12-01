# Cyberdeck – Escape Game numérique (SAÉ S5.01)

> *Le seul escape game où tu découvres ce qu'est un cyberdeck… en jouant directement sur l'un d'eux.*

Projet réalisé en méthode agile dans le cadre de la **SAÉ S5.01 – Développement avancé** (BUT Informatique, 3e année). Le thème imposé est un escape game qui intègre une dimension éthique, écologique ou durable, en lien avec la ressource **R5.A.13 – Économie durable et numérique**.

## Le jeu en bref

Le joueur incarne **Hedy**, qui retrouve un cyberdeck abandonné, construit par **Lucy** à partir d'objets récupérés. Dès que le deck s'allume, une mise à jour forcée de la méga-corporation **Arasaka** commence à se télécharger. Le joueur a **20 minutes** pour réparer les modules du deck avant qu'elle ne s'installe et efface tout.

- **Joueur :** une personne, aidée par les spectateurs
- **Public :** visiteurs de la JPO, lycéens et étudiants (15-25 ans), sans connaissances techniques
- **Durée :** 10 à 20 minutes
- **Valeurs abordées :** réemploi, open source, vie privée, place des femmes dans l'informatique

## Le support

Le jeu tourne sur un vrai cyberdeck : un **Raspberry Pi 3** dans un boîtier fait de jouets récupérés, une **manette Xbox 360**, une **balance connectée** (carte Arduino / ESP32), des **clés USB** et des **cartes imprimées**.

## Stack technique

| Couche | Technologie |
|---|---|
| Frontend | React 19 + TypeScript + Vite (Chromium en mode kiosque) |
| Backend | Python, FastAPI (API REST + WebSocket) |
| Message broker | Mosquitto (MQTT) |
| Base de données | SQLite (en cours) |
| Microcontrôleur | Arduino MKR WiFi 1010 / ESP32 |
| Machine | Raspberry Pi 3 |

## L'équipe (groupe 303-304)

| Membre | Garant(e) de | Backup de |
|---|---|---|
| Maïssane PERITO | IoT / capteurs, documentation, gestion de projet | Frontend, tests |
| Abdellah HANTOUTE | Backend | Architecture distribuée |
| Reda BOUKHIMA | Architecture distribuée (API / MQTT) | Backend, base de données |
| Apollinaire DUMEZ | Base de données | Gestion de projet |
| Tiago PEREIRA DE BARROS | Frontend, tests / qualité | IoT, documentation |

Enseignants référents : Jérôme Fessy, Laurent Guitignano.

## Pages du Wiki

- [[Installation et lancement]] : lancer le jeu sur sa machine
- [[Architecture]] : comment les composants communiquent
- [[API et messages]] : routes REST, WebSocket, topics MQTT
- [[Modules du jeu]] : les énigmes, le scénario, les fins
- [[Tests]] : lancer et écrire les tests
- [[Déploiement Raspberry Pi]] : installer le jeu sur le cyberdeck
- [[Organisation et planning]] : rôles, jalons, Gantt, outils
- [[Comptes rendus]] : CRA hebdomadaires de chaque membre

Documents de référence dans le dépôt : `README.md` et `GDD.md` (Game Design Document).
