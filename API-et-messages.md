### Page « API et messages » – contenu de départ

| Méthode | Route | Rôle |
|---|---|---|
| POST | `/api/game/start` | Lancer une partie |
| GET | `/api/game/state` | État de la partie |
| POST | `/api/game/module` | Ouvrir le module suivant |
| POST | `/api/game/weight` | Poids de la balance (module 2) |
| POST | `/api/game/controls` | Séquence de la manette (module 1) |
| POST | `/api/game/message` | Message déchiffré (module 3) |
| POST | `/api/game/password` | Mot de passe final |
| POST | `/api/game/hint` | Demander un indice |
| POST | `/api/game/choice` | Choix éthique |
| POST | `/api/game/hopper` | Écran Grace Hopper |
| POST | `/api/admin/reset` | Remise à zéro |
| WS | `/ws` | État + chrono en temps réel |

Topics MQTT : `cyberdeck/module2/poids` (carte → backend), `cyberdeck/feedback` (backend → LED).