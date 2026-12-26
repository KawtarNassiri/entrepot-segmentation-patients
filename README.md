# Entrepôt de données et segmentation de patients
Projet académique sur des données synthétiques : ETL avec Pandas, schéma en étoile dans SQLite, analyse SQL/OLAP et segmentation K-Means.

## Résultats
2 600 rendez-vous après suppression de 35 doublons, 520 patients, 7 services, taux d’absence de 13,5 %.

## Profils de patients
| Profil | Patients | Rendez-vous (moy.) | Montant (moy.) | Absence (moy.) |
|---|---|---|---|---|
| Suivi fréquent | 189 (36 %) | 6,97 | 2 097 DH | 9 % |
| Risque d’absence | 156 (30 %) | 4,50 | 988 DH | 33 % |
| Occasionnels assidus | 175 (34 %) | 3,32 | 1 058 DH | 0 % |

- **Suivi fréquent :** ces patients concentrent le plus de rendez-vous et de dépenses ; la continuité de leur suivi est prioritaire.
- **Risque d’absence :** environ un rendez-vous sur trois est manqué ; des rappels ciblés seraient à tester.
- **Occasionnels assidus :** ils viennent peu mais ne manquent pas leurs rendez-vous.

![activite](images/activite.png)

![clusters](images/clusters.png)

## Exécution
Placer `patients.csv`, `services.csv` et `consultations.csv` à côté du notebook, puis exécuter les cellules dans l’ordre.
