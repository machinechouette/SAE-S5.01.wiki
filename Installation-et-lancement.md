# Installation et lancement

Cette page explique comment lancer le jeu sur un ordinateur de développement (Windows ou macOS). Pour le cyberdeck, voir [[Déploiement Raspberry Pi]].

## Prérequis

| Outil | Pourquoi | Installation |
|---|---|---|
| **Python 3.10+** | Backend FastAPI | https://www.python.org |
| **Node.js 22 LTS** | Frontend (Vite 8) | https://nodejs.org |
| **Mosquitto** *(optionnel)* | Broker MQTT, nécessaire pour le simulateur Arduino | Windows : `winget install EclipseFoundation.Mosquitto` · macOS : `brew install mosquitto` |
| **Git** | Récupérer le projet | https://git-scm.com |

```bash
git clone https://github.com/machinechouette/SAE-S5.01.git
cd SAE-S5.01
```

## Lancement en un double-clic (recommandé)

| Système | Fichier |
|---|---|
| Windows | `start.bat` |
| macOS | `start.command` |

Le lanceur :
1. vérifie que Python et Node.js sont installés ;
2. installe les dépendances du backend (`backend/requirements.txt`) et du frontend (`npm install`) si besoin ;
3. démarre **Mosquitto avant le backend** (sinon le backend ne se connecte pas à MQTT) ;
4. ouvre le backend, le frontend et le simulateur Arduino dans des fenêtres séparées ;
5. ouvre le jeu dans le navigateur.

| Service | Adresse |
|---|---|
| Jeu (frontend Vite) | http://localhost:5173 |
| API + documentation Swagger | http://localhost:8000/docs |
| Broker MQTT | `localhost:1883` |

Si Mosquitto n'est pas installé, le jeu se lance quand même, mais sans le simulateur. Pour arrêter, il suffit de fermer les fenêtres.

## Lancement manuel

Dans trois terminaux :

```bash
# 1. Broker MQTT (optionnel)
mosquitto -v

# 2. Backend
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000

# 3. Frontend
cd frontend
npm install
npm run dev
```

En développement, Vite redirige `/api` et `/ws` vers le backend sur le port 8000 (voir `frontend/vite.config.ts`).

## Jouer sans le matériel

### Simulateur Arduino (balance, bouton, joystick, LED)

Avec Mosquitto et le backend démarrés :

```bash
cd backend
python simulator.py
```

| Commande | Effet |
|---|---|
| `p <grammes>` | Pose un poids sur la balance (ex. `p 12`), envoyé toutes les 0,5 s |
| `p <grammes> i` | Même poids, mais instable (la balance bouge encore) |
| `ok` | Pose le poids cible du module 2 |
| `v` | Vide la balance (0 g) |
| `b` | Appuie sur le bouton |
| `j <direction>` | Joystick : `haut`, `bas`, `gauche`, `droite` |
| `q` | Quitter |

Le simulateur affiche aussi les ordres renvoyés par le backend pour les LED.

### Sans Mosquitto

On peut envoyer un poids directement à l'API :

```bash
curl -X POST http://localhost:8000/api/game/weight \
     -H "Content-Type: application/json" \
     -d '{"grams": 12.0, "stable": true}'
```

La page http://localhost:8000/docs permet aussi d'appeler toutes les routes depuis le navigateur.

### Fausses clés USB (module 3)

Crée un dossier `backend/fake_usb/` : chaque sous-dossier est vu comme une clé USB branchée, avec le nom du sous-dossier comme nom de volume. Seuls les fichiers `.txt` sont lus. Ce dossier est ignoré par Git.

```
backend/fake_usb/
├── CLE_ROUGE/
│   └── notes.txt
└── LUCY/
    └── message.txt
```

### Manette Xbox 360 (module 1)

La manette se branche en USB sur l'ordinateur et est lue directement par le navigateur (API Gamepad). Appuie sur une touche une fois la page ouverte pour que le navigateur la détecte.

## Problèmes fréquents

| Problème | Solution |
|---|---|
| `uvicorn` introuvable (macOS) | Lancer avec `python -m uvicorn ...` |
| Le poids n'arrive pas au backend | Mosquitto a été démarré **après** le backend : relancer le backend |
| Port 5173 ou 8000 déjà utilisé | Fermer l'ancienne fenêtre du serveur |
