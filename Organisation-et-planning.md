# Organisation et planning

## Rôles (garants de domaine)

Chaque domaine a un garant et un backup. Les rôles ne sont pas des cloisons : l'objectif est que chaque pilier du projet soit couvert.

| Domaine | Garant(e) | Backup(s) |
|---|---|---|
| Frontend | Tiago | Maïssane |
| Backend | Abdellah | Reda |
| Base de données | Apollinaire | Reda |
| IoT / Capteurs | Maïssane | Tiago |
| Architecture distribuée (API / Message Broker) | Reda | Abdellah |
| Tests / Qualité | Tiago | Maïssane |
| Documentation | Maïssane | Tiago |
| Gestion de projet / Agile | Maïssane | Apollinaire |

## Jalons

| Jalon | Échéance | Objectif | Livrable | État |
|---|---|---|---|---|
| Jalon 1 – Conception | Fin septembre | Valider la faisabilité et le scénario | GDD | ✅ |
| *Prototype technique* | *Mi-octobre* | *Chaîne capteur → MQTT → backend → écran* | *Un capteur qui déclenche un affichage* | ✅ |
| Jalon 2 – Prototype | Mi-novembre | Valider la boucle de jeu principale | MVP (vertical slice) | ✅ |
| Jalon 3 – Beta | Mi-janvier | Valider l'UX et la stabilité | Version intégrée + rapport d'équipe | 🟡 En cours |
| Jalon 4 – JPO | Mi-février | Produit fini, démontré au public | Produit final + exposition | ⏳ |
| Soutenance | Semaine 16 | Présenter le projet | Soutenance | ⏳ |

## Méthode de travail

- **Sprints** avec revue en fin de sprint et réunion d'équipe le lundi.
- **Un compte rendu d'activité (CRA) par membre et par semaine**, dans le dossier `CRA/` (voir [[Comptes rendus]]).
- **Communication :** Discord.

## Outils GitHub

| Outil | Usage |
|---|---|
| **Issues** | Une issue par tâche, par bug et par retour d'enseignant, avec une personne assignée, des labels et une milestone |
| **Milestones** | Une par jalon : on voit l'avancement de chaque jalon |
| **Labels** | Type (`feature`, `bug`, `decision`, `feedback-prof`, `tests`, `docs`) et domaine (`frontend`, `backend`, `iot`, `bdd`, `deploiement`, `hardware`) |
| **Branches + Pull Requests** | Une branche par issue, une PR vers `main` avec `Closes #numéro` dans la description, relue par un autre membre |
| **Projects** | Tableau (À faire / En cours / En revue / Terminé) et vue Roadmap |
| **Wiki** | Cette documentation |

### Retours des enseignants

Chaque retour devient une issue avec le label `feedback-prof` :

```
Titre : [Prof] <résumé du retour>
Date : JJ/MM/AAAA – De : <enseignant>
Message : <le message>
Actions :
- [ ] ...
```

### Nommage des branches et des commits

- Branches : `feature/<sujet>`, `fix/<sujet>`, `docs/<sujet>` (ex. `feature/ecran-fins`)
- Commits : une phrase courte qui dit ce qui change (ex. « Écran de défaite relié au WebSocket »)

## Planning (Gantt)

```mermaid
gantt
    title SAÉ S5.01 – Cyberdeck
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Conception
    GDD                               :done, gdd, 2026-09-08, 2026-09-30
    Jalon 1 – Conception              :milestone, done, j1, 2026-09-30, 0d

    section Prototype
    Architecture + squelettes         :done, p1, 2026-10-05, 2026-10-18
    Moteur de jeu + API + tests       :done, p2, 2026-10-12, 2026-11-01
    Frontend (accueil, hub)           :done, p3, 2026-10-26, 2026-11-15
    Chaîne MQTT + simulateur          :done, p4, 2026-11-09, 2026-11-15
    Jalon 2 – MVP                     :milestone, done, j2, 2026-11-15, 0d

    section Beta
    Modules 1 à 3 jouables            :done, b0, 2026-11-16, 2026-11-29
    Bugs MQTT + décisions mod. 4/5    :active, b1, 2026-12-01, 2026-12-07
    SQLite + textes + indices         :b2, 2026-12-01, 2026-12-20
    Modules 4 et 5                    :b3, 2026-12-08, 2027-01-04
    Écrans de fin + admin             :b4, 2026-12-08, 2026-12-20
    Carte Arduino + LED + buzzer      :b5, 2026-12-01, 2027-01-08
    Tests + CI                        :b6, 2026-12-01, 2027-01-12
    Déploiement Raspberry Pi          :b7, 2027-01-04, 2027-01-12
    Boîtier assemblé                  :b8, 2026-12-15, 2027-01-12
    Rapport d'équipe                  :b9, 2027-01-05, 2027-01-15
    Jalon 3 – Beta                    :milestone, j3, 2027-01-15, 0d

    section JPO
    Mode software-only                :c1, 2027-01-18, 2027-01-31
    Écran miroir + ambiance sonore    :c2, 2027-01-18, 2027-02-07
    Statistiques de parties           :c3, 2027-01-25, 2027-02-07
    Tests utilisateurs + réglages     :c4, 2027-02-01, 2027-02-12
    Boîtier décoré                    :c5, 2027-01-18, 2027-02-12
    Jalon 4 – JPO                     :milestone, j4, 2027-02-15, 0d
```

## Principaux risques

| Risque | Impact | Parade |
|---|---|---|
| Matériel instable (carte, capteurs, vieux Pi 3) | Élevé | Tester tôt, matériel de rechange, mode « software-only » |
| Raspberry Pi 3 trop juste (1 Go de RAM) | Moyen | Build de production, SQLite, backend déplaçable sur un autre serveur |
| Balance imprécise (perles légères) | Moyen | Tolérance, calibration avant chaque session, objets plus lourds |
| Wi-Fi instable en salle | Moyen | Pi en point d'accès dédié, liaison série en secours |
| Trop d'énigmes pour le temps disponible | Moyen | Un module ajouté par sprint, par priorité |
| Énigmes trop dures ou trop faciles | Moyen | Tests avec des joueurs extérieurs, réglages en base |
| Matériel perdu ou mélangé entre deux parties en JPO | Moyen | Check-list, écran admin de remise à zéro, matériel en double |

La liste complète est dans le GDD, section 6.
