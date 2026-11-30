# Portfolio Power BI

Tableaux de bord Power BI réalisés pendant mon stage de fin d'études : suivi QHSE, environnement, RH, pointage des interventions et alertes de sécurité des travailleurs isolés. Les données de ce dépôt sont **anonymisées** : noms, codes, adresses, établissements et dates ont été remplacés ou décalés.

**Mathias Dimeglio** – diplômé en IA et Data Science.

## Les rapports

| Dossier | Rapport | Pages | Ce qu'il montre |
|---|---|---|---|
| `Client/` | `Clients.pbix` | QSE Général | Indicateurs QSE : audits, actions, conformité réglementaire, satisfaction. |
| `Client/` | `ENV.pbix` | Environnement | Produits chimiques, déchets et consommation d'eau. |
| `Client/` | `RH.pbix` | RH | Absentéisme, contrats, formations, taux de RQTH, note écovadis. |
| `Client/` | `Sécurité.pbix` | Sécurité | Accidents du travail, taux de fréquence et de gravité, signatures des plans de prévention. |
| `Client/` | `Pointage.pbix` | Pointage | Heures d'entrée et de sortie des interventions, écarts. |
| `FH/` | `Reporting FH.pbix` | FH, Suivi | Heures travaillées, prévues et écarts par établissement, chantier et collaborateur. |
| `PTI/` | `Pointage PTI.pbix` | Suivi pointages, État des boîtiers, Alerte des PTI | Suivi des prestations, état des appareils de protection du travailleur isolé et alarmes, avec cartes. |

## Aperçu

<!-- Remplacer par tes captures (voir docs/img). -->
| | |
|---|---|
| ![QSE Général](docs/img/clients-qse-general.png) | ![Environnement](docs/img/env-environnement.png) |
| ![RH](docs/img/rh.png) | ![Sécurité](docs/img/securite.png) |
| ![Pointage](docs/img/pointage.png) | ![Reporting FH](docs/img/fh-1.png) |
| ![Reporting FH, suivi](docs/img/fh-2.png) | ![Suivi pointages PTI](docs/img/pti-suivi.png) |
| ![État des boîtiers PTI](docs/img/pti-boitiers.png) | |

## Ce que j'ai réalisé

- **Modélisation et transformation** avec Power Query (M) : chargement de classeurs Excel, nettoyage, typage, pivots, combinaison de sources par site.
- **Mesures DAX** et table de calendrier pour les indicateurs et les courbes de suivi.
- **Visualisation** : cartes, jauges, courbes, anneaux, tableaux croisés, cartes géographiques, infobulles de détail et boutons de navigation.
- **Anonymisation de données** pour une publication sans fuite : remplacements cohérents entre fichiers, décalage des dates, contrôle des liens entre tables.

## Utiliser les fichiers

1. Ouvrir un `.pbix` avec Power BI Desktop.
2. Si Power BI signale une source introuvable : *Accueil > Transformer les données > Paramètres de la source de données*, puis pointer vers le fichier Excel du même dossier.
3. Actualiser.

## Structure

```
Client/   5 rapports + Ville_A.xlsx, Ville_B.xlsx, Data_anonyme.xlsx
FH/       1 rapport + Etab 1.xlsx … Etab 7.xlsx
PTI/      1 rapport + 4 fichiers Excel
docs/img/ captures d'écran
```
