# Tests

Garant : Tiago · Backup : Maïssane

## Tests unitaires du moteur de jeu

Le moteur (`backend/engine.py`) ne dépend ni de FastAPI ni de MQTT : on peut donc le tester seul, sans lancer de serveur ni de matériel.

### Lancer les tests

```bash
cd backend
pip install -r requirements.txt
pytest
```

Pour plus de détails : `pytest -v`.

### Comment ils fonctionnent

- **Une fausse horloge (`FakeClock`)** remplace l'heure réelle. On avance le temps à la main (`clock.now += 0.2`), ce qui permet de tester le chrono de 20 minutes ou la stabilité de 2 s du poids instantanément.
- **Des fixtures pytest** créent une partie déjà lancée (`game`) et l'horloge (`clock`).
- Le paramètre `active_modules` du moteur permet de tester une partie avec un seul module.

```python
def test_timer_expiry_means_defeat(game, clock):
    clock.now += 20 * 60
    assert game.check_time()
    assert game.phase == Phase.END_DEFEAT
```

### Ce qui est couvert

| Domaine | Ce qui est vérifié |
|---|---|
| Démarrage | La partie part de l'accueil, on ne peut pas la lancer deux fois |
| Module 2 (balance) | Le bon poids tenu assez longtemps répare le module ; trop court, mauvais ou instable, non ; sortir de la cible remet la stabilité à zéro |
| Chrono | Défaite quand le temps est écoulé, plus aucun poids pris en compte après la défaite, chrono stoppé quand le dernier module est réparé |
| Progression | Les modules suivent l'ordre fixe |
| Fins | Choix éthique, fin fermée si on accepte, choix interdit pendant un module, écran Hopper |
| Indices | Ordre léger → précis → réponse, 2 réponses maximum par partie |
| Remise à zéro | Retour à l'accueil |
| Mot de passe | Majuscules et espaces ignorés |
| Modules 1 et 3 | Séquence de la manette, message déchiffré (majuscules, espaces, ponctuation, accents), refus hors du bon module, défaite si le chrono est fini |
| Retour à l'accueil | Pause du chrono, progression gardée, reprise au hub, nouvelle partie, refus hors partie |
| Langues | Indices en français et en anglais |
| Clés USB | Seuls les fichiers .txt sont lus, le caractère invisible (BOM) de Windows est retiré |

### À faire

- [x] **Remettre les tests à jour sur `main`** : dossier `backend/tests`, 40 tests (#11).
- [x] Ajouter des tests pour les modules 1 et 3 (`on_controls_success`, `check_message` : accents, ponctuation, majuscules).
- [ ] Tests de l'API avec le `TestClient` de FastAPI (codes 409 et 403).
- [ ] Tests du frontend (Vitest + React Testing Library) sur les hooks `useGame` et `useManette`.
- [ ] Lancer les tests automatiquement à chaque push avec GitHub Actions.

## Tests d'intégration (manuels)

À refaire avant chaque fin de sprint, avec le lanceur (`start.bat` / `start.command`) et le simulateur :

- [ ] Accueil → bouton LANCER → hub, le chrono défile
- [ ] Module 1 : séquence réussie à la manette → module réparé, retour au hub
- [ ] Module 2 : `ok` dans le simulateur → poids affiché en direct, module réparé après 2 s, LED « succès » reçue
- [ ] Module 3 : fausse clé USB → fichiers affichés, bon message → module réparé
- [ ] Module 4 : mot de passe → choix éthique
- [ ] Les deux fins, puis l'écran Hopper
- [ ] Défaite : laisser le chrono s'écouler (ou réduire `TIMER_SECONDS` pour le test)
- [ ] Indices : 3 niveaux, puis refus après 2 réponses
- [ ] Remise à zéro depuis l'écran admin
- [ ] Bouton ⌂ ACCUEIL pendant un module → CONTINUER reprend au hub avec le même chrono, NOUVELLE PARTIE repart de zéro
- [ ] Bouton FR | EN : tous les écrans et les indices changent de langue, le choix reste après un rechargement

## Tests avec des joueurs

Prévus à chaque sprint avec des personnes extérieures au groupe, pour régler la difficulté des énigmes, la durée du chrono et les textes des indices.
