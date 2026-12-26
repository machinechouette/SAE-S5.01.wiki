# Cyberdeck – SAÉ S5.01

Escape game narratif en solo, joué directement sur un cyberdeck fabriqué à partir d'objets récupérés (Raspberry Pi 3, carte Arduino/ESP32, manette Xbox 360, jouets détournés). Le joueur incarne Hedy et doit réparer le deck de Lucy en 20 minutes, avant qu'une mise à jour forcée d'Arasaka n'efface tout. Le projet aborde le réemploi, l'open source, la vie privée et la place des femmes dans l'informatique.

Projet réalisé pour la JPO par l'équipe : Maïssane, Tiago, Abdellah, Reda et Apollinaire.

## Par où commencer

| Je veux… | Page |
|---|---|
| Lancer le jeu sur mon ordinateur | [[Installation et lancement]] |
| Comprendre comment le projet est construit | [[Architecture]] |
| Connaître les routes de l'API et les messages MQTT / WebSocket | [[API et messages]] |
| Voir les énigmes et leur avancement | [[Modules du jeu]] |
| Lancer les tests | [[Tests]] |
| Installer le jeu sur le Raspberry Pi | [[Déploiement Raspberry Pi]] |
| Voir les rôles, les jalons et le planning (Gantt) | [[Organisation et planning]] |
| Lire les comptes rendus de la semaine | [[Comptes rendus]] |

## Stack

- **Frontend :** React + TypeScript (Vite), en français et en anglais, affiché en plein écran dans Chromium en mode kiosque
- **Backend :** Python (FastAPI), API REST + WebSocket, moteur de jeu en machine à états
- **Matériel :** carte Arduino/ESP32 reliée en MQTT (Mosquitto), balance HX711, LED
- **Données :** SQLite
- **Tests :** pytest (backend), Vitest et React Testing Library (frontend)

## Jalons

| Jalon | Date | État |
|---|---|---|
| Jalon 1 – Conception | fin septembre | terminé |
| Jalon 2 – Prototype (MVP) | mi-novembre | terminé |
| Jalon 3 – Beta | mi-janvier | en cours |
| Jalon 4 – JPO | mi-février | à venir |

Le suivi des tâches se fait dans les [issues](https://github.com/machinechouette/SAE-S5.01/issues) et les [milestones](https://github.com/machinechouette/SAE-S5.01/milestones). La source de référence du jeu est le [GDD](https://github.com/machinechouette/SAE-S5.01/blob/main/GDD.md).

