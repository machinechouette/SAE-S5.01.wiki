| Méthode | Route | Rôle |
|---|---|---|
| POST | `/api/game/start` | Lancer une partie, ou reprendre la partie en pause |
| POST | `/api/game/new` | Nouvelle partie depuis l'accueil quand une partie est en pause |
| POST | `/api/game/home` | Retour à l'accueil : la partie est mise en pause (chrono figé, progression gardée) |
| GET | `/api/game/state` | État de la partie |
| POST | `/api/game/module` | Ouvrir le module suivant |
| POST | `/api/game/weight` | Poids de la balance (module 2) : `{"poids": 12.0, "stable": true}`, même nom qu'en MQTT |
| POST | `/api/game/controls` | Séquence de la manette (module 1) |
| POST | `/api/game/message` | Message déchiffré (module 3) |
| POST | `/api/game/password` | Mot de passe final |
| POST | `/api/game/hint?lang=fr` | Demander un indice, dans la langue choisie (`fr` ou `en`) |
| POST | `/api/game/choice` | Choix éthique |
| POST | `/api/game/hopper` | Écran Grace Hopper |
| POST | `/api/admin/reset` | Remise à zéro |
| WS | `/ws` | État + chrono en temps réel |

Topics MQTT : `cyberdeck/module2/poids` (carte → backend), `cyberdeck/feedback` (backend → LED).

## État de la partie

Envoyé par `GET /api/game/state`, par toutes les routes de jeu et en temps réel par le WebSocket (`{"event": "state", "data": ...}`) :

```json
{
  "phase": "HUB",
  "remaining_s": 1103.5,
  "modules": {"1": "repaired", "2": "active", "3": "locked", "4": "locked", "5": "locked"},
  "answers_left": 2,
  "paused": false,
  "active_modules": ["1", "2", "3", "4"]
}
```

- `paused` : vrai sur l'accueil quand le joueur est revenu en arrière pendant une partie (boutons CONTINUER / NOUVELLE PARTIE).
- `active_modules` : modules en jeu ; le frontend n'affiche que ceux-là (le module 5 n'est pas encore actif).

Autres événements du WebSocket : `{"event": "weight", "data": {"poids": 12.0, "stable": true}}` (poids en direct) et `{"event": "usb", "data": {"label": ..., "fichiers": [...]}}` (clé branchée).

Le MQTT se reconnecte tout seul si Mosquitto démarre après le backend ou redémarre (essai toutes les 1 à 10 s).