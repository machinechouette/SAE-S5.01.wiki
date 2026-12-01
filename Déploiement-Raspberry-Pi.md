# Déploiement Raspberry Pi

Garant : Reda. Fichiers dans le dossier `pi/` du dépôt.

Sur le cyberdeck, le Raspberry Pi 3 fait tout tourner : Mosquitto, le backend et le frontend. Au démarrage, Chromium s'ouvre en plein écran (mode kiosque) sur le jeu.

## Principe

- En production, il n'y a **pas de serveur Vite** : le frontend est compilé une fois (`frontend/dist`) et servi directement par le backend sur le port **8000**. C'est plus léger pour le Pi (1 Go de RAM).
- Le backend tourne comme un **service systemd** : il démarre tout seul et redémarre en cas de plantage.
- Mosquitto accepte les connexions de la carte sur le port **1883**.

## Installation

Sur le Raspberry Pi (Raspberry Pi OS), **sans sudo** :

```bash
git clone https://github.com/machinechouette/SAE-S5.01.git
cd SAE-S5.01
./pi/setup.sh
```

Le script `setup.sh` :

| Étape | Action |
|---|---|
| 1 | Installe Mosquitto, Python 3 et curl |
| 2 | Installe Node.js 22 LTS si besoin (requis par Vite 8) |
| 3 | Copie la config Mosquitto (écoute sur `0.0.0.0:1883`) et active le service |
| 4 | Crée un environnement Python (`backend/.venv`) et installe les dépendances |
| 5 | Compile le frontend (`npm ci` puis `npm run build`, mémoire limitée à 512 Mo) |
| 6 | Installe le service `cyberdeck-backend` et le lancement automatique du kiosque |

Il suffit ensuite de redémarrer le Pi.

## Les fichiers de `pi/`

| Fichier | Rôle |
|---|---|
| `setup.sh` | Script d'installation complet |
| `cyberdeck-backend.service` | Service systemd : lance `uvicorn main:app` sur `127.0.0.1:8000` après Mosquitto, redémarrage automatique |
| `mosquitto-cyberdeck.conf` | Mosquitto écoute sur le port 1883, toutes interfaces, sans authentification |
| `start-kiosk.sh` | Attend que le serveur réponde (60 s max), puis ouvre Chromium en mode kiosque sur `http://localhost:8000` |
| `cyberdeck-kiosk.desktop` | Lance `start-kiosk.sh` à l'ouverture de la session |

## Commandes utiles

```bash
# État et logs du backend
sudo systemctl status cyberdeck-backend
journalctl -u cyberdeck-backend -f

# Redémarrer le backend
sudo systemctl restart cyberdeck-backend

# Voir passer les messages MQTT
mosquitto_sub -h localhost -t 'cyberdeck/#' -v

# Mettre à jour le jeu après un git pull
git pull
cd frontend && npm ci && npm run build && cd ..
sudo systemctl restart cyberdeck-backend
```

Pour sortir du mode kiosque : `Alt + F4`.

## Points d'attention

- **Ordre de démarrage :** le backend ne se reconnecte pas si Mosquitto démarre après lui. Le service est donc configuré pour démarrer après Mosquitto.
- **Mémoire :** Chromium, le backend, Mosquitto et SQLite tournent ensemble sur 1 Go de RAM. À mesurer sur le vrai Pi.
- **Sécurité :** Mosquitto accepte les connexions sans mot de passe. C'est acceptable sur le réseau isolé du deck, pas sur un réseau partagé.
- **Réseau :** prévu, le Pi en point d'accès Wi-Fi dédié pour ne pas dépendre du Wi-Fi de la salle, avec une liaison série USB en secours.

## À faire

- [ ] Tester l'installation complète sur le vrai Raspberry Pi 3
- [ ] Mesurer la mémoire utilisée pendant une partie
- [ ] Configurer le Pi en point d'accès Wi-Fi
- [ ] Monter les clés USB automatiquement sans session ouverte
